# Apache Fineract Loan Product Configuration Guide

This document explains how loan products are defined, the configuration options available, and what differentiates one product from another.

---

## Overview

A **Loan Product** in Fineract is a template that defines the terms, conditions, and behavior of loans. When creating an actual loan, the product's settings are inherited, with some parameters being overridable at the loan level.

**Key Files:**
- Entity: `fineract-loan/.../loanproduct/domain/LoanProduct.java`
- DTO: `fineract-loan/.../loanproduct/data/LoanProductData.java`
- API: `fineract-provider/.../loanproduct/api/LoanProductsApiResource.java`

---

## User Perspective: Creating a Loan Product

From a user/admin perspective, creating a loan product involves configuring parameters via the API or UI. The system provides:

1. **Template endpoint** (`GET /loanproducts/template`) - Returns all available options
2. **Create endpoint** (`POST /loanproducts`) - Creates product with selected configuration
3. **Validation** - System validates parameter combinations

### Ease of Use

| Aspect | Assessment |
|--------|------------|
| **Basic Products** | Easy - just set principal, interest, term, repayment frequency |
| **Standard MFI Products** | Moderate - requires understanding of grace periods, charges, amortization |
| **Advanced Products** | Complex - payment allocation strategies, interest recalculation, floating rates |

---

## Configuration Categories

### 1. Basic Product Information

| Parameter | Description | Example |
|-----------|-------------|---------|
| `name` | Unique product name | "Microenterprise Loan" |
| `shortName` | Short identifier (4 chars) | "MEL" |
| `description` | Product description | "Loan for small businesses" |
| `fundId` | Associated fund | Fund ID |
| `startDate` / `closeDate` | Product availability period | 2024-01-01 to 2025-12-31 |

---

### 2. Principal Amount Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| `principal` | Default principal amount | 10,000 |
| `minPrincipal` | Minimum allowed | 1,000 |
| `maxPrincipal` | Maximum allowed | 100,000 |
| `currency` | Loan currency | USD, INR, KES |

---

### 3. Interest Rate Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| `interestRatePerPeriod` | Default interest rate | 2.0 (per month) |
| `minInterestRatePerPeriod` | Minimum rate | 1.0 |
| `maxInterestRatePerPeriod` | Maximum rate | 3.0 |
| `interestRateFrequencyType` | Rate period | MONTHS, YEARS |

#### Interest Method (`interestType`)

| Value | Description | Use Case |
|-------|-------------|----------|
| **DECLINING_BALANCE** | Interest on outstanding principal | Standard loans, reduces as principal paid |
| **FLAT** | Fixed interest on original principal | Simple calculation, higher effective rate |

#### Interest Calculation Period (`interestCalculationPeriodType`)

| Value | Description | Use Case |
|-------|-------------|----------|
| **DAILY** | Calculate interest daily | Precise calculation, accounts for partial periods |
| **SAME_AS_REPAYMENT_PERIOD** | Calculate at repayment frequency | Simpler, monthly/weekly calculation |

---

### 4. Repayment Term Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| `numberOfRepayments` | Default installments | 12 |
| `minNumberOfRepayments` | Minimum installments | 3 |
| `maxNumberOfRepayments` | Maximum installments | 36 |
| `repaymentEvery` | Frequency interval | 1 (every 1 month) |
| `repaymentFrequencyType` | Frequency type | DAYS, WEEKS, MONTHS, YEARS |

---

### 5. Amortization Method (`amortizationType`)

| Value | Description | Behavior |
|-------|-------------|----------|
| **EQUAL_INSTALLMENTS** | EMI - Equal Monthly Installments | Same payment amount each period; principal increases, interest decreases |
| **EQUAL_PRINCIPAL** | Equal principal payments | Principal same each period; total payment decreases over time |

---

### 6. Grace Period Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| `graceOnPrincipalPayment` | Periods before principal due | 3 (no principal for 3 months) |
| `graceOnInterestPayment` | Periods before interest due | 1 (no interest for 1 month) |
| `graceOnInterestCharged` | Periods interest-free | 1 (no interest charged) |
| `graceOnArrearsAgeing` | Grace before arrears aging | 5 (days) |

---

## 7. Payment Allocation Strategies (PIC vs CIP)

This is one of the most important differentiators between loan products. It defines **how payments are allocated** across principal, interest, charges (fees), and penalties.

### Transaction Processing Strategy

Set via `transactionProcessingStrategyCode`. Available strategies:

| Strategy Code | Allocation Order | Description |
|---------------|------------------|-------------|
| `mifos-standard-strategy` | Penalty → Fee → Interest → Principal | Mifos default |
| `principal-interest-penalties-fees-order-strategy` | Principal → Interest → Penalty → Fee | **PIC-style** - Principal first |
| `interest-principal-penalties-fees-order-strategy` | Interest → Principal → Penalty → Fee | **CIP-style** - Interest first |
| `penalties-fees-interest-principal-order-strategy` | Penalty → Fee → Interest → Principal | Charges first |
| `advanced-payment-allocation-strategy` | Configurable per transaction type | Full control |

### Advanced Payment Allocation Strategy

For fine-grained control, use `advanced-payment-allocation-strategy` with custom rules.

#### Payment Allocation Types

Payments are allocated in order across these buckets:

| Due Type | Components |
|----------|------------|
| **PAST_DUE** | PAST_DUE_PENALTY, PAST_DUE_FEE, PAST_DUE_INTEREST, PAST_DUE_PRINCIPAL |
| **DUE** | DUE_PENALTY, DUE_FEE, DUE_INTEREST, DUE_PRINCIPAL |
| **IN_ADVANCE** | IN_ADVANCE_PENALTY, IN_ADVANCE_FEE, IN_ADVANCE_INTEREST, IN_ADVANCE_PRINCIPAL |

#### Example: PIC (Principal-Interest-Charges) Configuration

```json
{
  "transactionType": "REPAYMENT",
  "paymentAllocationOrder": [
    "PAST_DUE_PRINCIPAL",
    "PAST_DUE_INTEREST",
    "PAST_DUE_FEE",
    "PAST_DUE_PENALTY",
    "DUE_PRINCIPAL",
    "DUE_INTEREST",
    "DUE_FEE",
    "DUE_PENALTY",
    "IN_ADVANCE_PRINCIPAL",
    "IN_ADVANCE_INTEREST",
    "IN_ADVANCE_FEE",
    "IN_ADVANCE_PENALTY"
  ],
  "futureInstallmentAllocationRule": "NEXT_INSTALLMENT"
}
```

#### Example: CIP (Charges-Interest-Principal) Configuration

```json
{
  "transactionType": "REPAYMENT",
  "paymentAllocationOrder": [
    "PAST_DUE_PENALTY",
    "PAST_DUE_FEE",
    "PAST_DUE_INTEREST",
    "PAST_DUE_PRINCIPAL",
    "DUE_PENALTY",
    "DUE_FEE",
    "DUE_INTEREST",
    "DUE_PRINCIPAL",
    "IN_ADVANCE_PENALTY",
    "IN_ADVANCE_FEE",
    "IN_ADVANCE_INTEREST",
    "IN_ADVANCE_PRINCIPAL"
  ],
  "futureInstallmentAllocationRule": "NEXT_INSTALLMENT"
}
```

#### Transaction Types for Allocation Rules

Each transaction type can have its own allocation order:

| Transaction Type | Description |
|------------------|-------------|
| `DEFAULT` | Default for unspecified types |
| `REPAYMENT` | Standard loan repayment |
| `DOWN_PAYMENT` | Down payment allocation |
| `MERCHANT_ISSUED_REFUND` | Merchant refund |
| `PAYOUT_REFUND` | Payout refund |
| `GOODWILL_CREDIT` | Goodwill credit |
| `CHARGE_REFUND` | Charge refund |
| `CHARGE_ADJUSTMENT` | Charge adjustment |
| `WAIVE_INTEREST` | Interest waiver |
| `CHARGE_PAYMENT` | Charge payment |
| `INTEREST_REFUND` | Interest refund |

#### Future Installment Allocation Rules

| Rule | Behavior |
|------|----------|
| `NEXT_INSTALLMENT` | Excess goes to next upcoming installment |
| `LAST_INSTALLMENT` | Excess goes to final installment |
| `REAMORTIZATION` | Excess triggers loan reamortization |

---

## 8. Interest Recalculation

Enable dynamic interest recalculation based on actual payment behavior.

| Parameter | Options |
|-----------|---------|
| `isInterestRecalculationEnabled` | true/false |
| `interestRecalculationCompoundingMethod` | NONE, INTEREST, FEE, INTEREST_AND_FEE |
| `rescheduleStrategyMethod` | RESCHEDULE_NEXT_REPAYMENTS, REDUCE_NUMBER_OF_INSTALLMENTS, REDUCE_EMI_AMOUNT |
| `recalculationRestFrequencyType` | DAILY, WEEKLY, MONTHLY, SAME_AS_REPAYMENT_PERIOD |
| `preClosureInterestCalculationStrategy` | Till pre-close date, till rest frequency date |

---

## 9. Schedule Type Configuration

| Parameter | Options | Description |
|-----------|---------|-------------|
| `loanScheduleType` | CUMULATIVE, PROGRESSIVE | Schedule calculation method |
| `loanScheduleProcessingType` | HORIZONTAL, VERTICAL | Processing approach |

**CUMULATIVE**: Traditional schedule - all periods calculated upfront
**PROGRESSIVE**: Dynamic schedule - recalculates based on actual transactions

---

## 10. Multi-Disbursement (Tranche) Configuration

| Parameter | Description |
|-----------|-------------|
| `multiDisburseLoan` | Enable multiple disbursements |
| `maxTrancheCount` | Maximum number of tranches |
| `outstandingLoanBalance` | Maximum outstanding at any time |

---

## 11. Charges and Fees

Associate predefined charges with the product:

```json
{
  "charges": [
    { "id": 1, "name": "Processing Fee", "chargeTimeType": "Disbursement" },
    { "id": 2, "name": "Late Fee", "chargeTimeType": "Overdue Installment" }
  ]
}
```

---

## 12. Accounting Configuration

| Rule | Description |
|------|-------------|
| `NONE` | No accounting entries |
| `CASH_BASED` | Cash accounting |
| `ACCRUAL_UPFRONT` | Accrual at disbursement |
| `ACCRUAL_PERIODIC` | Periodic accrual |

With account mappings for:
- Fund source
- Loan portfolio
- Interest/fee/penalty income
- Overpayment liability
- Write-off expense

---

## 13. Delinquency Configuration

| Parameter | Description |
|-----------|-------------|
| `overdueDaysForNPA` | Days before NPA classification |
| `delinquencyBucketId` | Associated delinquency bucket |
| `enableInstallmentLevelDelinquency` | Track at installment level |
| `dueDaysForRepaymentEvent` | Days before due for event |
| `overDueDaysForRepaymentEvent` | Days after due for event |

---

## 14. Advanced Features

### Down Payment
```json
{
  "enableDownPayment": true,
  "disbursedAmountPercentageForDownPayment": 10,
  "enableAutoRepaymentForDownPayment": true
}
```

### Floating Interest Rates
```json
{
  "isLinkedToFloatingInterestRates": true,
  "floatingRatesId": 1,
  "interestRateDifferential": 2.0,
  "minDifferentialLendingRate": 1.0,
  "maxDifferentialLendingRate": 5.0
}
```

### Variable Installments
```json
{
  "allowVariableInstallments": true,
  "minimumGap": 7,
  "maximumGap": 60
}
```

### Borrower Cycle Variations
Allow different terms based on repeat borrower cycle:
```json
{
  "useBorrowerCycle": true,
  "principalVariationsForBorrowerCycle": [
    { "borrowerCycleNumber": 1, "defaultValue": 5000, "minValue": 1000, "maxValue": 10000 },
    { "borrowerCycleNumber": 2, "defaultValue": 15000, "minValue": 5000, "maxValue": 25000 }
  ]
}
```

---

## What Makes Product A Different from Product B

Here's a comparison showing how different configurations create distinct products:

| Configuration | Product A: "Quick Cash" | Product B: "Business Growth" |
|---------------|-------------------------|------------------------------|
| **Principal** | 500 - 5,000 | 10,000 - 100,000 |
| **Interest Rate** | 3% per month (FLAT) | 1.5% per month (DECLINING) |
| **Term** | 1 - 6 months | 12 - 36 months |
| **Repayment** | Weekly | Monthly |
| **Amortization** | Equal Installments | Equal Principal |
| **Grace Period** | None | 2 months on principal |
| **Payment Strategy** | CIP (charges first) | PIC (principal first) |
| **Interest Recalc** | Disabled | Enabled (daily) |
| **Multi-Disburse** | No | Yes (up to 3 tranches) |
| **Down Payment** | No | Yes (10%) |
| **Charges** | Processing fee only | Processing + insurance fee |

---

## API Reference

### Create Loan Product

```
POST /fineract-provider/api/v1/loanproducts
```

### Minimal Request Example

```json
{
  "name": "Microenterprise Loan",
  "shortName": "MEL",
  "currencyCode": "USD",
  "digitsAfterDecimal": 2,
  "inMultiplesOf": 1,
  "principal": 10000,
  "numberOfRepayments": 12,
  "repaymentEvery": 1,
  "repaymentFrequencyType": 2,
  "interestRatePerPeriod": 2,
  "interestRateFrequencyType": 2,
  "interestType": 0,
  "interestCalculationPeriodType": 1,
  "amortizationType": 1,
  "transactionProcessingStrategyCode": "mifos-standard-strategy",
  "accountingRule": 1,
  "locale": "en",
  "dateFormat": "dd MMMM yyyy"
}
```

### Full Request with Advanced Payment Allocation

```json
{
  "name": "PIC Allocation Product",
  "shortName": "PICA",
  "currencyCode": "USD",
  "digitsAfterDecimal": 2,
  "principal": 10000,
  "minPrincipal": 1000,
  "maxPrincipal": 50000,
  "numberOfRepayments": 12,
  "minNumberOfRepayments": 3,
  "maxNumberOfRepayments": 24,
  "repaymentEvery": 1,
  "repaymentFrequencyType": 2,
  "interestRatePerPeriod": 1.5,
  "interestRateFrequencyType": 2,
  "interestType": 0,
  "interestCalculationPeriodType": 0,
  "amortizationType": 1,
  "transactionProcessingStrategyCode": "advanced-payment-allocation-strategy",
  "loanScheduleType": "PROGRESSIVE",
  "paymentAllocation": [
    {
      "transactionType": "DEFAULT",
      "paymentAllocationOrder": [
        "PAST_DUE_PRINCIPAL",
        "PAST_DUE_INTEREST",
        "PAST_DUE_FEE",
        "PAST_DUE_PENALTY",
        "DUE_PRINCIPAL",
        "DUE_INTEREST",
        "DUE_FEE",
        "DUE_PENALTY",
        "IN_ADVANCE_PRINCIPAL",
        "IN_ADVANCE_INTEREST",
        "IN_ADVANCE_FEE",
        "IN_ADVANCE_PENALTY"
      ],
      "futureInstallmentAllocationRule": "NEXT_INSTALLMENT"
    }
  ],
  "isInterestRecalculationEnabled": true,
  "interestRecalculationCompoundingMethod": 0,
  "rescheduleStrategyMethod": 1,
  "recalculationRestFrequencyType": 1,
  "recalculationRestFrequencyInterval": 1,
  "accountingRule": 2,
  "locale": "en"
}
```

### Get Template with All Options

```
GET /fineract-provider/api/v1/loanproducts/template
```

Returns all available:
- Currency options
- Repayment frequency types
- Interest types
- Amortization types
- Transaction processing strategies
- Payment allocation types
- Accounting rules
- Delinquency buckets

---

## Quick Reference: Configuration Knobs

| Category | Key Parameters |
|----------|----------------|
| **Amounts** | principal, minPrincipal, maxPrincipal |
| **Rates** | interestRatePerPeriod, interestType (FLAT/DECLINING) |
| **Terms** | numberOfRepayments, repaymentEvery, repaymentFrequencyType |
| **Amortization** | amortizationType (EQUAL_INSTALLMENTS/EQUAL_PRINCIPAL) |
| **Interest Calc** | interestCalculationPeriodType (DAILY/SAME_AS_REPAYMENT) |
| **Grace** | graceOnPrincipalPayment, graceOnInterestPayment |
| **Payment Order** | transactionProcessingStrategyCode, paymentAllocation |
| **Recalculation** | isInterestRecalculationEnabled, rescheduleStrategyMethod |
| **Schedule** | loanScheduleType (CUMULATIVE/PROGRESSIVE) |
| **Multi-Disburse** | multiDisburseLoan, maxTrancheCount |
| **Down Payment** | enableDownPayment, disbursedAmountPercentageForDownPayment |
| **Charges** | charges (array of charge IDs) |
| **Accounting** | accountingRule, account mappings |
| **Delinquency** | overdueDaysForNPA, delinquencyBucketId |
