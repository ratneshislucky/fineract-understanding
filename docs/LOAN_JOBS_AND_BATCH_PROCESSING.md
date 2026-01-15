# Apache Fineract Loan Jobs and Batch Processing

This document details all scheduled jobs, batch processes, and automated operations related to loans in Apache Fineract.

---

## Architecture Overview

Fineract uses a **Spring Batch + Quartz** architecture for job processing:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Quartz Scheduler                             │
│              (Time-based and Cron triggers)                      │
├─────────────────────────────────────────────────────────────────┤
│                     Spring Batch Framework                       │
│   ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│   │ Job Repository  │  │ Step Execution  │  │ Transaction Mgr│  │
│   └─────────────────┘  └─────────────────┘  └────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                        Job Types                                 │
│   ┌─────────────────┐  ┌─────────────────────────────────────┐  │
│   │ Standalone Jobs │  │  Loan COB (with Business Steps)     │  │
│   │ (Tasklet-based) │  │  (Chunk-oriented processing)        │  │
│   └─────────────────┘  └─────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. LOAN COB (Close of Business) Job

The **Loan COB** is the primary end-of-day job that orchestrates multiple business steps for each loan.

**Location:** `fineract-provider/.../cob/loan/`

### How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                        LOAN COB JOB                              │
├─────────────────────────────────────────────────────────────────┤
│  1. Lock loans for processing                                    │
│  2. Build execution context                                      │
│  3. For each loan, execute configured business steps:            │
│     ┌─────────────────────────────────────────────────────────┐ │
│     │ Step 1: ADD_PERIODIC_ACCRUAL_ENTRIES                    │ │
│     │ Step 2: APPLY_CHARGE_TO_OVERDUE_LOANS                   │ │
│     │ Step 3: ACCRUAL_ACTIVITY_POSTING                        │ │
│     │ Step 4: LOAN_DELINQUENCY_CLASSIFICATION                 │ │
│     │ Step 5: UPDATE_LOAN_ARREARS_AGING                       │ │
│     │ Step 6: LOAN_INTEREST_RECALCULATION                     │ │
│     │ Step 7: CHECK_LOAN_REPAYMENT_DUE                        │ │
│     │ Step 8: CHECK_LOAN_REPAYMENT_OVERDUE                    │ │
│     │ Step 9: CHECK_DUE_INSTALLMENTS                          │ │
│     │ Step 10: BUY_DOWN_FEE_AMORTIZATION                      │ │
│     │ Step 11: CAPITALIZED_INCOME_AMORTIZATION                │ │
│     └─────────────────────────────────────────────────────────┘ │
│  4. Release loan locks                                           │
│  5. Publish business events                                      │
└─────────────────────────────────────────────────────────────────┘
```

### Business Steps Detail

| Step | Class | Purpose |
|------|-------|---------|
| `ADD_PERIODIC_ACCRUAL_ENTRIES` | `AddPeriodicAccrualEntriesBusinessStep` | Post periodic interest/fee accruals |
| `APPLY_CHARGE_TO_OVERDUE_LOANS` | `ApplyChargeToOverdueLoansBusinessStep` | Apply penalty charges to overdue installments |
| `ACCRUAL_ACTIVITY_POSTING` | `AccrualActivityPostingBusinessStep` | Post accrual activity transactions on due dates |
| `LOAN_DELINQUENCY_CLASSIFICATION` | `SetLoanDelinquencyTagsBusinessStep` | Classify loans into delinquency buckets (DPD) |
| `UPDATE_LOAN_ARREARS_AGING` | `UpdateLoanArrearsAgingBusinessStep` | Update arrears aging details |
| `LOAN_INTEREST_RECALCULATION` | `LoanInterestRecalculationCOBBusinessStep` | Recalculate interest for overdue loans |
| `CHECK_LOAN_REPAYMENT_DUE` | `CheckLoanRepaymentDueBusinessStep` | Publish repayment due events |
| `CHECK_LOAN_REPAYMENT_OVERDUE` | `CheckLoanRepaymentOverdueBusinessStep` | Publish repayment overdue events |

### Configuration

Steps can be enabled/disabled per loan product through the COB business step configuration.

---

## 2. Interest Accrual Jobs

### 2.1 Add Periodic Accrual Entries

**Job Name:** `ADD_PERIODIC_ACCRUAL_ENTRIES`
**Location:** `fineract-loan/.../jobs/addperiodicaccrualentries/`

```java
// Tasklet execution
LoanAccrualsProcessingService.addPeriodicAccruals(tillDate);
```

**What it does:**
1. Fetches loans with accrual-based accounting (`ACCRUAL_PERIODIC` or `ACCRUAL_UPFRONT`)
2. For each loan, calculates accrued interest/fees up to the business date
3. Creates accrual journal entries:
   - DR: Interest Receivable
   - CR: Interest Income
4. Tracks accrued amounts per installment

**Accounting Entries Generated:**

| Account | Debit | Credit |
|---------|-------|--------|
| Interest Receivable | X | |
| Interest Income | | X |
| Fee Receivable | X | |
| Fee Income | | X |
| Penalty Receivable | X | |
| Penalty Income | | X |

### 2.2 Accrual Activity Posting

**Job Name:** `ACCRUAL_ACTIVITY_POSTING`
**Location:** `fineract-provider/.../jobs/accrualactivityposting/`

**What it does:**
- Posts `ACCRUAL_ACTIVITY` transactions on installment due dates
- Creates a record of accrued amounts becoming due
- Separate from actual accrual entries - tracks when accruals mature

---

## 3. DPD (Days Past Due) / Delinquency Marking

### 3.1 Loan Delinquency Classification

**Job Name:** `LOAN_DELINQUENCY_CLASSIFICATION`
**Location:** `fineract-loan/.../jobs/setloandelinquencytags/`

**Process Flow:**

```
┌──────────────────────────────────────────────────────────────┐
│              DELINQUENCY CLASSIFICATION PROCESS               │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  1. Fetch loans with overdue installments                     │
│           ↓                                                   │
│  2. For each loan:                                            │
│     a. Get delinquency bucket configuration                   │
│     b. Calculate DPD (Days Past Due)                          │
│     c. Check for delinquency pauses                           │
│     d. Determine effective delinquency range                  │
│           ↓                                                   │
│  3. Apply delinquency tag based on DPD:                       │
│                                                               │
│     DPD 0      → No delinquency                               │
│     DPD 1-30   → Range 1 (e.g., "30 Days")                    │
│     DPD 31-60  → Range 2 (e.g., "60 Days")                    │
│     DPD 61-90  → Range 3 (e.g., "90 Days")                    │
│     DPD 90+    → Range 4 (e.g., "90+ Days / NPA")             │
│           ↓                                                   │
│  4. Update loan's delinquency_range_id                        │
│  5. Publish LoanDelinquencyRangeChangeBusinessEvent           │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

**Delinquency Bucket Configuration:**

```json
{
  "name": "Standard Delinquency",
  "ranges": [
    { "classification": "Current", "minimumAgeDays": 0, "maximumAgeDays": 0 },
    { "classification": "30 Days", "minimumAgeDays": 1, "maximumAgeDays": 30 },
    { "classification": "60 Days", "minimumAgeDays": 31, "maximumAgeDays": 60 },
    { "classification": "90 Days", "minimumAgeDays": 61, "maximumAgeDays": 90 },
    { "classification": "NPA", "minimumAgeDays": 91, "maximumAgeDays": null }
  ]
}
```

**Key Service:**
```java
DelinquencyWritePlatformService.applyDelinquencyTagToLoan(loan, delinquencyRange);
DelinquencyWritePlatformService.removeDelinquencyTagToLoan(loan);
```

### 3.2 Update Loan Arrears Ageing

**Job Name:** `UPDATE_LOAN_ARREARS_AGEING`
**Location:** `fineract-loan/.../jobs/updateloanarrearsageing/`

**What it does:**
- Updates the `m_loan_arrears_aging` table
- Tracks:
  - `overdue_since_date_derived` - First date loan became overdue
  - `principal_overdue_derived` - Overdue principal amount
  - `interest_overdue_derived` - Overdue interest amount
  - `fee_charges_overdue_derived` - Overdue fees
  - `penalty_charges_overdue_derived` - Overdue penalties
  - `total_overdue_derived` - Total overdue amount

---

## 4. NPA (Non-Performing Asset) Marking

### 4.1 Update NPA Job

**Job Name:** `UPDATE_NPA`
**Location:** `fineract-provider/.../jobs/service/updatenpa/`

**Process Flow:**

```
┌──────────────────────────────────────────────────────────────┐
│                    NPA MARKING PROCESS                        │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  Configuration: overdue_days_for_npa (from Loan Product)      │
│  Example: 90 days                                             │
│                                                               │
│  STEP 1: RESET NPA (for loans that recovered)                 │
│  ─────────────────────────────────────────────                │
│  UPDATE m_loan SET is_npa = false                             │
│  WHERE is_npa = true                                          │
│    AND loan doesn't meet NPA criteria anymore                 │
│    (either no arrears or arrears < threshold)                 │
│                                                               │
│  STEP 2: SET NPA (for loans exceeding threshold)              │
│  ─────────────────────────────────────────────                │
│  UPDATE m_loan SET is_npa = true                              │
│  WHERE is_npa = false                                         │
│    AND loan_status = ACTIVE                                   │
│    AND overdue_since_date + overdue_days_for_npa < today      │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

**SQL Logic (Simplified):**

```sql
-- Reset NPA for recovered loans
UPDATE m_loan ml
SET ml.is_npa = false
WHERE ml.is_npa = true
  AND ml.id NOT IN (
    SELECT loan_id FROM m_loan_arrears_aging
    WHERE DATEDIFF(CURDATE(), overdue_since_date) >=
          (SELECT overdue_days_for_npa FROM m_product_loan WHERE id = ml.product_id)
  );

-- Set NPA for overdue loans
UPDATE m_loan ml
SET ml.is_npa = true
WHERE ml.is_npa = false
  AND ml.loan_status_id = 300  -- Active
  AND ml.id IN (
    SELECT loan_id FROM m_loan_arrears_aging la
    WHERE DATEDIFF(CURDATE(), la.overdue_since_date) >=
          (SELECT overdue_days_for_npa FROM m_product_loan WHERE id = ml.product_id)
  );
```

**Product Configuration:**

| Parameter | Description | Example |
|-----------|-------------|---------|
| `overdueDaysForNPA` | Days overdue before NPA | 90 |
| `accountMovesOutOfNPAOnlyOnArrearsCompletion` | NPA reversal condition | true/false |

### 4.2 NPA Reversal

NPA reversal happens automatically in the UPDATE_NPA job when:
1. All arrears are cleared, OR
2. Arrears duration falls below threshold (if `accountMovesOutOfNPAOnlyOnArrearsCompletion` is false)

---

## 5. Standing Instructions Execution

**Job Name:** `EXECUTE_STANDING_INSTRUCTIONS`
**Location:** `fineract-provider/.../account/jobs/executestandinginstructions/`

**What it does:**
- Executes scheduled automatic transfers for loan repayments
- Supports transfer from savings account to loan account

**Process Flow:**

```
┌──────────────────────────────────────────────────────────────┐
│           STANDING INSTRUCTIONS EXECUTION                     │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  1. Fetch active standing instructions                        │
│           ↓                                                   │
│  2. For each instruction:                                     │
│     a. Check recurrence type:                                 │
│        - PERIODIC: Check if due based on frequency            │
│        - AS_PER_DUES: Check if loan has dues today            │
│           ↓                                                   │
│  3. Calculate transfer amount:                                │
│     - Fixed amount, OR                                        │
│     - Loan dues amount (principal + interest + charges)       │
│           ↓                                                   │
│  4. Execute transfer:                                         │
│     - Debit: Source savings account                           │
│     - Credit: Target loan account (as repayment)              │
│           ↓                                                   │
│  5. Log execution in standing_instruction_run_history         │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

**Recurrence Types:**

| Type | Trigger Condition |
|------|-------------------|
| `PERIODIC` | Based on frequency (daily, weekly, monthly, yearly) |
| `AS_PER_DUES` | When loan installment is due |

**Standing Instruction Configuration:**

```json
{
  "name": "Auto Loan Payment",
  "fromAccountType": "SAVINGS",
  "fromAccountId": 123,
  "toAccountType": "LOAN",
  "toAccountId": 456,
  "transferType": "LOAN_REPAYMENT",
  "priority": 1,
  "instructionType": "FIXED",  // or "DUES"
  "amount": 5000,              // for FIXED type
  "recurrenceType": "PERIODIC",
  "recurrenceFrequency": "MONTHLY",
  "recurrenceInterval": 1,
  "recurrenceOnDay": 15
}
```

---

## 6. P&L Realization / Loan Loss Provisioning

**Job Name:** `GENERATE_LOANLOSS_PROVISIONING`
**Location:** `fineract-provider/.../jobs/generateloanlossprovisioning/`

**What it does:**
- Generates loan loss provisioning entries based on delinquency/NPA status
- Creates provision expense and liability entries

**Provisioning Criteria Configuration:**

```json
{
  "criteriaName": "Standard Provisioning",
  "provisioningcriteria": [
    {
      "categoryName": "STANDARD",
      "minAge": 0,
      "maxAge": 30,
      "provisioningPercentage": 1,
      "liabilityAccount": "Provision for Loan Losses",
      "expenseAccount": "Provision Expense"
    },
    {
      "categoryName": "SUB-STANDARD",
      "minAge": 31,
      "maxAge": 60,
      "provisioningPercentage": 5,
      "liabilityAccount": "Provision for Loan Losses",
      "expenseAccount": "Provision Expense"
    },
    {
      "categoryName": "DOUBTFUL",
      "minAge": 61,
      "maxAge": 90,
      "provisioningPercentage": 25,
      "liabilityAccount": "Provision for Loan Losses",
      "expenseAccount": "Provision Expense"
    },
    {
      "categoryName": "LOSS",
      "minAge": 91,
      "maxAge": null,
      "provisioningPercentage": 100,
      "liabilityAccount": "Provision for Loan Losses",
      "expenseAccount": "Provision Expense"
    }
  ]
}
```

**Accounting Entries:**

| DPD Range | Provision % | Debit (Expense) | Credit (Liability) |
|-----------|-------------|-----------------|-------------------|
| 0-30 | 1% | Provision Expense | Provision for Losses |
| 31-60 | 5% | Provision Expense | Provision for Losses |
| 61-90 | 25% | Provision Expense | Provision for Losses |
| 90+ | 100% | Provision Expense | Provision for Losses |

---

## 7. Other Loan Jobs

### 7.1 Apply Charge to Overdue Loan Installment

**Job Name:** `APPLY_CHARGE_TO_OVERDUE_LOAN_INSTALLMENT`

**What it does:**
- Applies penalty charges to overdue installments
- Considers penalty wait period
- Can backdate penalties if configured

### 7.2 Apply Holidays to Loans

**Job Name:** `APPLY_HOLIDAYS_TO_LOANS`

**What it does:**
- Reschedules loan repayment dates falling on holidays
- Moves due dates to next working day or configured date

### 7.3 Transfer Fee Charges from Savings

**Job Name:** `TRANSFER_FEE_CHARGE_FOR_LOANS`

**What it does:**
- Auto-debits linked savings accounts for loan fees
- Handles installment-wise and single fees

### 7.4 Recalculate Interest for Loans

**Job Name:** `RECALCULATE_INTEREST_FOR_LOAN`

**What it does:**
- Recalculates interest for loans (especially with variable rates)
- Supports parallel processing with configurable thread pool

---

## 8. Job Execution Summary

### Daily Processing Sequence (Typical)

```
┌────────────────────────────────────────────────────────────────┐
│                   DAILY JOB SEQUENCE                            │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Morning Jobs:                                                  │
│  ─────────────                                                  │
│  1. EXECUTE_STANDING_INSTRUCTIONS (auto-payments)               │
│  2. TRANSFER_FEE_CHARGE_FOR_LOANS (auto-fee collection)         │
│                                                                 │
│  End of Day (COB):                                              │
│  ────────────────                                               │
│  3. LOAN_COB (orchestrates all business steps):                 │
│     - Interest accrual                                          │
│     - Penalty application                                       │
│     - Delinquency classification                                │
│     - Arrears aging update                                      │
│     - Interest recalculation                                    │
│     - Due/Overdue event publishing                              │
│                                                                 │
│  4. UPDATE_NPA (mark/unmark NPA status)                         │
│                                                                 │
│  Periodic Jobs (Weekly/Monthly):                                │
│  ───────────────────────────────                                │
│  5. GENERATE_LOANLOSS_PROVISIONING                              │
│  6. APPLY_HOLIDAYS_TO_LOANS                                     │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Job Triggers

| Trigger Type | Description | Example |
|--------------|-------------|---------|
| **Scheduled** | Cron-based automatic execution | "0 0 23 * * ?" (11 PM daily) |
| **Manual** | API-triggered execution | POST /jobs/{jobId}?command=executeJob |
| **Event-driven** | Business event triggers | Loan disbursement triggers accrual setup |

---

## 9. Key Database Tables

| Table | Purpose |
|-------|---------|
| `m_loan` | Main loan table with `is_npa` flag |
| `m_loan_arrears_aging` | Tracks arrears aging per loan |
| `m_delinquency_range` | Delinquency bucket definitions |
| `m_loan_delinquency_tag_history` | Historical delinquency tags |
| `m_loan_transaction` | All loan transactions including accruals |
| `m_standing_instructions` | Standing instruction configurations |
| `m_standing_instructions_run_history` | SI execution history |
| `m_provisioning_entry` | Loan loss provisioning entries |
| `job` | Job definitions and configurations |
| `job_run_history` | Job execution history |

---

## 10. Monitoring and Troubleshooting

### Job Status API

```
GET /jobs                           # List all jobs
GET /jobs/{jobId}                   # Get job details
GET /jobs/{jobId}/runhistory        # Get execution history
POST /jobs/{jobId}?command=executeJob   # Trigger job manually
```

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Accruals not posting | Job disabled or failed | Check job status, re-run manually |
| Wrong delinquency tags | Delinquency bucket misconfigured | Review bucket ranges |
| NPA not marking | `overdueDaysForNPA` not set on product | Configure product setting |
| SI not executing | Insufficient savings balance | Check source account balance |

---

## 11. Business Events Published

| Event | Trigger | Use Case |
|-------|---------|----------|
| `LoanDelinquencyRangeChangeBusinessEvent` | Delinquency tag changes | Notifications, reporting |
| `LoanRepaymentDueBusinessEvent` | X days before due date | Payment reminders |
| `LoanRepaymentOverdueBusinessEvent` | X days after due date | Collection triggers |
| `LoanAccountCustomSnapshotBusinessEvent` | Due installment check | Custom integrations |
| `LoanRescheduledDueHolidayBusinessEvent` | Holiday rescheduling | Audit trail |

These events can be consumed by external systems via webhooks or internal event handlers.
