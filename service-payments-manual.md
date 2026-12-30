# Manual service payments

**Read when:** showing payment or bank details for services. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Manual V1 payment
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 548–606</sub>

### 7. Service Payment Architecture — Manual V1

#### 7.1 No platform payment gateway for services initially

Unlike accommodation rental payments, service transactions will initially happen manually between the customer and the service provider.

The platform will facilitate discovery and booking but will not collect or hold service-payment funds.

This is an intentional V1 scope decision.

#### 7.2 Provider payment details

Service providers may add:

- Bank name.
- Account name.
- Account number.
- Optional payment instructions.

The account details should be stored privately.

They should not appear publicly on the provider's profile.

#### 7.3 Payment information flow

**Suggested process:**

1. Student selects a provider.
2. Student submits a service request.
3. Provider accepts the request.
4. The parties agree on the service price.
5. The provider's payment instructions become accessible to the requester.
6. The customer pays the provider directly.
7. The provider and customer handle payment confirmation.
8. The service is completed.
9. The booking can be marked completed.

The platform should clearly state:

> Payments for services are made directly to the service provider. Nexaverse does not collect or hold these service payments in V1.

The platform should not automatically mark a service as paid merely because the customer clicks a confirmation button.

Allow parties to report payment or completion disputes.

#### 7.4 Payment safety

- Show payment details only to authorised parties associated with an accepted booking.
- Do not expose bank account numbers in public search results.
- Require providers to confirm their payment information.
- Warn users to confirm payment details directly with the provider.
- Record changes to bank details.
- Provide a report button for suspected fraud.
- Do not claim that manual transfers have been verified by the platform.

The platform's responsibility in V1 is to facilitate a trustworthy discovery and booking process, not to guarantee off-platform financial transactions.

---
