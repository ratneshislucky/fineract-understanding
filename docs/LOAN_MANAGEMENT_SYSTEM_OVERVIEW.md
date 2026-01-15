# Apache Fineract Loan Management System Overview

This document provides a comprehensive overview of the loan management system architecture in Apache Fineract.

---

## Architecture Overview

The loan platform follows a **modular, layered architecture** with CQRS-like principles:

```
┌─────────────────────────────────────────────────────────────┐
│                      API Layer                               │
│              (LoansApiResource - REST endpoints)             │
├─────────────────────────────────────────────────────────────┤
│                   Command Handling Layer                     │
│        (Command Pattern - DisburseLoanCommandHandler, etc.)  │
├─────────────────────────────────────────────────────────────┤
│                Platform Service Layer                        │
│   ┌─────────────────────┐  ┌─────────────────────────────┐  │
│   │   Read Services     │  │     Write Services          │  │
│   │ LoanReadPlatformSvc │  │ LoanWritePlatformService    │  │
│   │ LoanChargeReadSvc   │  │ LoanApplicationWriteSvc     │  │
│   └─────────────────────┘  └─────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    Domain Layer                              │
│     (Loan, LoanTransaction, LoanRepaymentSchedule, etc.)     │
├─────────────────────────────────────────────────────────────┤
│                  Data Access Layer                           │
│              (LoanRepository, Mappers, DTOs)                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Modules

| Module | Purpose |
|--------|---------|
| `fineract-loan` | Core loan implementation (domain, services, handlers) |
| `fineract-provider` | API resources and command handlers |
| `fineract-core` | Shared enums and base classes |
| `fineract-progressive-loan` | Progressive loan variant |
| `fineract-investor` | Investor-related features |

---

## Core Domain Entities

Located in `fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/domain/`:

### 1. Loan (Aggregate Root)

The main loan entity containing:

- **Account Identification**: `accountNumber`, `externalId`
- **Client/Group Linkage**: References to client or group
- **Loan Product Reference**: Configuration from loan product
- **Financial Amounts**:
  - `proposedPrincipal`
  - `approvedPrincipal`
  - `netDisbursalAmount`
- **Term Information**: `termFrequency`, `termPeriodFrequencyType`
- **Key Lifecycle Dates**:
  - `submittedOnDate`
  - `approvedOnDate`
  - `actualDisbursementDate`
  - `closedOnDate`
  - `writtenOffOnDate`
- **Collections**: Charges, Collateral, Repayment schedules, Transactions, Term variations

### 2. LoanTransaction

All loan transactions including:
- Disbursement
- Repayment
- Interest Waiver
- Charge Refund
- Write-off
- Charge-off

Key attributes:
- Transaction type enum
- Amount breakdown (Principal, Interest, Fees, Penalties)
- Reversal and adjustment support
- External ID for idempotency

### 3. LoanRepaymentScheduleInstallment

Individual installment in repayment schedule:
- Installment number and dates (fromDate, dueDate)
- Amount components: Principal, Interest, Fees, Penalties
- Completion tracking: Completed amounts, waived amounts, written-off amounts
- Accrual tracking for income posting

### 4. LoanCharge

Charges applied to loans:
- **Calculation Types**: Fixed, Percentage, Percentage of principal, Percentage of interest
- **Charge Timing**: At origination, At disbursement, At specific installment, On overdue installment
- **Payment Modes**: Regular payment, Auto payment
- **Amount Tracking**: Total, paid, waived, written-off

### 5. LoanStatus

Enum defining loan lifecycle states:
- `SUBMITTED_AND_PENDING_APPROVAL`
- `APPROVED`
- `ACTIVE` (Disbursed)
- `TRANSFER_IN_PROGRESS`
- `TRANSFER_ON_HOLD`
- `CLOSED_WRITTEN_OFF`
- `CLOSED_OBLIGATIONS_MET`
- `CLOSED_RESCHEDULED`
- `CLOSED_REJECTED`
- `CLOSED_WITHDRAWN`
- `CLOSED_CHARGED_OFF`

### 6. Supporting Entities

- `LoanCollateral` - Collateral management
- `LoanTermVariations` - Term modifications
- `LoanDisbursementDetails` - Multi-tranche disbursement details
- `GroupLoanIndividualMonitoringAccount` (GLIM) - Group loan with individual monitoring
- `PostDatedChecks` - Post-dated check tracking
- `LoanInterestRecalculationDetails` - Interest recalculation configuration
- `LoanTopupDetails` - Top-up loan details
- `LoanApprovedAmountHistory` - Historical tracking of approved amounts
- `LoanOfficerAssignmentHistory` - Loan officer history

---

## Platform Service Layer

### Read Services (Query Side)

| Service | Purpose |
|---------|---------|
| `LoanReadPlatformService` | Main interface for querying loan data |
| `LoanChargeReadPlatformService` | Charge-related queries |
| `LoanTransactionReadService` | Transaction queries |
| `LoanScheduleCalculationPlatformService` | Schedule calculations |
| `GLIMAccountInfoReadPlatformService` | Group Loan Individual Monitoring queries |

### Write Services (Command Side)

| Service | Purpose |
|---------|---------|
| `LoanApplicationWritePlatformService` | Loan lifecycle (submit, approve, reject, withdraw) |
| `LoanWritePlatformService` | Main write operations (disburse, repay, write-off) |
| `LoanAccountDomainService` | Domain-level operations (repayment, refund, disbursement) |

### Key Service Methods

**LoanApplicationWritePlatformService:**
```java
submitApplication(JsonCommand)           // Create new loan application
modifyApplication(Long loanId, JsonCommand)  // Update pending application
approveApplication(Long loanId, JsonCommand) // Approve loan
undoApplicationApproval(Long loanId, JsonCommand) // Revert approval
rejectApplication(Long loanId, JsonCommand)  // Reject application
applicantWithdrawsFromApplication(Long loanId, JsonCommand)
```

**LoanWritePlatformService:**
```java
disburseLoan(Long loanId, JsonCommand, Boolean isAccountTransfer)
undoLoanDisbursal(Long loanId, JsonCommand)
makeLoanRepayment(LoanTransactionType, Long loanId, JsonCommand, boolean isRecovery)
adjustLoanTransaction(Long loanId, Long transactionId, JsonCommand)
chargebackLoanTransaction(Long loanId, Long transactionId, JsonCommand)
waiveInterestOnLoan(Long loanId, JsonCommand)
writeOff(Long loanId, JsonCommand)
closeLoan(Long loanId, JsonCommand)
chargeOff(JsonCommand)
forecloseLoan(Long loanId, JsonCommand)
```

---

## Loan Lifecycle Operations

### State Machine

```
┌──────────────────┐   approve   ┌──────────┐   disburse   ┌────────┐
│ PENDING_APPROVAL │ ──────────► │ APPROVED │ ───────────► │ ACTIVE │
└──────────────────┘             └──────────┘              └────────┘
        │                              │                        │
        ▼                              ▼                        ▼
   WITHDRAWN                      REJECTED              CLOSED_OBLIGATIONS_MET
                                                        CLOSED_WRITTEN_OFF
                                                        CLOSED_CHARGED_OFF
                                                        CLOSED_RESCHEDULED
```

### 1. Loan Creation & Approval Process

```
SUBMITTED_AND_PENDING_APPROVAL → APPROVED → ACTIVE (upon disbursement)
```

Operations:
- `submitApplication()` - Create loan application (PENDING state)
- `modifyApplication()` - Modify pending application terms
- `approveApplication()` - Move to APPROVED state
- `undoApplicationApproval()` - Revert to PENDING state
- `rejectApplication()` - Move to CLOSED_REJECTED
- `applicantWithdrawsFromApplication()` - Move to CLOSED_WITHDRAWN

### 2. Disbursement

```
APPROVED → ACTIVE
```

Operations:
- `disburseLoan()` - Disburse full amount or tranche
- `undoLoanDisbursal()` - Reverse disbursement
- `addAndDeleteLoanDisburseDetails()` - Manage multi-disbursement tranches
- `updateDisbursementDateAndAmountForTranche()` - Modify future disbursements

### 3. Repayment Processing

```
ACTIVE → (with repayments) → CLOSED_OBLIGATIONS_MET
```

Operations:
- `makeLoanRepayment()` - Record repayment transaction
- `adjustLoanTransaction()` - Adjust recorded repayment
- `chargebackLoanTransaction()` - Reverse repayment
- `waiveInterestOnLoan()` - Waive interest charges
- `makeLoanRefund()` - Refund overpaid amounts
- `creditBalanceRefund()` - Refund credit balance

### 4. Loan Closure

```
ACTIVE → CLOSED_OBLIGATIONS_MET / CLOSED_WRITTEN_OFF / CLOSED_CHARGED_OFF
```

Operations:
- `closeLoan()` - Close loan when obligations met
- `closeAsRescheduled()` - Close and create rescheduled loan
- `writeOff()` - Write-off remaining balance
- `chargeOff()` - Mark loan as charge-off
- `forecloseLoan()` - Foreclose loan before maturity

---

## API Endpoints

Main API Resource: `LoansApiResource.java` in `fineract-provider`

### Loan Application Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/loans` | Create loan application |
| `PUT` | `/loans/{loanId}` | Modify pending application |
| `DELETE` | `/loans/{loanId}` | Delete pending application |
| `GET` | `/loans/template` | Get loan template |
| `GET` | `/loans/{loanId}/template` | Get loan template with existing data |

### Loan Query Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/loans` | List all loans (paginated) |
| `GET` | `/loans/{loanId}` | Get loan details |
| `GET` | `/loans/{loanId}/repaymentschedule` | Get repayment schedule |
| `GET` | `/loans/{loanId}/transactions` | Get all transactions |
| `GET` | `/loans/{loanId}/transactions/{transactionId}` | Get single transaction |

### Loan Action Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/loans/{loanId}?command=approve` | Approve loan |
| `POST` | `/loans/{loanId}?command=disburse` | Disburse loan |
| `POST` | `/loans/{loanId}?command=undoapproval` | Undo approval |
| `POST` | `/loans/{loanId}?command=undodisbursal` | Undo disbursement |
| `POST` | `/loans/{loanId}?command=reject` | Reject application |
| `POST` | `/loans/{loanId}?command=withdrawnByApplicant` | Withdraw application |

### Transaction Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/loans/{loanId}/transactions?command=repayment` | Make repayment |
| `POST` | `/loans/{loanId}/transactions?command=waiveinterest` | Waive interest |
| `POST` | `/loans/{loanId}/transactions?command=writeoff` | Write-off loan |
| `POST` | `/loans/{loanId}/transactions?command=close` | Close loan |
| `POST` | `/loans/{loanId}/transactions?command=chargeOff` | Charge-off loan |
| `PUT` | `/loans/{loanId}/transactions/{transactionId}` | Adjust transaction |

### Charge Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/loans/{loanId}/charges` | Add charge to loan |
| `PUT` | `/loans/{loanId}/charges/{chargeId}` | Update charge |
| `POST` | `/loans/{loanId}/charges/{chargeId}?command=waive` | Waive charge |
| `POST` | `/loans/{loanId}/charges/{chargeId}?command=pay` | Pay charge |

---

## Transaction Processing Strategies

The system uses a **Strategy Pattern** for transaction processing with multiple implementations:

| Strategy | Description |
|----------|-------------|
| Mifos Style | Default Mifos transaction processing |
| Fineract Style | Fineract-specific processing |
| RBI (India) | Reserve Bank of India compliant |
| Principal-Interest-Penalty-Fees | Allocates in P-I-P-F order |
| Interest-Principal-Penalty-Fees | Allocates in I-P-P-F order |
| Heavens Family | Custom for Heavens Family MFI |
| Creocore | Custom for Creocore |
| Early Payment | Handles early payment scenarios |
| Due-Pen-Fee-Int-Pri-InAdvance | Due amounts first, then in-advance |
| Due-Pen-Int-Pri-Fee-InAdvance | Alternative allocation order |

---

## Command Handling Pattern

Each write operation follows the Command Pattern:

```
1. API Resource receives HTTP request
       ↓
2. Command wrapper created with entity type and action
       ↓
3. CommandWrapperBuilder constructs typed command
       ↓
4. PortfolioCommandSourceWritePlatformService routes to handler
       ↓
5. Specific CommandHandler processes (e.g., DisburseLoanCommandHandler)
       ↓
6. Platform Service executes business logic
       ↓
7. Domain Service performs domain operations
       ↓
8. Repositories persist changes
       ↓
9. Business Events published for async processing
       ↓
10. Response returned to client
```

Command handlers are located at:
`fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/handler/`

---

## Directory Structure

```
fineract-loan/src/main/java/org/apache/fineract/portfolio/loanaccount/
├── api/                          # API constants and Swagger definitions
├── command/                      # Command objects for write operations
├── data/                         # DTOs (Data Transfer Objects)
├── domain/                       # Core domain entities and repositories
│   ├── transactionprocessor/     # Strategy patterns for transaction processing
│   ├── arrears/                  # Arrears management
│   ├── reaging/                  # Loan re-aging functionality
│   └── reamortization/           # Loan re-amortization
├── handler/                      # Command handlers
├── service/                      # Business logic services
│   └── schedule/                 # Schedule-related services
├── loanschedule/                 # Loan schedule generation and calculations
│   ├── domain/                   # Schedule domain objects
│   └── service/                  # Schedule services
├── mapper/                       # Entity to DTO mappers
├── rescheduleloan/               # Loan rescheduling functionality
└── serialization/                # JSON serialization helpers
```

---

## Key Integration Points

| Integration | Description |
|-------------|-------------|
| **Accounting** | Journal entry posting via `LoanJournalEntryPoster` |
| **Payment Detail** | Integration with `PaymentDetail` for payment methods |
| **Client/Group** | Links to client and group entities |
| **Loan Product** | Links to loan product for configuration |
| **Charges** | Integration with charge management |
| **Collateral** | Links to collateral management |
| **Guarantors** | Guarantor management and recovery |
| **Calendar** | Meeting-based scheduling |
| **Standing Instructions** | Automatic payment scheduling |
| **Savings Accounts** | Account linking for automatic payments |
| **Rates** | Floating interest rate support |
| **Delinquency** | Delinquency tagging and management |
| **Business Events** | Event-driven architecture for async processing |

---

## Repositories and Data Access

### Key Repository Interfaces

- `LoanRepository` - Main loan persistence
- `LoanTransactionRepository` - Transaction persistence
- `LoanRepaymentScheduleInstallmentRepository` - Schedule installments
- `LoanChargeRepository` - Charge persistence
- `LoanCollateralManagementRepository` - Collateral data
- `LoanDisbursementDetailsRepository` - Disbursement details
- `LoanTermVariationsRepository` - Term variations
- `LoanApprovedAmountHistoryRepository` - Approval history

---

## Mappers and DTO Conversions

### Key Mappers

| Mapper | Conversion |
|--------|------------|
| `LoanMapper` | Loan → LoanAccountData |
| `LoanTransactionMapper` | LoanTransaction → LoanTransactionData |
| `LoanChargeMapper` | LoanCharge → LoanChargeData |
| `LoanCollateralManagementMapper` | Collateral entities |
| `LoanTermVariationsMapper` | Term variation entities |

### Key DTOs

- `LoanAccountData` - Complete loan details
- `LoanTransactionData` - Transaction details
- `LoanChargeData` - Charge information
- `DisbursementData` - Disbursement details
- `LoanApprovalData` - Approval information
- `LoanScheduleData` - Schedule information
- `RepaymentScheduleRelatedLoanData` - Schedule-related data
- `LoanSummaryData` - Summary information

---

## Architecture Benefits

This architecture provides:

- **Modularity** - Clear separation of concerns across layers
- **Extensibility** - Strategy patterns for transaction processing and loan schedules
- **Testability** - Service interfaces allow for mocking and testing
- **Auditability** - Event-driven architecture supports business event tracking
- **Flexibility** - Multi-strategy support for different MFI requirements
- **Scalability** - Async business event processing allows distributed processing
