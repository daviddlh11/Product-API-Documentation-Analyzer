# PetStore CRM integration: API analysis

Analyze · 2026-12-01 · Product manager · Swagger Petstore definition file (`petstore-v2.json`, Swagger/OpenAPI 2.0, `info.version` 1.0.7, no date in the file) · Outbound case hand-off: we send cases containing personal data, near real time (inferred)

**Inferred**

| Item | Inferred | Evidence |
|---|---|---|
| Direction | We send | Request: "start sending them cases". The spec has write operations (`POST /pet`, `POST /user`, `POST /store/order`). |
| Freshness | A few times a day or per case; "ASAP" is about the start date, not speed | Request wording. The API has no webhooks or "changed since" filters. Weak evidence. |
| Real or demo API | Probably a public demo, not PetStore CRM's real API | Title "Swagger Petstore", description "This is a sample server", host `petstore.swagger.io`, test key `special-key` in the description. |
| Volume | Up to 10,000 cases a month, about 330 a day | "about 10,000 potential cases a month" |
| Goal | Q1 revenue: 5% of €300 = €15 per case that brings a new customer | Request and your numbers. Reading "revenue share" as our share of the case value is inferred. |
| What a case is | One pet plus its owner, handed to the CRM | Not stated. No "case" object exists in the spec. |

## 1. Decision summary

**What we're building:** an automatic hand-off of pet insurance cases from our systems to PetStore CRM. Today the documentation we have can't support it: it describes a demo pet shop, not a case API.

**Readiness**

| Area | State | Why |
|---|---|---|
| Business case | Blocked | B3; conversion and new-customer share are Target to agree |
| Authentication and access | Blocked | B2 (no real test environment), D1 |
| Capabilities | Blocked | B1 |
| Data | Needs answers | D3, Appendix A |
| Errors | Needs answers | D4 |
| Limits and performance | Needs answers | D5 |
| Security and privacy | Blocked | B4, D6 |

**Blockers**

- **B1. No "case" in the API.** The spec has only Pet, Category, Tag, Order, User, and ApiResponse (`definitions`). Nothing holds a case, a policy, a referral, or a vet clinic. We can't send what the goal needs without bending a pet shop model.
- **B2. This is probably not PetStore CRM's API.** Everything points to the public Swagger sample (see Inferred). Its only server is the public demo, so there is no partner test environment either. Building on it would be building on a stand-in.
- **B3. We can't measure the revenue.** No operation reports what happened to a case after we send it, whether it became a customer, or whether that customer is new. The 5% only applies to new customers, so without this we can't prove or invoice the value.
- **B4. Owner personal data written without authentication or privacy terms.** If the owner goes in as a User, `POST /user`, `PUT /user/{username}`, and `POST /store/order` have no `security` at all. The spec states no retention or privacy rule. We also need a legal basis to share owners' data with a partner.

**Decisions you own**

| # | Decision | Options | Owner | Needed before |
|---|---|---|---|---|
| C1 | First version scope | **Proposal:** once B1 and B2 are answered, send new cases one way, store the partner's id, and track outcomes through a monthly partner report. Rough size: medium (assumption, engineering to confirm). / Full two-way sync with status updates. | You, with engineering | Build starts |
| C2 | What a case contains | Pet only / pet plus owner contact / pet plus owner plus vet clinic | You, with legal and privacy | Partner data agreement |
| C3 | When we send | One call per case as it's created / batches a few times a day | You, with engineering | Design |
| C4 | How revenue is proven | Partner reports outcomes / we match against our own new policies / both | You, with finance and sales | Contract signature, ideally |

**Next 3 actions**

1. Ask sales to get PetStore CRM's real API definition file and test environment (B1, B2).
2. Agree with legal what owner data a case may carry and on what legal basis (B4, C2).
3. Agree with finance and sales how "new customer" and revenue will be counted and reported (B3, C4).

## 2. Why

**The case.** Revenue per month = cases sent × share that become customers × share of those that are new × €300 × 5%.

- Each qualifying case is worth €300 × 5% = **€15**.
- Ceiling: 10,000 × €15 = **€150,000 a month**, about €450,000 for Q1. This only holds if every potential case is sent, converts, and is a new customer.
- Share that become customers: **Target to agree**.
- Share that are new customers: **Target to agree**.

You gave one value per number, so there's no scenario table.

**Weakest assumption:** that "potential cases" turn into paid, new-customer cases at a rate anyone can measure. Nothing in this API can count them (B3).

**Success questions**

- What does success look like in 3 months, 6 months, and 1 year?
- How will we measure value when the API reports no outcomes?
- What's the minimum viable integration (C1)?

## 3. How it works

**Call chain (assumed: no case object exists, B1)**

| Call | We send | We get back | Feeds into |
|---|---|---|---|
| `POST /user` (assumed, owner) | username, names, email, phone | Nothing documented ("default: successful operation") | Owner reference, by username |
| `POST /pet` (assumed, insured pet) | name, photoUrls (required), category, tags, status | Nothing for success; only 405 documented | Case reference, but no id comes back (D2) |
| `GET /pet/{petId}` (optional check) | petId | Pet | Confirm the case was saved |

About 2 to 3 calls per case, so 660 to 1,000 calls a day at full volume.

**How the data is connected:** nothing links a Pet to its owner. Pet has no owner field, User has no pets, and Order links only `petId` (D3).

**Translation table (Medium, Low, or Blocked only)**

| Our concept | Their concept | Evidence | Confidence | Confirm with partner? |
|---|---|---|---|---|
| Case | None | `definitions` | Blocked | Yes (B1) |
| Insured pet | Pet | `definitions.Pet` | Low | Yes |
| Pet owner, customer | User | `definitions.User` | Low | Yes |
| Case outcome, new customer | None | No operation | Blocked | Yes (B3) |
| Vet clinic | None | No schema | Blocked | Yes |

**Sequence diagram:** the main flow as we'd have to build it on this spec.

```mermaid
sequenceDiagram
    actor AG as Our agent
    participant OS as Our system
    participant PS as PetStore API
    AG->>OS: Create pet insurance case
    OS->>PS: POST /user with owner data (assumed)
    PS-->>OS: No documented response body
    OS->>PS: POST /pet with pet data (assumed)
    alt Invalid input
        PS-->>OS: 405 Invalid input
        OS-->>AG: Case not sent, fix data
    else Success
        PS-->>OS: No documented response or id
        OS-->>AG: Case marked as sent (assumed)
    end
    Note over OS,PS: Blind spot. The API never reports if the case became a new customer
```

**Naming warnings:** in this API a Pet is stock for sale (`status`: available, pending, sold), an Order is a purchase of that pet, and a User is a shop account. For us the pet is the insured risk and the owner is the customer. Mapping our cases onto "orders" or "sold" pets would mislead anyone reading the data later.

## 4. Design impacts

- **D1. Authentication doesn't fit a server-to-server flow.** Pet writes use OAuth2 implicit flow (`securityDefinitions.petstore_auth`), which is meant for a person in a browser. Reads use an API key in a header. Ask what the real API uses for system-to-system calls, and whether an IP allowlist applies.
- **D2. Create calls don't confirm success.** `POST /pet` documents only 405; `POST /user` only "default". No new id comes back, so we can't store a reference or detect duplicates. `Pet.id` is optional, so resending could create a second case.
- **D3. Owner and pet aren't linked** (section 3). We would need our own matching, which is fragile.
- **D4. Only some error codes.** No 401, 403, 429, or 5xx anywhere (`responses`).
- **D5. No rate limits.** Only `GET /user/login` returns an `X-Rate-Limit` header; nothing applies to writes. At up to 1,000 calls a day we need the partner's limits.
- **D6. Security weak spots.** `schemes` allows `http`. `GET /user/login` sends the password in the URL query. `User` returns `password` in `GET /user/{username}`. If owners become Users, their data is exposed this way.
- **D7. No versioning policy.** `findByTags` is marked deprecated with no date or replacement.

## 5. Product impact

- **New step:** before sending, the agent or customer confirms that owner data may be shared with the partner (C2, B4).
- **Case screen states:** not sent, sending, sent, failed (fix data), and outcome unknown. "Outcome unknown" stays forever unless C4 gives us a source.
- **Legal display:** a privacy notice naming PetStore CRM as a recipient, if owner data is sent (legal to confirm).
- **Where users leave us:** once the case is with the partner, we lose sight of it (B3).

## 6. When things go wrong

| Call | Code | What it means | Customer sees | Proposed behaviour | Who decides |
|---|---|---|---|---|---|
| `POST /pet` | 405 | Invalid input | Nothing; the agent sees "case not sent" | Show which data to fix, keep the case in our system, let the agent resend | You, with design |
| `PUT /pet` | 404 | Pet not found | Nothing | Treat as not sent and resend as new, after a duplicate check (D2) | You, with engineering |

Technical errors: the 400 "invalid ID" codes on reads and updates are owned by engineering.

**Undocumented cases:** success responses on creates, authentication failures, server errors, timeouts, duplicates, rate limits, and owner records that don't exist. Each goes to the partner (Appendix C).

Share this with the people who'll build and test it, such as design, engineering, and QA. They will help you complete it.

## 7. Questions for the partner

Don't paste keys, passwords, customer data, or confidential partner documents into AI tools unless your organization has approved them.

**Technical**

1. Can you send PetStore CRM's real API definition file, with version and date? (B1, B2)
2. Which operation receives a case, and what does it return on success? (B1, D2)
3. Is there a test environment, and how do systems authenticate? (B2, D1)
4. What rate limits apply to writes? (D5)
5. Which error codes can each write return, including 401, 429, and 5xx? (D4)

**Legal**

6. What owner data do you need per case, and how long do you keep it? (B4)
7. Is there a data processing agreement for this exchange? (B4)

**Business**

8. How will you report each case's outcome and whether it's a new customer? (B3)
9. How is the 5% revenue share calculated and invoiced? (B3, C4)

## 8. Rollout and metrics

- **Approach:** pilot launch, because owner data and revenue are involved: a few vet clinics or one region first, then progressive 25%, 50%, 100% (example thresholds to agree).
- **Rollback triggers (examples to agree):** send failures above an agreed rate, any case sent twice, any owner data sent without consent.
- **Tell before launch:** support, sales, the partner, and legal.
- **Track from day one:** cases created, cases sent, partner id received, send failures by code, consent captured.
- **The API can't report:** conversions, new versus existing customer, revenue. The partner or our policy system must report these (C4).
- **Alerts:** failure rate spike, zero cases sent in an agreed period, repeated authentication failures.
- **Targets:** ceiling €150,000 a month; real targets are Target to agree (section 2).

## Appendix A. Full data mapping

| Direction | Field | Documented as required? | Can be empty? | Do we have it, or what do we do with it? | Validation |
|---|---|---|---|---|---|
| We send | Pet.name | Yes | No | Ask | string |
| We send | Pet.photoUrls | Yes | Not stated (array) | Ask; we may have no photos, so an empty list may be needed | array of strings |
| We send | Pet.category (id, name) | No | Yes | Ask (species?) | object |
| We send | Pet.tags | No | Yes | Ask (breed, age?) | array of Tag |
| We send | Pet.status | No | Yes | Ask; "available, pending, sold" doesn't fit insurance | enum |
| We send | Pet.id | No | Yes | Ask; set our own id to reduce duplicates (D2) | int64 |
| We send | User.username | No | Yes | Ask; needed as the only key for `/user/{username}` | string |
| We send | User.firstName, lastName | No | Yes | Ask; the goal needs them | string |
| We send | User.email, phone | No | Yes | Ask; the goal likely needs them | string, no format stated |
| We send | User.password | No | Yes | Don't send; owners don't need a shop account | string |
| We send | Case id | Not in schema | n/a | Ask | n/a |
| We send | Vet clinic | Not in schema | n/a | Ask | n/a |
| We send | Owner consent to share | Not in schema | n/a | Ask | n/a |
| We receive | New id on create | Not in schema | n/a | Show "sent, no reference" until D2 is answered | n/a |
| We receive | Case outcome, new customer flag | Not in schema | n/a | Show "outcome unknown" | n/a |

## Appendix B. Documentation hygiene

- `info.description` says "sample server" and gives the test key `special-key`; `GET /user/{username}` says "Use user1 for testing".
- `GET /store/order/{orderId}`: parameter described as "ID of pet that needs to be fetched", and "will generated exceptions".
- `PUT /pet` body described as "needs to be added to the store".
- `createWithList` and `createWithArray` share the same summary.
- `termsOfService` uses `http`.

One partner request covers these: send the real, current machine-readable file.

## Appendix C. Remaining partner questions

10. Do you offer webhooks or a "changed since" filter for case status? (B3)
11. Is there a duplicate check or idempotency key on create? (D2)
12. What is your versioning and deprecation policy? (D7)
13. Do you require https only? (D6)
14. Is there an IP allowlist? (D1)
15. Can you share a Postman collection of example calls? (B2)

## Appendix D. Test calls

The documented server is the public demo, so it counts as a sandbox: use made-up data only. These tests teach you the shape of the demo, not the real partner API (B2).

| Test | What to check |
|---|---|
| `POST /pet` with a made-up pet, then `GET /pet/{petId}` | Does the create return anything, and is the pet really saved? |
| `GET /pet/999999999` | What a missing record returns (404 documented) |
| `POST /pet` without `name` | Is the required field enforced (405 documented)? |
| `POST /user` with a made-up user, then `GET /user/{username}` | Does the response include `password`? (D6) |
| `GET /pet/findByStatus?status=available` | How big the list is and how long it takes |

## To confirm

1. What exactly is a "case" for us: a quote request, a sold policy, a claim, or a referral to a vet? (B1, C2)
2. Is the 5% our share of the €300 case value, and who pays whom?
3. Who else is involved on your side: engineering lead, legal, finance, the sales owner of the deal?
4. What exists today: do cases reach these vets another way, or through another provider? This decides whether the revenue is new or moved.
5. Which of our systems holds cases today, and does it hold owner consent?
6. What exactly are the Q1 revenue targets, and what was committed to the partner on dates?
7. Is the integration needed per case in real time, or are batches enough (C3)?
