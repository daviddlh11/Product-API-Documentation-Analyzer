# Coach mode: example conversation (Swagger Petstore v2, fictional business)

Coach mode goes one step at a time: it asks first, waits for your answer, then fills the gaps. This is the full conversation, from intake (step 0) to teaching it back (step 10). The user is a product manager who gets some things wrong on purpose, so you can see how the coach corrects them.

## You

> My role: product manager. Documentation: the Swagger Petstore v2 definition file. The request: "Sales just signed a deal with PetStore CRM. We need to start sending them cases ASAP to hit our Q1 revenue targets." About us: an insurer launching pet insurance.

## Assistant

You didn't pick a mode, so I'll use **Coach**: one step at a time, I ask first, you answer, then I fill gaps and correct. If you'd rather have a full report, say **Analyze**; for a 10-minute look, say **Quick scan**.

One reminder before we start: don't paste API keys, passwords, customer data, or the confidential deal terms here unless your organization has approved this tool.

### Step 0. Intake

**Documentation used:** "Swagger Petstore", Swagger 2.0 definition file, API version 1.0.7. The file has no date.

**What I inferred** (all to confirm):

| Item | Inferred | Evidence |
|---|---|---|
| Direction | **We send.** | The request says "sending them cases". The file has create operations (`POST /pet`, `POST /store/order`, `POST /user`). Whether any of them fits a "case" is step 3. |
| Freshness | **Open.** "ASAP" reads as a launch deadline (Q1), not as how fast each case must arrive. | Request wording. We'll settle it in step 1. |
| Real or demo API | **Possibly a demo.** | `info.description` says "This is a sample server Petstore server". The host is `petstore.swagger.io`. The file offers a shared test key (`special-key`). The title is "Swagger Petstore", not "PetStore CRM". |
| Volume | **Not given.** | No numbers in the request. |
| Goal | **Revenue in Q1** from cases sent to PetStore CRM. | "to hit our Q1 revenue targets". How a case becomes revenue isn't stated. |

**Integration type (provisional):** case hand-off, we send to the partner. The demo signal matters most: if this file isn't PetStore CRM's real API, everything after step 0 is practice, not planning.

**To confirm:**

1. What is a "case" for you (a quote, a lead, a signed policy?), and how does it turn into revenue? Any numbers: cases per month, value per case, your share, which customers count.
2. What happens today: do cases reach PetStore CRM or vets some other way (email, another provider, nothing yet)? And which system on your side holds them?
3. Where did this file come from: did PetStore CRM send it as their API, or did someone find it?

**Your next action:** ask Sales for two things from the signed deal: the definition of a "case" and how you get paid for one. Answer 1 depends on it.

Start with question 1: what's a "case", and how does it make you money?

## You

> A case is a pet insurance policy a vet sells for us. PetStore CRM serves 35% of vets, about 10,000 potential cases a month, €300 average case value, our share is 5% per case, only new customers count. Today nothing exists, vets don't sell our insurance. Sales got the file by email from PetStore CRM. So that's 10,000 × €300 × 5% = €150k a month, easy.

## Assistant

Thanks, that closes most of step 0. Two updates to the inferred table:

| Item | Inferred | Evidence |
|---|---|---|
| Direction | **Unclear now.** If a vet sells your policy inside PetStore CRM, the sold policy has to reach you. That's them sending to you, not you sending to them. | Your answer, against Sales' "sending them cases". |
| Real or demo API | **Still possibly a demo**, even though PetStore CRM emailed it. | Same signals as before: "sample server", `petstore.swagger.io`, shared test key. We'll treat it as a finding in step 2. |

**Integration type (provisional):** policy sales through a partner's vet software, new channel (nothing exists today).

### Step 1. Why: checking your math

Your arithmetic is right: 10,000 × €300 × 5% = €150,000. That's €15 per policy. But it's the **ceiling**, not the forecast. It assumes three things:

1. **Every potential case becomes a sold policy.** 10,000 is the market PetStore CRM reaches, not the number of policies vets will sell. Nothing sells today, so you have no history to go on.
2. **Every buyer is a new customer.** Only new customers count, so anyone who already holds a policy with you earns nothing.
3. **€300 is earned once a month per case.** Is that a yearly premium, a monthly one, or a one-off? It changes the total.

The formula with what's missing:

**Monthly revenue = 10,000 × conversion rate (Target to agree) × share of new customers (Target to agree) × €300 × 5%**

To give you a sense of scale without guessing the rate: each 1% of the 10,000 that becomes a new-customer policy is €1,500 a month.

The weakest assumption, as a skeptical finance lead would put it: "Vets aren't selling insurance today. Why would a large share of them start in Q1?"

General knowledge, confirm with an expert: in many markets, someone who sells insurance must be registered or authorised as an intermediary. If vets need that, it affects how many can sell.

**To confirm:**

1. Who sends what? For example, do you send PetStore CRM your products and prices, and do they send you each sold policy? Or the other way round?
2. What share of the 10,000 do you expect to buy, and is €300 a yearly premium, a monthly one, or a one-off? If nobody has a number yet, who could give you one (Sales, the deal, finance)?
3. What does success look like at 3 months, 6 months, and 1 year, and how will you know a policy came through PetStore CRM?

The smallest first version is a separate decision. We'll get to it in step 3.

**Your next action:** take the formula above to whoever owns the Q1 target. Ask them which conversion rate the target assumes.

Start with question 1: who sends what?

## You

> Both ways, I think. The vet adds the pet in PetStore CRM, they send us the pet, we send back a price, and when the owner signs, they tell us. The vet needs the price while the owner is still in the room. €300 is the yearly premium. Sales assumes 2% of the 10,000 buy. Success: in 3 months, 50 vets selling. In 6 months, €150k a month. In 1 year, we're the default insurer in PetStore CRM. We'll measure policies sold.

## Assistant

Clear flow. Two updates to the inferred table:

| Item | Inferred | Evidence |
|---|---|---|
| Direction | **Both:** they send the pet and the signed policy, we send a price. | Your answer. Step 2 checks whether the API allows it. |
| Freshness | **Real time** for the price: the owner is in the room. | Your answer. |

**Integration type:** real-time, two-way policy sales through a partner's vet software.

### Step 1. Your case, corrected

Your 2% gives the first real number:

1. 10,000 potential cases × 2% = 200 policies a month
2. 200 × €300 × 5% = €3,000 a month, if every buyer is a new customer
3. Real figure = €3,000 × share of new customers (**Target to agree**)

What to fix:

- **Your 6-month target doesn't match your own rate.** €150k a month needs all 10,000 to buy. At 2% it's €3,000, fifty times less. One of the two numbers has to change. That's a call for whoever owns the Q1 target, not for me.
- **"Policies sold" can't measure this on its own.** Only policies that came through PetStore CRM, from new customers, count. Each policy needs a source and a new-customer check. Step 2 shows whether the API helps.
- **"Default insurer in 1 year" isn't measurable yet.** Turn it into a number you choose, such as active vets or a share of sales.
- **50 vets in 3 months** is measurable. Keep it.

The minimum viable integration comes in step 3, as a decision.

**To confirm:**

1. Is the 5% paid once per policy, or every year it renews? It changes the €3,000.
2. Who will reconcile the €150k target with the 2% rate?

**Your next action:** send the three-line math above to the owner of the Q1 target.

### Step 2. Read the documentation

Open the file yourself, in Swagger UI or by importing it into Postman. Then tell me:

1. How do we prove we're allowed to call this API?
2. Which operations would you use for "they send us the pet", "we send a price", and "they tell us it's signed"?
3. Which fields are required for those?

## You

> Auth is OAuth2, it says `petstore_auth`. For the pet I'd use `GET /pet/{petId}`. For the price I found nothing, maybe `PUT /pet` with the price in a tag? For the signed policy, `POST /store/order`. Required: `name` and `photoUrls` on the pet. Order has nothing required, which seems easy.

## Assistant

Good start. You found the right schemas and spotted that price is missing. What to correct:

- **Authentication is mixed, not just OAuth2.** `GET /pet/{petId}` uses an `api_key` header instead, and `POST /store/order`, the call you picked, has no security at all.
- **`GET /pet/{petId}` needs an id you don't have yet.** To find new pets you'd have to ask repeatedly with `GET /pet/findByStatus`.
- **A price in a tag is a workaround the partner never agreed to.** `Tag` is just `id` and `name`. Don't build on it.
- **"Nothing required" isn't easy, it's a gap.** The API won't tell you what it needs to accept an order.
- **You missed:** every call in this file is one *we* make to *them*. Nothing lets PetStore CRM call us.

### Call chain

| Call | We send | We get back | Feeds into |
|---|---|---|---|
| 1. `GET /pet/findByStatus`, repeated | `status` (available, pending, sold) | List of `Pet` | Finding new pets |
| 2. `GET /pet/{petId}` | `petId`, `api_key` header | One `Pet`: name, category, tags, status | Pricing, on our side |
| 3. Send the price | No operation exists | | B2 |
| 4. Learn the policy is signed | No operation exists. Closest is `GET /store/order/{orderId}`, an order for a pet | `Order` | B2 |

| Resource | Create | Read | Update | Delete | Needed? |
|---|---|---|---|---|---|
| Pet | `POST /pet` | `GET /pet/{petId}`, `findByStatus`, `findByTags` | `PUT /pet`, `POST /pet/{petId}` | `DELETE /pet/{petId}` | Read |
| Order | `POST /store/order` | `GET /store/order/{orderId}` | None | `DELETE /store/order/{orderId}` | Unclear (step 3) |
| User | `POST /user`, two bulk creates | `GET /user/{username}` | `PUT /user/{username}` | `DELETE /user/{username}` | Unclear (step 3) |

**How the data is connected:** an `Order` points to a pet through `petId`. Nothing links a `User` to a `Pet` or an `Order`, so the API can't say who owns a pet or who bought.

**Naming warning:** here a pet is stock for sale. `Pet.status` is available, pending, or sold, and an order is someone buying a pet. For you the pet is the insured animal. A "sold" pet isn't a sold policy.

### Findings

**Blockers**

- **B1. It looks like a public demo, not PetStore CRM's API.** `info.description` says "This is a sample server Petstore server", the host is `petstore.swagger.io`, a shared test key (`special-key`) is published, and the title is "Swagger Petstore". Nothing after this is final until PetStore CRM confirms its real API and environments.
- **B2. No quote, price, or policy anywhere.** No operation or field for them in any schema (`Pet`, `Order`, `User`, `Category`, `Tag`, `ApiResponse`). The goal needs a price sent and a signed policy reported, also to count revenue.
- **B3. A write call you picked has no authentication.** `POST /store/order` has no security entry. Neither do the `/user` calls.

**Design impacts**

- **D1. Authentication is mixed.** OAuth2 implicit flow (`petstore_auth`, scopes `read:pets` and `write:pets`) on most pet calls, an `api_key` header on `GET /pet/{petId}` and `GET /store/inventory`. General knowledge, confirm with engineering: the implicit flow is built for a person logging in through a browser, not for one system calling another. Flag this to your engineering lead.
- **D2. No way to be told about changes.** No webhooks, no "changed since" filter. You'd keep polling `findByStatus`, which has no paging, and orders can only be read one id at a time. That fights your real-time need.
- **D3. No owner on a pet or order** (see how the data is connected). You can't issue a policy without a policyholder.
- **D4. Errors are partly documented.** `POST /pet` lists only `405 Invalid input` and no success response, so we don't know if it returns the new id. No server errors anywhere.
- **D5. Security and privacy gaps.** `schemes` allows `http` as well as `https`. `GET /user/login` takes the password in the URL, "in clear text". `User` includes `password` and is returned by `GET /user/{username}`. No privacy or retention rule.
- **D6. No rate limits on the calls you'd use.** Only `GET /user/login` returns an `X-Rate-Limit` header.

**Documentation hygiene** (one partner request): copy-pasted descriptions, such as the `orderId` parameter described as "ID of pet", and a typo, "will generated exceptions".

**To confirm:**

1. Is this the only file PetStore CRM sent? Any PDF, contract annex, or test environment address with it?
2. Who leads engineering on your side, for D1 and B3?

**Your next action:** ask Sales to put B1 to PetStore CRM today. Everything else depends on it.

### Step 3. Connect the dots

1. Map your concepts to theirs: pet, owner, vet, price, signed policy. Which have no match?
2. Working backwards: what's the last call that proves you earned the money?
3. What's the smallest first version you'd ship?

## You

> Pet = `Pet`, owner = `User`, vet = maybe `Category`? Price has no match. Signed policy = `Order` with status "approved". The last call is `POST /store/order`. First version: the full flow for all PetStore CRM vets in Q1, price shown in the CRM, policy signed there, plus a monthly commission report.

## Assistant

Your mapping is a fair first try. Three corrections:

- **Owner = `User` has no link to anything** (D3). It's a guess, not a match.
- **`Category` is the pet's category,** not a clinic. There's no vet anywhere.
- **`POST /store/order` can't prove you earned anything.** It's a call *we* make to place an order for a pet. If we create the "sale", it proves nothing about the vet. Proof has to come from the partner or from your own policy system.

### Translation table

| Our concept | Their concept | Evidence | Confidence | Confirm with partner? |
|---|---|---|---|---|
| Insured animal | `Pet` | `Pet`: name, category, tags, status | Medium | Yes |
| Species | `Category`? | `Category` is only `id` and `name`, no description | Low | Yes |
| Policyholder | `User`? | Not linked to `Pet` or `Order` (D3) | Low | Yes |
| Vet or clinic | None | No vet, clinic, or account field in any schema | **Blocked** | B4 |
| Price | None | No price field anywhere | **Blocked** | B2 |
| Signed policy | `Order`, status approved? | `Order`: petId, quantity, shipDate, status, complete. No price, no owner | Low | B2 |

**New blocker:**

- **B4. No vet or clinic in the API.** Your 3-month goal, "50 vets selling", can't be measured from it.

**Working backwards:** the goal is a signed policy, from a new customer, credited to PetStore CRM. That needs a policyholder (D3), the pet's details (`findByStatus` or `GET /pet/{petId}`), an accepted price (B2), and the vet behind it (B4). The API supplies only the pet. A normal day means one `findByStatus` call per polling interval, all day, each returning the full list (D2, D6), just to notice new pets.

### Decisions you own

| # | Decision | Options | Owner | Needed before |
|---|---|---|---|---|
| C1 | First version | A) Full in-CRM flow, as you proposed. Waits on B1, B2, B4, D3. B) **Proposal:** vets hand owners a PetStore CRM referral link or code to your own quote page. No API calls, so it avoids every blocker. Rough size: small (assumption for engineering to confirm). C) Wait for PetStore CRM's real API before building anything. | You, with Sales and engineering | Engineering estimates |
| C2 | Source of truth for "came from PetStore CRM" | Referral code on your side, a monthly partner statement, or an API event if their real API has one | You, with finance | Launch |
| C3 | How you decide "new customer" | Match on email, on name and address, or on any existing policy with you | You, with finance and legal | First commission statement |

Your proposal is option A for every vet at once. The monthly commission report needs signed policies, so it waits on C2.

**To confirm:**

1. Does the deal require the sale to happen inside the CRM? That decides whether option B is allowed.

**Your next action:** take C1's three options to Sales and your engineering lead.

### Step 4. Draw it

Before I draw anything: sketch the main flow in words, from the vet's first action to the money, for the version you're leaning toward.

## You

> Sales says the deal says "integrated in the CRM", so B is only a fallback. We go with A, but as a pilot. Sketch: 1. Vet opens the pet in PetStore CRM. 2. We get the pet. 3. We show the price in the CRM. 4. Owner says yes, vet clicks sell. 5. We get paid.

## Assistant

Noted: C1 is A as a pilot, with B as the fallback. Your sketch has the right order. Here's what it skips:

- **Step 2 "we get the pet":** nothing pushes it to you. You keep asking until it appears (D2), while the owner waits.
- **Between 4 and 5, the owner's details and consent.** No policyholder, no policy (D3, D5).
- **Between 4 and 5, your own work:** issuing the policy and the new-customer check (C3).
- **Steps 3 and 4 don't exist in the API** (B2).
- **Step 5:** nothing reports a signed policy or money (B2, C2).

The main flow for the pilot, with the blind spots marked:

```mermaid
sequenceDiagram
    actor V as Vet
    actor O as Pet owner
    participant PS as PetStore CRM API
    participant INS as Our systems
    V->>PS: Adds or opens the pet (assumed)
    loop Until the new pet appears (assumed)
        INS->>PS: GET /pet/findByStatus
        PS-->>INS: Pets with status available
    end
    alt Pet deleted before we read it
        INS->>PS: GET /pet/petId
        PS-->>INS: 404 Pet not found
        Note over V,INS: Vet sees no price, owner may leave
    else Pet found
        INS->>INS: Prices the policy (assumed)
        Note over PS,INS: No call to send the price back - B2
        V->>O: Shows the price (assumed)
        O->>V: Agrees and gives contact details (assumed)
        Note over V,INS: No owner field and no consent - D3 and D5
        INS->>INS: Issues policy and checks new customer (assumed)
        Note over PS,INS: API never reports a signed policy - B2 and C2
    end
```

**To confirm:**

1. Did Sales quote the contract wording, or summarize it? "Integrated" could still allow a link from the CRM.

**Your next action:** show the diagram to your engineering lead and ask which arrows they'd build.

### Step 5. The devil is in the details

1. If the pet isn't found, what does the vet see?
2. If the price doesn't come back fast enough, what happens to the owner in the room?
3. What if the same animal reaches you twice?

## You

> 1. Show "pet not found" and let the vet retry. 2. The vet can call our call center. 3. Duplicates won't happen, each pet has an id.

## Assistant

1 and 2 are reasonable. Two corrections:

- **"Pet not found" is the API's wording, not a message for a vet.** Tell the vet what to do next.
- **The call center fallback loses the credit.** Unless the call center records the source (C2), that sale won't count for PetStore CRM. It also needs the pet details.
- **Duplicates will happen.** The id belongs to the record, not to the animal. Two clinics, or one vet entering a pet twice, create two ids for the same animal. That's a new finding:
  - **D7. The API can't tell when two records are the same animal.** `Pet` has no unique animal identifier. Risk: two policies, or commission counted twice.

### Error table

| Call | Code | What it means | Customer sees | Proposed behaviour | Who decides |
|---|---|---|---|---|---|
| `GET /pet/{petId}` | 404 | Pet not found | Vet: no price | Proposal: "We couldn't find this pet. Check the record, or give the owner the referral link" (C1 fallback) | You, with design |
| `GET /store/order/{orderId}` | 404 | Order not found | Nobody directly. Your sales count | Proposal: don't count it as sold, flag it for reconciliation | You, with finance |

The 400 codes on `GET /pet/{petId}`, `GET /pet/findByStatus`, and `GET /store/order/{orderId}` (invalid id or status) look the same to the vet. Engineering owns them.

**Undocumented cases:** timeouts, which matter most with the owner waiting. Authentication failures, with no 401 or 403 anywhere. Server errors (D4). Rate limits (D6). Duplicates (D7).

Share this with the people who'll build and test it, such as design, engineering, and QA. They will help you complete it.

**To confirm:**

1. Will your call center handle pet insurance at launch?

**Your next action:** send the error table to your designer and QA lead.

### Step 6. Try it

The documented server, `petstore.swagger.io`, is a public demo, so it counts as a test environment. Use made-up data only. Which 3 calls would you try first in Swagger's "Try it out", and what would each prove?

## You

> 1. `GET /pet/findByStatus` with "available", to see the pets. 2. `POST /store/order` to create a fake policy. 3. `GET /user/login` with my work login, to check access.

## Assistant

- **1 is good.** Also check how many pets come back and how long it takes.
- **2 is fine with made-up data,** but it doesn't create a policy. What it shows is whether a write goes through with no key (B3).
- **3: never.** Don't put your work login, or any real password, into a public demo. This call sends the password in the URL (D5). You don't need it to check access.

| Test | What to check |
|---|---|
| `GET /pet/findByStatus`, status available | How many pets come back, and how long it takes, with no paging (D2, D6) |
| `POST /pet` with a made-up pet, then `GET /pet/{petId}` with the new id | Whether the create returns an id at all (D4), and whether the pet was really saved |
| `GET /pet/{petId}` with an id that doesn't exist | Whether you get the documented 404 |
| `POST /store/order` with no key | Whether it accepts a write with no authentication (B3) |
| `GET /user/{username}` with `user1` (the file's own test value) | Whether the response includes a password (D5) |
| `GET /store/order/{orderId}` with 11 | The file says ids outside 1 to 10 "will generated exceptions". See what really comes back |

Results describe the demo, not PetStore CRM's real API (B1). Never use real customer data.

**To confirm:**

1. Can you run these yourself, or do you need someone with Postman?

**Your next action:** run the first three tests and note what comes back.

### Step 7. Connect with users

1. What will the vet see in the CRM, screen by screen?
2. Which fields do you need to issue a pet policy?

## You

> I ran 1 and 3. The first returned a long list, the third gave a 404 as documented. The vet sees a "Get insurance price" button, then the price, then "Sell". To issue a policy we need pet name, species, breed, age, owner name, and email.

## Assistant

Useful results. A long list with no paging confirms D6 matters. Your screens are a good outline, but one thing is missing: **those screens live in PetStore CRM's product, not yours.** Neither the button nor the price exists in the API (B2), so PetStore CRM would have to build them.

### Product impact

- **New in the CRM:** a price button, a price screen, a sell step. Built by PetStore CRM, so it depends on their roadmap.
- **States the vet sees:**
  - **Loading:** the owner is waiting.
  - **Success:** the price.
  - **Empty:** missing species or age, so no price.
  - **Not available:** a clinic outside the pilot, or a breed you don't cover.
  - **Error:** step 5.
- **Legal display** (general knowledge, confirm with an expert): before buying insurance, the customer usually must receive pre-contract information, in the EU a standard product information document, and agree to their data being shared.
- **Where users leave:** with the referral link or the call center fallback, the owner leaves the CRM. You lose the credit unless a code travels with them (C2).

### Data mapping

| Direction | Field | Documented as required? | Can be empty? | Do we have it, or what do we do with it? | Validation |
|---|---|---|---|---|---|
| We receive | `Pet.id` | No | Yes | Key to link the pet to its price | int64 |
| We receive | `Pet.name` | Yes | No | Show it on the price and the policy | Text, no rules |
| We receive | `Pet.category.name`, species? | No | Yes | Proposal: if empty, ask the vet to pick a species before pricing | Free text |
| We receive | `Pet.status` | No | Yes | Ignore: it means for sale (naming warning) | available, pending, sold |
| We receive | `Pet.photoUrls` | Yes | No | Not needed for pricing | List of text |
| We receive | Breed | Not in schema | | Needed for pricing | |
| We receive | Age or date of birth | Not in schema | | Needed for pricing | |
| We receive | Unique animal id, such as a microchip number | Not in schema | | Needed against duplicates (D7) | |
| We receive | Owner name and email | Not in schema on `Pet` (`User` has them, unlinked, D3) | | Needed for the policy | |
| We receive | Owner consent | Not in schema | | Needed before sharing data (D5) | |
| We send | Price | Not in schema (B2) | | **Ask** | |

**To confirm:**

1. Which pet data does your pricing really need? Breed and age, or more?
2. Who on your side owns the vet's experience if PetStore CRM builds the screens?

**Your next action:** get the list of pricing factors from your pricing team.

### Step 8. Rollout

1. Which vets go first, and why?
2. What would make you stop and roll back?

## You

> All PetStore CRM vets on January 1st. Q1 is the target, so we can't wait. We'd roll back if sales are low.

## Assistant

Two corrections:

- **All vets on day one is the riskiest option.** Real owners, their personal data, and a regulated product, with B1 to B4 still open. A pilot fits better.
- **Low sales isn't a rollback trigger.** It's a business signal you review. Rollback triggers are about harm.

Every threshold below is an example to agree with your team.

- **Approach:** a pilot launch first, because a wrong price or leaked owner data reaches real customers. Then progressive, for example 10%, 25%, 50%, then 100% of PetStore CRM vets.
- **Pilot scope:** a few clinics in one region, with vets trained for it.
- **Rollback triggers:**
  - Any policy issued with the wrong pet or owner.
  - Price failures above an agreed rate.
  - Any owner data sent somewhere it shouldn't go (D5).
- **Tell before launch:** your support team and call center, Sales, PetStore CRM, compliance and legal, and the pilot vets.

**Expanded, since this is Coach mode:**

- **Sandbox testing:** 10 to 20 cases on PetStore CRM's real test environment, once B1 is answered. Cover a normal pet, a missing species, a deleted pet, a duplicate animal (D7), and a slow response.
- **Pre-mortem:** "It's the end of Q1 and this failed. Why?" Likely answers: the real API never arrived (B1), vets ignored the button, commission disputes (C2).
- **Communication plan:** the Q1 target owner gets the realistic number from step 1. The partner gets a shared launch checklist. Internal teams get support scripts.

**To confirm:**

1. Is January 1st in the contract, or Sales' hope?

**Your next action:** run the pre-mortem with Sales and your engineering lead.

### Step 9. Business data and metrics

What will you track from day one, so you can check the 2% later?

## You

> Policies sold per month, and revenue.

## Assistant

Those are the results. But if 2% turns out to be 0.5%, they won't tell you where it broke. You need the steps before them.

- **Track from day one:**
  - Price requested, with pet id and clinic (B4)
  - Price shown, and how long it took
  - Policy signed, premium, new or existing customer (C3), source code (C2)
- **What the API can't report:** signed policies, money (B2), and which vet (B4). Your policy system must record the first two, and PetStore CRM must report vet activity. Otherwise nobody can measure "50 vets selling".
- **Alerts that matter most:**
  - Zero price requests for an agreed time during clinic hours
  - Errors on pet reads above an agreed limit
  - The polling job stopping (D2)
- **Targets:** 200 policies and €3,000 a month at 2%, if all are new customers (step 1). Share of new customers: **Target to agree**. Active vets at 3 months: 50 (your number).

**Expanded:**

- **Technical:** error rate, time to show a price, polling delay.
- **Business:** signed policies divided by potential cases, share of new customers, revenue.
- **Operational:** active vets, call center fallbacks.

Review daily in the first month, weekly in the first quarter, then monthly.

**To confirm:**

1. Who owns the dashboard on your side?

**Your next action:** add these events to the requirements, so they're built in from the start.

### Step 10. Teach it

Five questions a senior engineer would ask. Answer in a line each.

1. How does our system find out a vet opened a new pet, and how fast?
2. What does the vet see if the pet's species is empty?
3. Why can't `POST /store/order` mean "policy signed"?
4. How do we know a signed policy came from PetStore CRM and is a new customer?
5. What must PetStore CRM answer before engineering starts?

## You

> 1. They send it to us right away. 2. An error. 3. It has no price and no owner. 4. We ask them for a monthly report. 5. Whether the API is real.

## Assistant

- **1. Wrong.** Nothing in this file lets them send anything. We keep asking with `findByStatus` (D2), and real time is unproven.
- **2. Partly.** Not an error, an empty state, and that's a design decision. The proposal from step 7: ask the vet to pick a species first.
- **3. Right.** Also, it means buying a pet, and it has no authentication (B3).
- **4. Half right.** A monthly report is one option for C2. The new-customer check is yours (C3), not theirs.
- **5. Right, B1 first.** But even a real API may still lack prices and vets (B2, B4). Ask about those in the same message.

Now the 30-second version: explain this integration to the owner of the Q1 target, in your own words.

## You

> "We're integrating with PetStore CRM so vets can sell our insurance. It should bring €150k a month. We're waiting on some API answers."

## Assistant

It's short, which is good. Three problems:

- **€150k is the ceiling,** not the plan (step 1).
- **"Waiting on some API answers" hides the real risk.** The file is a demo and can't do the core of the deal.
- **There's no ask.** The listener doesn't know what you need from them.

An improved version:

> "PetStore CRM reaches 35% of vets, and we want those vets to offer our pet insurance inside it. At Sales' 2% rate, that's about 200 policies and €3,000 a month, before we exclude existing customers. The file they sent is a public demo, and it has no way to send a price or report a sale, so we can't start building yet. We either get their real API, or we start with a referral link to our own quote page. I need your decision on which first version we take."

### Questions for the partner

1. Is `petstore.swagger.io` your production API? If not, please send your real API definition file, with its version, its date, and a test environment address. (B1)
2. How can we send a price to the vet inside PetStore CRM? (B2)
3. How will you tell us when an owner signs: an event we receive, a call we make, or a report? (B2, C2, D2)
4. How can we identify the clinic and the vet behind each pet? (B4)
5. How do we receive the owner's details linked to the pet, and with what consent and legal basis? (D3, D5)
6. Which authentication should one system use to call yours, and do you need our IP addresses for an allowlist? (B3, D1)
7. Can you document all error codes, including authentication failures, server errors, and timeouts? (D4)
8. What are your rate limits, and do lists support paging or a "changed since" filter? (D2, D6)
9. Is there a unique id for each animal, such as a microchip number? (D7)
10. Do you accept only `https`, and how do you handle and retain passwords and personal data? (D5)
11. Can you fix the copy-pasted descriptions and typos in the file? (documentation hygiene)

**To confirm:**

1. Which C1 option will you take to the target owner: A as a pilot, or B first while you wait?

**Your next action:** send the partner questions through Sales today, with question 1 first.
