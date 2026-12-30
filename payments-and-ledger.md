# Rent payments, ledger, settlement

**Read when:** building anything that touches money (read all of it). Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Mandatory payment controls
<sub>Source: ENGINEERING_SECURITY_AND_INTEGRITY_SPECIFICATION.md, lines 140–306</sub>

### 3. Payment Security and Financial Integrity

**CRITICAL: Financial operations must be designed independently of ordinary application CRUD operations.**

A payment record is not proof that money was received.

The platform must distinguish between:

- Payment initiated.
- Payment pending.
- Payment successful.
- Payment failed.
- Payment reversed.
- Refund pending.
- Refund completed.
- Settlement pending.
- Settlement completed.

#### 3.1 Payment Provider Integration

Use an established payment service provider with appropriate Nigerian regulatory authorisation and supported settlement arrangements.

The platform must not directly store:

- Card numbers.
- Card CVV values.
- Raw banking credentials.
- Payment gateway secret keys in frontend code.

Use hosted checkout or provider-approved payment interfaces.

All payment credentials and API secrets must remain on the server side.

#### 3.2 Never Trust Frontend Payment Confirmation

The frontend must never be allowed to declare a transaction successful.

The trusted backend must verify the payment through the payment provider's server-side verification mechanism.

Payment verification should include:

- Transaction reference.
- Amount.
- Currency.
- Payment status.
- Merchant account or receiving account.
- Expected transaction details.
- Booking or payment purpose.

A student must not be able to manipulate a request and pay ₦10,000 while the system records ₦100,000.

#### 3.3 Webhook Security

Payment webhooks are a major attack surface.

Mandatory controls:

- Verify provider webhook signatures.
- Use the provider's documented signature-validation process.
- Reject invalid signatures.
- Validate the event structure.
- Check event and transaction references.
- Prevent duplicate event processing.
- Store received events for audit.
- Process events idempotently.
- Never rely on webhook arrival order.
- Reconcile important transactions directly with the provider.

A webhook must not be accepted merely because it contains a successful payment status.

#### 3.4 Idempotency

Repeated payment requests or webhook deliveries must not produce duplicate financial effects.

For every payment operation, maintain a unique transaction reference and idempotency mechanism.

If a provider sends the same successful event five times, the platform must still record only one successful financial transaction and one corresponding occupancy activation.

#### 3.5 Financial Ledger

Implement an append-only financial ledger.

Every financial movement should have:

- Unique ledger entry ID.
- Transaction reference.
- Associated user or business entity.
- Debit or credit classification.
- Amount.
- Currency.
- Timestamp.
- Financial event type.
- Related booking or transaction.
- Reversal reference where applicable.

Never edit a completed ledger entry to correct a mistake.

Create a reversal or adjustment entry with an audit trail.

The ledger should support reconciliation between:

- Student payments.
- Payment provider records.
- Landlord settlement obligations.
- Agent commission obligations.
- Platform revenue.
- Refunds and reversals.

Financial totals should be derived from ledger entries rather than independently editable balance fields.

#### 3.6 Commission Integrity

Commission must be calculated using a server-side, versioned commission policy.

Record:

- Applicable commission policy.
- Commission rate.
- Calculation basis.
- Commission amount.
- Eligible agent.
- Associated rental transaction.
- Commission status.

A later commission policy change must not retroactively alter an already completed transaction.

Commission must not be awarded merely because an agent created a property listing.

#### 3.7 Settlement and Refunds

Do not assume that a successful payment means the landlord has received the money.

Track collection and settlement as separate financial events.

Implement:

- Settlement status.
- Settlement reference.
- Refund eligibility.
- Refund approval.
- Refund transaction.
- Partial refund handling where supported.
- Failed settlement handling.
- Reconciliation reports.

Use an appropriate payment-provider settlement model. Do not create an informal customer-money holding wallet without validating the applicable financial and regulatory requirements.

#### 3.8 Rent Renewal Protection

A renewal must reference an existing active or eligible tenancy.

The system must:

- Identify the current occupancy.
- Retrieve the agreed renewal terms.
- Record the applicable rental price.
- Generate a renewal payment request.
- Verify payment.
- Extend the tenancy period only after the required conditions are satisfied.
- Preserve previous tenancy periods.

A failed or pending payment must not extend a tenancy.

A landlord must not be able to silently change an existing rental agreement through a new property price update.

---

---

## Module 05
<sub>Source: V1_FOUNDATION.md, lines 197–214</sub>

#### Module 05: Rental Payments and Financial Management

Handles rental payments and financial records.

Features:
- Rent payment.
- Tenancy renewal payments.
- Payment confirmation.
- Digital receipts.
- Transaction history.
- Commission calculation.
- Landlord settlement records.
- Refund processing.
- Failed transaction management.
- Financial reconciliation.

The financial system must maintain a complete and independently auditable record of every monetary movement.

---

## Financial design and attack scenarios
<sub>Source: rough.md, lines 86–162</sub>

4. Financial Architecture: Where the Biggest Risks Exist
I want to emphasise something: a payment gateway does not automatically make a financial system secure.

The gateway processes money. Your application determines who is entitled to that money, what the payment was for, whether the transaction should activate occupancy, and how commissions and settlements are calculated.

Those are separate responsibilities.
A. Separate payment collection from financial accounting
Suppose a student pays ₦150,000 for a room.

The system should not simply execute:

student.paid = true

Instead, it should record a financial event and derive the resulting obligations.

For example, using hypothetical amounts:
Illustrative rental transaction
₦150,000
Student's confirmed rental payment
Landlord settlement obligation

₦140,000

Agent commission

₦5,000

Platform revenue

₦5,000

Total allocated

₦150,000

Illustrative distribution only. Actual commission, gateway fees, deductions and settlement terms must be defined separately.

The system must know exactly where every naira is supposed to go.
B. Introduce a financial transaction state machine
Payment initiated

Pending verification

Provider confirms successful payment

Verified
Financial ledger updated

Landlord / agent / platform allocations recorded

Settlement tracked independently


An important exception: if payment succeeds but the room allocation cannot be activated because of a conflicting occupancy record, the system must preserve the successful payment and initiate an exception/refund workflow. It must never simply discard the financial event.
C. Critical financial attack scenarios
Attack or failure	Required defence
Student changes amount in browser	Backend calculates amount from approved terms
Fake successful payment screenshot	Verify directly with provider
Replayed payment webhook	Signature verification and idempotency
Duplicate payment callback	Unique event and transaction constraints
Payment for another student's booking	Bind transaction to booking and payer
Fake refund request	Authorised refund workflow
Agent changes commission	Server-side commission policy
Admin manipulates ledger	Append-only ledger and privileged audit
Settlement failure	Reconciliation and retry workflow
Payment succeeds but occupancy fails	Preserve payment and initiate exception handling
D. Do not trust a single payment confirmation channel
For every important payment, the platform should have:
1. A locally generated transaction reference.
2. A payment-provider reference.
3. A verified provider response.
4. A unique payment event record.
5. A corresponding ledger entry.
6. A reconciliation mechanism.
The platform must also detect cases where the provider has received money but the application's database did not successfully update.

That is a particularly important failure scenario.

---

## V1 financial model (incomplete)
<sub>Source: student-accommodation-platform-v1-architecture.md, lines 648–661</sub>

## Part F — Financial Architecture

### 13. Financial design principles

This is the highest-risk part of the project.

The platform must not become an informal bank, wallet operator or unregulated escrow service.

The proposed V1 financial model is:

- Landlords determine and approve rent.
- The platform calculates any disclosed, agreed pl

> ⚠️ **GAP:** the supplied source stops here. Do not invent the rest; see [OPEN-QUESTIONS](../07-open/OPEN-QUESTIONS.md).
