# PetStore CRM integration: quick scan

29 December 2026 · Product manager · Swagger Petstore v2, OpenAPI (Swagger 2.0) file, version 1.0.9, no date given · Case creation as each case is opened, we send (inferred)

Before you share more: don't paste keys, customer data, or the signed deal unless your organization has approved this tool.

**1. Bottom line:** The file has the two calls you need, creating a pet and then an order, but it describes a public demo and has no place for the treatment, the owner, or the discount.

**2. Inferred**

- **Direction (Inferred):** we send. The request says "start sending them our pet treatment cases".
- **Real or demo (Inferred):** demo. Title "Swagger Petstore", description "sample server", host `petstore.swagger.io`.
- **Goal (Inferred):** Q1 savings from a 5% discount on €300, or €15 per case.

**Case:** monthly savings = cases really sent (**Target to agree**) × €15. The ceiling is 10,000 × €15 = €150,000 a month, which is a lot of cases for a product that's only launching.

**3. Main flow**

A case is an order, as PetStore's technical team told you, and each order must reference a pet.

```mermaid
sequenceDiagram
    actor CA as Claims agent
    participant ES as ExampleShield Backoffice
    participant PS as PetStore API
    CA->>ES: Fill in the case form and submit
    ES->>PS: POST /pet with name and photoUrls
    alt Pet created
        PS-->>ES: Pet ID (assumed, not documented)
        ES->>PS: POST /store/order with petId
        PS-->>ES: 200 with the order
        ES-->>CA: Show that the case was created
    else Invalid input
        PS-->>ES: 405 Invalid input
        ES-->>CA: Case not sent, check the pet details
    end
    Note over ES,PS: Blind spot. The API never reports the cost or the discount
```

**4. Blockers**

- **B1. Demo, not PetStore CRM's real API:** see Inferred. We can't test against the real partner.
- **B2. No authentication to create an order:** `POST /store/order` has no `security` entry.
- **B3. Savings can't be checked:** no schema has a treatment cost or a discount.
- **B4. Case details have nowhere to go:** `definitions.Order` has no treatment, owner, or clinic.
- **B5. No privacy terms:** nothing says how owner data would be used or kept.

**5. Top 3 design impacts**

- **D1. The pet ID isn't documented:** `POST /pet` lists only `405`, but the order needs that ID.
- **D2. No order field is required:** `definitions.Order` has no `required` list, so our form must check `petId`.
- **D3. Status is hard to follow:** `GET /store/order/{orderId}` accepts only ids from 1 to 10.

**6. Top 5 questions for the partner**

1. Can you send the real definition file and a test environment? (B1)
2. How do our servers authenticate, including to create orders? (B2)
3. How will you report the treatment cost and the 5% discount? (B3)
4. Where do we send the treatment, the owner, and the clinic, and under which privacy terms? (B4, B5)
5. What does creating a pet return? (D1)

Analyze mode gives the full picture: data mapping, error table, test calls, and rollout.

**To confirm:**

- How many cases can you realistically send each month?
- Do claims agents open every case, or can customers do it too?
- Is the 5% discount in the signed contract, for every treatment?
