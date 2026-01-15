# Loan Lifecycle Management Infrastructure

This document provides a comprehensive overview of the infrastructure used for managing the complete loan lifecycle in Apache Fineract.

## 1. Core Domain Model

The central entity is **`Loan`** located at `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/Loan.java`.

### Key Entity Relationships

| Entity | Relationship | Description |
|--------|--------------|-------------|
| `LoanRepaymentScheduleInstallment` | OneToMany | Scheduled payment periods |
| `LoanTransaction` | OneToMany | All monetary transactions |
| `LoanCharge` | OneToMany | Fees and penalties |
| `LoanCollateralManagement` | OneToMany | Collateral tracking |
| `LoanDisbursementDetails` | OneToMany | Tranched disbursement details |
| `LoanOfficerAssignmentHistory` | OneToMany | Officer assignment history |
| `LoanTermVariations` | OneToMany | Term adjustments |
| `LoanPaymentAllocationRule` | OneToMany | Payment allocation strategies |
| `LoanCreditAllocationRule` | OneToMany | Credit allocation strategies |
| `Client/Group` | ManyToOne | Borrower entity |
| `LoanProduct` | ManyToOne | Product definition |

### Key Attributes

- Account number, external ID
- Loan type (individual/group)
- Principal amounts (proposed, approved, net disbursal)
- Status and substatus (enumerated)
- Lifecycle dates (submitted, approved, disbursed, closed, written off)
- Fixed EMI amount, maximum outstanding balance
- Embedded `LoanSummary` for derived financial values
- Version column for optimistic locking

---

## 2. State Machine for Lifecycle Transitions

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/DefaultLoanLifecycleStateMachine.java`

### Loan States

| Status | Code | Description |
|--------|------|-------------|
| `SUBMITTED_AND_PENDING_APPROVAL` | 100 | Initial state after application |
| `APPROVED` | 200 | Approved by loan officer/manager |
| `ACTIVE` | 300 | Disbursed and actively being repaid |
| `TRANSFER_IN_PROGRESS` | 303 | In-transit to another branch |
| `TRANSFER_ON_HOLD` | 304 | Transfer paused |
| `WITHDRAWN_BY_CLIENT` | 400 | Client withdrew application |
| `REJECTED` | 500 | Application rejected |
| `CLOSED_OBLIGATIONS_MET` | 600 | Fully repaid |
| `CLOSED_WRITTEN_OFF` | 601 | Written off (lost recovery) |
| `CLOSED_RESCHEDULE_OUTSTANDING_AMOUNT` | 602 | Rescheduled |
| `OVERPAID` | 700 | Client overpaid |

### Loan Sub-Status

| Sub-Status | Code | Description |
|------------|------|-------------|
| `FORECLOSED` | 100 | Property foreclosure initiated |
| `CONTRACT_TERMINATION` | 900 | Contract forcibly terminated |

### Loan Events (Triggers)

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/LoanEvent.java`

- `LOAN_CREATED`
- `LOAN_REJECTED`
- `LOAN_WITHDRAWN`
- `LOAN_APPROVED`
- `LOAN_APPROVAL_UNDO`
- `LOAN_DISBURSED`
- `LOAN_DISBURSAL_UNDO`
- `LOAN_DISBURSAL_UNDO_LAST`
- `LOAN_REPAYMENT_OR_WAIVER`
- `REPAID_IN_FULL`
- `WRITE_OFF_OUTSTANDING`
- `WRITE_OFF_OUTSTANDING_UNDO`
- `LOAN_RESCHEDULE`
- `LOAN_OVERPAYMENT`
- `LOAN_CHARGE_PAYMENT`
- `LOAN_CLOSED`
- `LOAN_REFUND`
- `LOAN_FORECLOSURE`
- `LOAN_ADJUST_TRANSACTION`
- `LOAN_INITIATE_TRANSFER`
- `LOAN_REJECT_TRANSFER`
- `LOAN_WITHDRAW_TRANSFER`
- `LOAN_CHARGE_ADJUSTMENT`
- `LOAN_CONTRACT_TERMINATION`

### State Transition Rules

```
SUBMITTED_AND_PENDING_APPROVAL
  → APPROVED (on LOAN_APPROVED)
  → REJECTED (on LOAN_REJECTED)
  → WITHDRAWN_BY_CLIENT (on LOAN_WITHDRAWN)

APPROVED
  → SUBMITTED_AND_PENDING_APPROVAL (on LOAN_APPROVAL_UNDO)
  → ACTIVE (on LOAN_DISBURSED)

ACTIVE
  → OVERPAID (on LOAN_OVERPAYMENT)
  → CLOSED_OBLIGATIONS_MET (on REPAID_IN_FULL)
  → CLOSED_WRITTEN_OFF (on WRITE_OFF_OUTSTANDING)
  → CLOSED_RESCHEDULE_OUTSTANDING_AMOUNT (on LOAN_RESCHEDULE)

OVERPAID
  → CLOSED_OBLIGATIONS_MET (when overpayment refunded)
  → ACTIVE (when payment applied)
```

### State Machine Methods

- `dryTransition()` - Simulates state change without persisting
- `transition()` - Applies state change with business event notification
- `determineAndTransition()` - Auto-determines and applies status based on financials

---

## 3. Service Layer Architecture

The service layer follows a multi-tier pattern with interface/implementation separation.

### Write Services

#### LoanApplicationWritePlatformService

- `submitApplication()` - Create and submit new loan application
- `modifyApplication()` - Update pending application
- `deleteApplication()` - Remove pending application
- `approveApplication()` - Approve submitted application
- `undoApplicationApproval()` - Revert approval
- `rejectApplication()` - Reject application
- `applicantWithdrawsFromApplication()` - Withdrawal by client

#### LoanWritePlatformService

- `disburseLoan()` - Disburse approved loan
- `bulkLoanDisbursal()` - Batch disbursement
- `undoLoanDisbursal()` - Reverse disbursement
- `makeLoanRepayment()` - Record repayment
- `makeLoanBulkRepayment()` - Batch repayments
- `adjustLoanTransaction()` - Adjust posted transaction
- `chargebackLoanTransaction()` - Reverse payment
- `waiveInterestOnLoan()` - Waive interest
- `writeOff()` - Write-off loan
- `closeLoan()` - Close satisfied loan
- `closeAsRescheduled()` - Close with rescheduling
- `initiateLoanTransfer()` - Start transfer
- `withdrawLoanTransfer()` - Cancel transfer
- `acceptLoanTransfer()` - Accept transfer
- `recalculateInterest()` - Recalculate interest charges

#### LoanAccountDomainService

- `makeRepayment()` - Create repayment transaction
- `makeDisburseTransaction()` - Create disbursement transaction
- `makeRefund()` / `makeRefundForActiveLoan()` - Create refund transactions
- `makeChargePayment()` - Pay specific charge
- `foreCloseLoan()` - Force close loan
- `setLoanDelinquencyTag()` - Mark loan as delinquent
- `reverseTransfer()` - Reverse transfer operation
- `updateLoanCollateralStatus()` - Manage collateral release

### Read Services

- `LoanReadPlatformService` - Retrieve loan data for display/reporting
- `LoanChargeReadPlatformService` - Retrieve charge details
- `DelinquencyReadPlatformService` - Query delinquency information
- `InterestPauseReadPlatformService` - Interest pause status

### Specialized Services

- `LoanArrearsAgingService` - Compute arrears aging analytics
- `InterestRefundService` - Calculate interest refunds
- `CapitalizedIncomePlatformService` - Handle capitalized income features
- `LoanAccrualTransactionBusinessEventService` - Manage accrual entries
- `GLIMAccountInfoWritePlatformService` - Group-Individual monitoring

---

## 4. Transaction Processing

### Transaction Types

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/LoanTransactionType.java`

#### Core Transactions

- `DISBURSEMENT` - Fund release
- `REPAYMENT` - Regular payment
- `REPAYMENT_AT_DISBURSEMENT` - Payment at disbursement
- `RECOVERY_REPAYMENT` - Recovery on written-off loans

#### Adjustment Transactions

- `WAIVE_INTEREST` - Interest waiver
- `WAIVE_CHARGES` - Penalty waiver
- `ACCRUAL` - Income accrual
- `ACCRUAL_ADJUSTMENT` - Accrual adjustment
- `CHARGE_ADJUSTMENT` - Charge adjustment
- `CHARGE_PAYMENT` - Charge payment
- `INTEREST_PAYMENT_WAIVER` - Interest waiver type
- `INTEREST_REFUND` - Return interest

#### Advanced Transactions

- `REAGE` - Loan re-aging
- `REAMORTIZE` - Re-amortization
- `CHARGE_OFF` - Charge-off
- `CONTRACT_TERMINATION` - Early termination
- `CAPITALIZED_INCOME` - Income capitalization
- `CAPITALIZED_INCOME_AMORTIZATION` - Amortization
- `BUY_DOWN_FEE` - Buy-down fee transaction
- `BUY_DOWN_FEE_AMORTIZATION` - Amortization of buy-down

#### Refund Transactions

- `REFUND` - Customer refund
- `REFUND_FOR_ACTIVE_LOAN` - Active loan refund
- `MERCHANT_ISSUED_REFUND` - Third-party refund
- `PAYOUT_REFUND` - Payout refund
- `CHARGE_REFUND` - Refund of charge
- `CREDIT_BALANCE_REFUND` - Credit balance refund
- `GOODWILL_CREDIT` - Goodwill adjustment

#### Transfer Transactions

- `INITIATE_TRANSFER` - Start inter-branch transfer
- `APPROVE_TRANSFER` - Accept at destination
- `WITHDRAW_TRANSFER` - Cancel transfer
- `REJECT_TRANSFER` - Reject transfer
- `INCOME_POSTING` - Income posting
- `CONTRA` - Reversal entry

### Transaction Processing Strategies (Pluggable)

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/transactionprocessor/`

| Strategy | Allocation Order |
|----------|------------------|
| `FineractStyleLoanRepaymentScheduleTransactionProcessor` | Penalties → Interest → Principal |
| `EarlyPaymentLoanRepaymentScheduleTransactionProcessor` | Optimized for early payment |
| `CreocoreLoanRepaymentScheduleTransactionProcessor` | Creocor MFI style |
| `InterestPrincipalPenaltyFeesOrderLoanRepaymentScheduleTransactionProcessor` | Interest → Principal → Penalty → Fees |
| `DuePenIntPriFeeLoanRepaymentScheduleTransactionProcessor` | Due-based: Penalties → Interest → Principal → Fees |
| `DuePenFeeIntPriLoanRepaymentScheduleTransactionProcessor` | Due-based: Penalties → Fees → Interest → Principal |

---

## 5. Event-Driven Architecture

### Business Events Framework

Events are published via `BusinessEventNotifierService` using `notifyPostBusinessEvent()`.

### Loan Business Events (40+ Types)

#### Application Lifecycle Events

- `LoanCreatedBusinessEvent`
- `LoanApplicationModifiedBusinessEvent`
- `LoanApprovedBusinessEvent`
- `LoanApprovedAmountChangedBusinessEvent`
- `LoanUndoApprovalEvent`
- `LoanRejectedEvent`

#### Disbursement Events

- `LoanDisbursalBusinessEvent`
- `LoanDisbursalUndoEvent`

#### Repayment Events

- `LoanRepaymentDueEvent`
- `LoanRepaymentOverdueEvent`
- `LoanBalanceChangedBusinessEvent`

#### Transaction Events (Pre and Post)

- `LoanTransactionMakeRepaymentPreBusinessEvent`
- `LoanTransactionMakeRepaymentPostBusinessEvent`
- `LoanTransactionAccrualActivityPostEvent`
- `LoanChargePaymentPostBusinessEvent`
- `LoanChargebackTransactionBusinessEvent`
- `LoanChargeOffPreBusinessEvent` / `LoanChargeOffPostBusinessEvent`
- `LoanTransactionContractTerminationPostBusinessEvent`
- `LoanRefundPostBusinessEvent`

#### Charge Events

- `LoanAddChargeBusinessEvent`
- `LoanUpdateChargeBusinessEvent`
- `LoanDeleteChargeBusinessEvent`
- `LoanWaiveChargeBusinessEvent`

#### Status Events

- `LoanStatusChangedBusinessEvent`

#### Delinquency Events

- `LoanDelinquencyRangeChangeBusinessEvent`
- `LoanAccountDelinquencyPauseChangedBusinessEvent`

#### Adjustment Events

- `LoanReAmortizeEvent`
- `LoanReAgeEvent`
- `LoanRescheduledDueAdjustScheduleEvent`
- `LoanAccountSnapshotBusinessEvent`

---

## 6. Batch Processing & COB (Close of Business)

### COB Processing Framework

**Location:** `fineract-cob/` module

**Interface:** `LoanCOBBusinessStep` extends `COBBusinessStep<Loan>`

### COB Business Steps (13 Implementations)

**Location:** `fineract-provider/src/main/java/org/apache/fineract/cob/loan/`

| Step | Description |
|------|-------------|
| `AccrualActivityPostingBusinessStep` | Records accrual activity as transactions |
| `AddPeriodicAccrualEntriesBusinessStep` | Creates periodic accrual entries |
| `ApplyChargeToOverdueLoansBusinessStep` | Applies penalty charges to overdue installments |
| `BuyDownFeeAmortizationBusinessStep` | Amortizes buy-down fees over loan term |
| `CapitalizedIncomeAmortizationBusinessStep` | Amortizes capitalized income |
| `CheckDueInstallmentsBusinessStep` | Identifies installments due today |
| `CheckLoanRepaymentDueBusinessStep` | Checks if repayment is due |
| `CheckLoanRepaymentOverdueBusinessStep` | Identifies overdue payments |
| `LoanInterestRecalculationCOBBusinessStep` | Recalculates floating rate interest |
| `SetLoanDelinquencyTagsBusinessStep` | Tags loans based on delinquency buckets |
| `UpdateLoanArrearsAgingBusinessStep` | Updates aging metrics |
| `LoanAccountOwnerTransferBusinessStep` | Handles external investor transfers |

### Batch Job Tasklets

**Location:** `fineract-provider/src/main/java/org/apache/fineract/portfolio/loanaccount/jobs/`

- `ApplyChargeToOverdueLoanInstallmentTasklet`
- `AddAccrualEntriesTasklet`
- `AddPeriodicAccrualEntriesForLoansTasklet`
- `AccrualActivityPostingTasklet`
- `ApplyHolidaysToLoansTasklet`
- `RecalculateInterestForLoanTasklet`
- `GenerateLoanlossProvisioningTasklet`
- `TransferFeeChargeForLoansTasklet`
- `SetLoanDelinquencyTagsTasklet`
- `UpdateLoanArrearsAgeingTasklet`

---

## 7. Persistence Layer

### Repository Pattern

Each entity has a Spring Data JPA repository.

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/`

| Repository | Purpose |
|------------|---------|
| `LoanRepository` | Main loan entity persistence |
| `LoanTransactionRepository` | Transaction history |
| `LoanRepaymentScheduleInstallmentRepository` | Schedule installments |
| `LoanChargeRepository` | Loan charges |
| `LoanCollateralManagementRepository` | Collateral tracking |
| `LoanDisbursementDetailsRepository` | Disbursement tranches |
| `LoanStatusChangeHistoryRepository` | Audit trail of status changes |
| `LoanTermVariationsRepository` | Term adjustments |
| `LoanRescheduleRequestRepository` | Reschedule requests |

### Database Tables

| Table | Description |
|-------|-------------|
| `m_loan` | Core loan data |
| `m_loan_transaction` | All transactions |
| `m_loan_repayment_schedule` | Scheduled payments |
| `m_loan_charge` | Loan charges |
| `m_loan_collateral` | Collateral linked to loan |
| `m_loan_collateral_management` | Collateral transaction history |
| `m_loan_disbursement_detail` | Disbursement tranches |
| `m_loan_officer_assignment_history` | Officer changes |
| `m_loan_term_variations` | Schedule variations |
| `m_loan_status_change_history` | Status audit trail |

---

## 8. Schedule Generation & Interest Calculation

### Schedule Generator

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/loanschedule/domain/LoanScheduleGenerator.java`

**Key Methods:**

- `generate()` - Create initial schedule with charges and holidays
- `rescheduleNextInstallments()` - Reschedule from date forward
- `calculatePrepaymentAmount()` - Early payoff calculation
- `getPeriodInterestTillDate()` - Partial period interest

### Amortization Methods

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/AmortizationMethod.java`

- `EQUAL_INSTALLMENTS` - Fixed EMI
- `EQUAL_PRINCIPAL` - Fixed principal payment
- `INTEREST_FLAT` - Interest flat rate
- `DECLINING_BALANCE` - Declining balance

### Interest Calculation Methods

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/InterestMethod.java`

- `FLAT` - Flat interest on original principal
- `DECLINING_BALANCE` - Interest on remaining balance
- `DECLINING_BALANCE_EOM` - Declining balance end-of-month
- `DECLINING_BALANCE_DAILY` - Declining balance daily

### Interest Calculation Periods

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/InterestCalculationPeriodMethod.java`

- `DAILY` - Interest calculated daily
- `SAME_AS_REPAYMENT_PERIOD` - Interest per repayment period
- `DAILY_CUMMULATIVE` - Cumulative daily

### Interest Recalculation Compounding

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanproduct/domain/InterestRecalculationCompoundingMethod.java`

- `NONE` - No recalculation
- `INTEREST` - Recalculate interest only
- `FEE` - Compound with fees
- `PENALTY` - Compound with penalties
- `INTEREST_AND_FEE` - Both interest and fees
- `INTEREST_AND_PENALTY` - Both interest and penalties
- `INTEREST_FEE_AND_PENALTY` - All components

---

## 9. Additional Advanced Features

### Delinquency Management

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/delinquency/`

- Delinquency buckets and ranges
- Delinquency tagging (paused loans)
- Delinquency action tracking
- Delinquency pause management

### Interest Pause

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/interestpauses/`

- Pause interest accrual on delinquent loans
- Resume on payment catch-up

### Loan Rescheduling

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/rescheduleloan/`

- `LoanRescheduleRequest` entity with reschedule parameters
- New principal, interest, term configuration
- Re-amortization strategy

### Account Transfer

- Initiate, approve, reject, withdraw transfers
- Inter-branch loan account transfers
- External asset owner transfers (`fineract-investor` module)

### Collateral Management

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/collateral/`

- Collateral tracking by loan
- Collateral management transaction history
- Release on loan closure

### Guarantor Management

**Location:** `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/guarantor/`

- Link guarantors to loans
- Guarantor recovery operations

### Group Loan Individual Monitoring (GLIM)

- Track individual loans within group
- Individual monitoring and repayment

---

## 10. Architecture Pattern Summary

Apache Fineract implements a **Domain-Driven Design (DDD)** architecture with:

1. **Rich Domain Model** - Complex Loan, LoanTransaction, and schedule entities with embedded business logic
2. **Service Layer** - Separation into read and write services with clear interfaces
3. **Repository Pattern** - Data access abstraction using Spring Data JPA
4. **Event-Driven** - Asynchronous business events for cross-module communication
5. **Pluggable Strategies** - Transaction processors and schedule generators are pluggable
6. **State Machine** - Explicit state transitions with validation
7. **Batch Processing** - Day-end processing via configurable COB business steps
8. **Audit Trail** - Status change history tracking for compliance
9. **Extensibility** - Hook points for custom business steps, processors, and event listeners
10. **Multi-tenant** - All processing supports per-tenant isolation

---

## Statistics

- **Total Java files in fineract-loan module:** 654
- **Loan account specific files:** 408
- **Core modules:**
  - Portfolio management (loan products, accounts, charges)
  - Close of Business (COB) processing
  - Event publishing and handling
  - Batch job processing
  - Accounting integration
