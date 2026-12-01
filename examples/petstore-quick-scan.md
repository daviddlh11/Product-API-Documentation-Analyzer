# PetStore CRM integration: quick scan

1 December 2026 · Product manager · Swagger Petstore, OpenAPI (Swagger 2.0) file, version 1.0.7, no date given · Real-time case hand-off, we send (inferred)

Before you share more: don't paste keys, customer data, or the signed deal unless your organization has approved this tool.

**1. Bottom line:** This file describes a public demo pet shop, not a CRM, and nothing in it can receive a case or report the revenue the goal depends on.

**2. Inferred**

- **Direction (Inferred):** we send. The request says "start sending them cases".
- **Real or demo (Inferred):** demo. Title "Swagger Petstore", description "sample server", host `petstore.swagger.io`, shared test key `special-key`.
- **Goal (Inferred):** Q1 revenue from a 5% share of €300 per case, new customers only.

**Case:** monthly revenue = 10,000 potential cases × conversion rate (**Target to agree**) × share that are new customers (**Target to agree**) × €300 × 5%. The €150,000 ceiling assumes every potential case converts.

**3. Main flow**

The closest documented call is creating a pet; mapping a case to a pet is an assumption.

```mermaid
sequenceDiagram
    actor U as Our team
    participant INS as Our system
    participant PS as PetStore API
    U->>INS: Creates a pet insurance case (assumed)
    INS->>PS: Get OAuth2 token, implicit flow
    PS-->>INS: Access token
    INS->>PS: POST /pet with name and photoUrls (assumed mapping)
    alt Accepted
        PS-->>INS: Success, response not documented
        INS-->>U: Case sent, no partner reference
    else 405 Invalid input
        PS-->>INS: 405 Invalid input
        INS-->>U: Case not sent, check details (assumed)
    end
    Note over U,PS: Blind spot. The API never reports whether the case became a new customer or its value
```

**4. Blockers**

- **B1. Demo, not PetStore CRM:** evidence in Inferred above (`info`, `host`). We can't build or test against the real partner.
- **B2. No case concept:** the API covers `Pet`, `Order`, and `User` only. `Pet` has no owner, clinic, case type, or value (`definitions.Pet`).
- **B3. Revenue can't be measured:** no operation returns contracts, new-customer status, or case value, so the 5% share can't be checked.

**5. Top 3 design impacts**

- **D1. No success or id on create:** `POST /pet` documents only `405` (`paths./pet.post.responses`), and no server errors.
- **D2. No rate limits for about 10,000 cases a month:** only an `X-Rate-Limit` header on `GET /user/login`.
- **D3. Authentication fit:** `petstore_auth` uses the OAuth2 implicit flow, built for browsers, not server-to-server sending. `schemes` also allows `http`.

**6. Top 5 questions for the partner**

1. Can you send the real PetStore CRM definition file, with version, date, and a sandbox? (B1)
2. Which object represents a case, and which fields does it require? (B2)
3. How will you report which cases became new customers, and their value? (B3)
4. What does a successful create return, including the case id, and which error codes exist? (D1)
5. What rate limits apply, and which OAuth2 flow supports server-to-server calls? (D2, D3)

Analyze mode gives the full picture: data mapping, error table, test calls, and rollout.

**To confirm:**

- What is a "case" for you: a lead, a quote, or a claim? (B2)
- What do you send today, if anything, and how?
- Does a case contain owner personal data, and has legal approved sharing it?
- What conversion rate should the case use?
