# PetStore CRM integration: API analysis

Analyze · 2026-12-29 · Product manager · Swagger Petstore v2 definition file (`https://petstore.swagger.io/v2/swagger.json`, Swagger/OpenAPI 2.0, `info.version` 1.0.9, no date in the file) · Outbound case creation: we send each case as it's opened, near real time (inferred)

**Inferred**

| Item | Inferred | Evidence |
|---|---|---|
| Direction | We send | Request: "start sending them our pet treatment cases". The goal needs `POST /pet` and `POST /store/order`. |
| Freshness | Near real time, one case at a time | A pet is waiting for treatment. "ASAP" is about the start date, so this is weak evidence. |
| Real or demo API | Probably a public demo, not PetStore CRM's real API | Title "Swagger Petstore", description "sample server", host `petstore.swagger.io`, test key `special-key`. |
| Volume | Up to 10,000 cases a month, about 330 a day | "about 10,000 potential cases a month" |
| Goal | Q1 savings: 5% of €300 = €15 per case | Request and your numbers |

## 1. Decision summary

**What we're building:** when a customer's pet needs treatment, ExampleShield creates the pet and then an order in PetStore CRM, so a vet can treat it at a 5% discount.

**Readiness**

| Area | State | Why |
|---|---|---|
| Business case | Blocked | B3, savings can't be checked |
| Authentication and access | Blocked | B1, B2 |
| Capabilities | Needs answers | Cases can be created as orders. D1, D6 |
| Data | Blocked | B4 |
| Errors | Needs answers | D4 |
| Limits and performance | Needs answers | D5 |
| Security and privacy | Blocked | B2, B5 |

**Blockers**

- **B1. This is probably not PetStore CRM's real API.** Everything points to the public Swagger sample (see Inferred). Its only server is the public demo, so there's no partner test environment either.
- **B2. Orders can be created without authentication.** `POST /store/order` has no `security` entry, while `POST /pet` does. If the real API works the same way, anyone could create a case in our name.
- **B3. We can't check the savings.** No schema has a field for the treatment cost or the discount (`definitions.Order`, `definitions.Pet`). Without them, nobody can confirm that vets applied the 5%.
- **B4. The case details have nowhere to go.** An order holds only `id`, `petId`, `quantity`, `shipDate`, `status` and `complete`. There's no field for the treatment needed, the owner or the clinic, so a vet would receive a pet's name and little else.
- **B5. No privacy terms.** A vet will need to contact the owner, but the documentation has no retention or privacy rule. We need a legal basis before sharing owner data.

**Decisions you own**

| # | Decision | Options | Owner | Needed before |
|---|---|---|---|---|
| C1 | First version scope | **Proposal:** send new cases one way, save PetStore's ids, and check savings from the vets' invoices. Rough size: medium (assumption, engineering to confirm). / Add case status updates. | You, with engineering | Build starts |
| C2 | What a case contains | Pet and treatment / plus owner contact / plus chosen clinic | You, with legal and claims | Partner data agreement |
| C3 | How savings are proven | PetStore reports cost and discount / we read them from invoices / both | You, with finance | Launch |
| C4 | If the pet is created but the order fails | Retry the order with the same pet / hold the case for the claims agent | You, with engineering and claims | Design |

**Next 3 actions**

1. Ask PetStore CRM for its real definition file and a test environment (B1).
2. Agree with legal and claims what a case may contain (B5, C2).
3. Ask claims how many cases we can realistically send each month (section 2).

## 2. Why

**The case.** ExampleShield wants to send cases to PetStore CRM because vets who use it charge less per case. The value is cost savings, not revenue.

- Saving per case: €300 × 5% = **€15**.
- Ceiling: 10,000 × €15 = **€150,000 a month**, €450,000 a quarter, or €1.8M a year.
- Formula: monthly savings = cases really sent × €15.
- Cases really sent each month: **Target to agree**.

You gave one value per number, so there's no scenario table.

**Weakest assumption:** the 10,000 cases a month. The product is only launching, and a new product may take time to reach that volume. Some customers will also prefer their own vet.

**Success questions**

- What does success look like in 3 months, 6 months, and 1 year?
- How will we measure savings if the API doesn't report cost (C3)?
- What's the minimum viable integration (C1)?

## 3. How it works

**Call chain**

| Call | We send | We get back | Feeds into |
|---|---|---|---|
| `POST /pet` | `name` and `photoUrls` (required) | Success not documented (D1) | `petId` for the order |
| `POST /store/order` | `petId`, `quantity` 1, `status` placed | 200 with the order | Order id, saved on our case |
| `GET /store/order/{orderId}` (later version) | Order id | 200 with the order | Case status for the claims agent (D6) |

Two calls per case means about 660 calls a day at full volume.

**Capability map**

| Resource | Create | Read | Update | Delete | Needed? |
|---|---|---|---|---|---|
| Pet | Yes | Yes | Yes | Yes | Create |
| Order | Yes | Yes, limited (D6) | Not documented | Yes | Create, then read later |
| User | Yes | Yes | Yes | Yes | No, unless PetStore says owners go here |

**How the data is connected:** an order points to a pet through `petId`, which is why the pet comes first. Nothing links a pet or an order to its owner.

**Translation table (Medium, Low, or Blocked only)**

| Our concept | Their concept | Evidence | Confidence | Confirm with partner? |
|---|---|---|---|---|
| Case | Order | PetStore's technical team, reported by you. The file calls it an order "for purchasing the pet". | Medium | Yes, in writing |
| Case status | Order `status` | `placed`, `approved`, `delivered` | Low | Yes |
| Treatment needed | None | `definitions` | Blocked | Yes (B4) |
| Pet owner | User? | No link to pets or orders | Blocked | Yes (B4) |
| Treatment cost and discount | None | `definitions` | Blocked | Yes (B3) |

**Sequence diagram:** the main flow, from the claims agent to the created case.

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
        alt Order created
            PS-->>ES: 200 with the order
            ES-->>CA: Show that the case was created
        else Invalid order
            PS-->>ES: 400 Invalid Order
            ES-->>CA: Case not sent, what to do next
        end
    else Invalid input
        PS-->>ES: 405 Invalid input
        ES-->>CA: Case not sent, check the pet details
    end
    Note over ES,PS: Blind spot. The API never reports the cost or the discount
```

**Naming warnings**

- For PetStore, a **pet** is stock for sale (`status`: available, pending, sold). For us, the pet is the patient, so don't show that status to anyone.
- An order's `shipDate` and `quantity` come from selling pets. Agree what to send: `quantity` could always be 1, and `shipDate` left empty.

## 4. Design impacts

- **D1. Creating a pet doesn't document success.** `POST /pet` lists only 405, so the pet ID that the next call needs isn't described. Test it, and ask PetStore.
- **D2. No order field is required.** `definitions.Order` has no `required` list, so an order without a pet might be accepted. Our own form must check `petId` before sending.
- **D3. Authentication for pets doesn't fit two systems talking.** `petstore_auth` uses the OAuth2 implicit flow, which is meant for a person in a browser. Ask which method servers should use.
- **D4. Only some errors are documented.** The calls we use list no 401, 403, 429, or 5xx codes. We can't tell a problem with our data from a problem on PetStore's side.
- **D5. No rate limits for our calls.** Only `GET /user/login` mentions one, in an `X-Rate-Limit` header. Share the volume in section 3 and ask for the limit.
- **D6. Case status is hard to follow.** `GET /store/order/{orderId}` accepts only ids from 1 to 10, and there are no notifications. The first version shouldn't promise status updates.
- **D7. A case can be half created or duplicated.** The two calls are separate, and no duplicate check is documented. Save the pet ID as soon as we have it, so a retry doesn't create a second pet (C4).

## 5. Product impact

- **Case form:** needs the pet's name and photos, because both fields are required. Ask whether an empty photo list is accepted.
- **Case states for the claims agent:** sending, sent, not sent (fix the details), and on hold (our team is checking).
- **No status after "sent":** the agent and the customer won't see what the vet does next (D6).
- **Consent:** the customer must know that their data goes to a vet (B5, legal to confirm).

## 6. When things go wrong

| Call | Code | What it means | Customer sees | Proposed behaviour | Who decides |
|---|---|---|---|---|---|
| `POST /pet` | 405 | Invalid input | Nothing. The agent sees "Case not sent" | Keep the case and show which details to check | You, with design |
| `POST /store/order` | 400 | Invalid Order | Nothing. The agent sees "Case on hold" | Keep the pet ID, alert the team, and follow C4 | You, with engineering |

Technical errors: 400 and 404 when reading an order are owned by engineering, and only matter once we read status.

**Undocumented cases:** no answer from PetStore, authentication failures, server errors, duplicates, rate limits, and an order whose pet doesn't exist. A simple first rule for all of them: save the case, alert the team, and fix it by hand.

Share this with the people who'll build and test it, such as design, engineering, and QA. They will help you complete it.

## 7. Questions for the partner

Don't paste keys, passwords, customer data, or confidential partner documents into AI tools unless your organization has approved them.

**Technical**

1. Can you send PetStore CRM's real definition file, with its version and a test environment? (B1)
2. How should our servers authenticate, including to create orders? (B2, D3)
3. What does creating a pet return, and is an empty photo list accepted? (D1)
4. Where do we send the treatment, the owner and the clinic? (B4)
5. Is `petId` always required, and what happens if the pet doesn't exist? (D2)
6. Which other errors can we get, and what are the rate limits? (D4, D5)
7. What happens if we send the same case twice? (D7)

**Legal**

8. What owner data do you need, how long do you keep it, and is there a data processing agreement? (B5)

**Business**

9. How will you report the treatment cost and the 5% discount? (B3)
10. What does each order status mean for a vet, and can you notify us when it changes? (D6)

## 8. Rollout and metrics

- **Approach:** pilot launch, because real pets and owner data are involved. Start with a few clinics, then 25%, 50%, 100% (example steps to agree).
- **Rollback triggers (examples to agree):** too many cases not sent, any case sent twice, any owner data sent without consent.
- **Tell before launch:** claims agents, support, legal, PetStore, and the pilot clinics.
- **Track from day one:** cases opened, cases sent, pet and order ids, errors by code, and the cost and discount on each invoice.
- **The API can't report:** treatment cost, discount, or outcome (C3).
- **Alerts:** a rise in cases not sent, no cases sent for an agreed time, and repeated authentication failures.
- **Targets:** the ceiling is in section 2. The real target is still to agree.

## Appendix A. Full data mapping

| Direction | Field | Documented as required? | Can be empty? | Do we have it, or what do we do with it? | Validation |
|---|---|---|---|---|---|
| We send | Pet `name` | Yes | Not stated | Ask | string |
| We send | Pet `photoUrls` | Yes | Not stated | Ask. We may have no photos (D1) | array of strings |
| We send | Pet `category` | No | Not stated | Ask. It could hold the species | object |
| We send | Pet `tags` | No | Not stated | Ask. They could hold breed or age | array of Tag |
| We send | Pet `status` | No | Not stated | Leave out, it describes a sale | available, pending, sold |
| We send | Order `petId` | No, but the goal needs it | Not stated | From the pet we create (D1) | int64 |
| We send | Order `quantity` | No | Not stated | Always 1, to agree | int32 |
| We send | Order `shipDate` | No | Not stated | Leave out until its meaning is agreed | date-time |
| We send | Order `status` | No | Not stated | placed, to agree | placed, approved, delivered |
| We send | Order `complete` | No | Not stated | false or left out, to agree | boolean |
| We send | Treatment needed | Not in schema | n/a | Ask | n/a |
| We send | Owner name and contact | Not in schema for pets or orders | n/a | Ask | n/a |
| We send | Clinic | Not in schema | n/a | Ask | n/a |
| We send | Owner consent | Not in schema | n/a | Ask | n/a |
| We receive | Pet `id` | Response not documented | n/a | Save it on the case. If missing, hold the case | int64 |
| We receive | Order `id` | Not stated | Not stated | Save it on the case. If missing, alert the team | int64 |
| We receive | Order `status` | Not stated | Not stated | Not shown in the first version (D6) | placed, approved, delivered |
| We receive | Treatment cost and discount | Not in schema | n/a | Take them from the invoice until C3 is decided | n/a |

## Appendix B. Documentation hygiene

- `GET /store/order/{orderId}` says other values "will generated exceptions".
- `termsOfService` uses `http`, and `schemes` allows `http` as well as `https`.
- The description of an order talks about purchasing a pet, which doesn't match how PetStore's team uses it.

One partner request covers these: send the real, current definition file.

## Appendix C. Remaining partner questions

11. Do you accept only `https`?
12. Is there an IP allowlist?
13. What is your versioning and deprecation policy?
14. Which time zone does `shipDate` use, and may we leave it out?
15. Can you share a collection of example calls, such as a Postman collection? (B1)

## Appendix D. Test calls

The documented server is a public demo, so it counts as a sandbox. Use made-up data only. These tests show how the demo behaves, not the real partner API (B1).

| Test | What to check |
|---|---|
| `POST /pet` with a made-up pet and an empty photo list | Does it work, and does it return an ID? (D1) |
| `GET /pet/{petId}` with that ID | Was the pet really saved? |
| `POST /store/order` with that `petId` | Does it return the order with its own ID? |
| `POST /store/order` without a `petId` | Is an order without a pet accepted? (D2) |
| The same order sent twice | Does it create a duplicate? (D7) |
| `GET /store/order/{orderId}` with an ID above 10 | Does the documented limit really apply? (D6) |

## To confirm

1. Do claims agents open every case, or can customers do it too?
2. Which of our systems holds cases today, and what do we know about each pet?
3. How do customers find a vet today, and do some already go to vets who use PetStore?
4. Is the 5% discount in the signed contract, and does it apply to every treatment?
5. What exactly is the Q1 savings target, and what dates were promised?
6. Who else is involved: engineering lead, legal, finance, and the head of claims?
