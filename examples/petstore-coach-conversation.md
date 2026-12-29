# Coach mode: example conversation (Swagger Petstore v2, fictional business)

Coach mode goes one step at a time: it asks first, waits for your answer, then fills the gaps. This is the full conversation, from intake (step 0) to teaching it back (step 10). The user is a fictional product manager who gets some things wrong on purpose, so you can see how the coach corrects them.

## You

> My role: product manager. Documentation: the Swagger Petstore v2 definition file. The request: "Sales just signed a deal with PetStore CRM. We need to start sending them our pet treatment cases ASAP to hit our Q1 savings targets." About us: ExampleShield, an insurer launching pet insurance.

## Assistant

You didn't pick a mode, so I'll use **Coach**: one step at a time, I ask first, you answer, then I fill gaps and correct. If you'd rather have a full report, say **Analyze**; for a 10-minute look, say **Quick scan**.

One reminder before we start: don't paste API keys, passwords, customer data, or the confidential deal terms here unless your organization has approved this tool.

### Step 0. Intake

**Documentation used:** "Swagger Petstore", Swagger 2.0 definition file, API version 1.0.9. The file has no date.

**What I inferred** (all to confirm):

| Item | Inferred | Evidence |
|---|---|---|
| Direction | **We send.** | The request says "start sending them". The file has create operations, such as `POST /pet` and `POST /store/order`. |
| Freshness | **Open.** "ASAP" reads as a launch deadline, not as how fast each case must arrive. | Request wording. We'll settle it in step 1. |
| Real or demo API | **Possibly a demo.** | `info.description` says "sample server". The host is `petstore.swagger.io`. The file offers a shared test key (`special-key`). The title is "Swagger Petstore", not "PetStore CRM". |
| Volume | **Not given.** | No numbers in the request. |
| Goal | **Savings in Q1** from cases sent to PetStore CRM. | "to hit our Q1 savings targets". How a case saves money isn't stated. |

**Integration type (provisional):** case creation, we send to the partner. The demo signal matters most: if this file isn't PetStore CRM's real API, everything after step 0 is practice, not planning.

**To confirm:**

1. What is a "case" for you, and how does sending one save money? Any numbers: cases per month, cost per case, the discount.
2. What happens today: do cases reach vets some other way, such as by phone or email?
3. Where did this file come from: did PetStore CRM send it as their API, or did someone find it?

**Your next action:** ask Sales what the signed deal says about the discount: how much, and on which treatments. Answer 1 depends on it.

Start with question 1: what's a "case", and how does it save you money?

## You

> A case is a customer's pet that needs treatment. When Luna the dog hurts her paw, that's a case. The deal works like garages in car insurance: we send vets more work, and they give us a 5% discount. PetStore CRM is used by 35% of vets, about 10,000 potential cases a month, and the average case costs us €300. Today our claims agents call the vets one by one. PetStore CRM sent Sales the file. So we save 10,000 × €300 × 5% = €150k a month, easy.

## Assistant

Luna is a good example, so let's keep her. Your answer closes most of step 0. One update to the inferred table:

| Item | Inferred | Evidence |
|---|---|---|
| Real or demo API | **Still possibly a demo**, even though PetStore CRM sent it. | Same signals as before. We'll treat it as a finding in step 2. |

### Step 1. Why: checking your math

Your arithmetic is right: 10,000 × €300 × 5% = €150,000. That's €15 per case. But it's the **ceiling**, not the forecast. It assumes three things:

1. **You have 10,000 cases a month.** You're only launching pet insurance. 10,000 is the potential, not the number of Lunas you'll have in Q1.
2. **Every customer accepts the vet you suggest.** Some will prefer the vet they already know.
3. **Every vet applies the discount, on every treatment.** Someone has to check it.

The formula with what's missing:

**Monthly savings = cases opened (Target to agree) × share of customers who accept (Target to agree) × €15**

To give you a sense of scale: every 100 cases you really send save €1,500.

The weakest assumption, as a skeptical finance lead would put it: "We haven't launched yet. Where do 10,000 cases a month come from?"

There's also a second kind of value you didn't mention: your agents would stop calling vets one by one. Measure how long a call takes today, so you can show that saving too.

**To confirm:**

1. How many cases a month do you expect in the first months, and what share of customers would accept your vet? If you don't know, who could tell you?
2. How fast must a case reach the vet?
3. What does success look like in 3 months, 6 months, and 1 year?

The smallest first version is a separate decision. We'll get to it in step 3.

**Your next action:** take the formula above to your head of claims, and ask for the two missing numbers.

Start with question 1: how many cases, and how many customers would accept?

## You

> Claims expects 2,000 cases a month at first, and thinks 6 in 10 customers would accept our vet. The case should arrive in a few minutes, because the pet is waiting. Success: in 3 months, 50 clinics receiving cases. In 6 months, €150k a month saved. In 1 year, all our customers are happy with their vet. We'll measure cases sent.

## Assistant

Now you have real numbers to work with. One update to the inferred table:

| Item | Inferred | Evidence |
|---|---|---|
| Freshness | **Near real time**, a few minutes. | Your answer: the pet is waiting. |

**Integration type:** near real-time case creation, one way.

### Step 1. Your case, corrected

1. 2,000 cases × 60% = 1,200 cases sent a month
2. 1,200 × €15 = **€18,000 saved a month**
3. Over a year: €216,000, if nothing changes

What to fix:

- **Your 6-month target doesn't match your own numbers.** €150k a month needs 10,000 cases sent. With 1,200 it's €18,000, about eight times less. One of the two has to change. That's a call for whoever owns the savings target, not for me.
- **"Cases sent" doesn't prove savings.** A case only saves money if the vet applies the discount. You need the final cost of each one. Step 2 shows whether the API helps.
- **"All our customers are happy" isn't measurable yet.** Turn it into a number you choose, such as a satisfaction score after treatment.
- **50 clinics in 3 months** is measurable. Keep it.

**To confirm:**

1. Who will reconcile the €150k target with the €18,000?
2. How long does an agent spend today finding and calling a vet?

**Your next action:** send the three-line math above to the owner of the savings target.

### Step 2. Read the documentation

Open the file yourself, in Swagger UI or by importing it into Postman. Then tell me:

1. How do we prove we're allowed to call this API?
2. Which operations would you use to send Luna's case?
3. Which fields are required for those?

## You

> Auth is OAuth2, it says `petstore_auth`. PetStore's technical team told us that a case is called an "order" in their CRM, so I'd use `POST /store/order`. One call and it's done. An order has nothing required, which seems easy.

## Assistant

Asking their technical team was the right move: you'd never guess "order" from the documentation. What to correct:

- **It's two calls, not one.** An order points to a pet through `petId`. If Luna isn't in PetStore yet, you must create her first with `POST /pet`.
- **Authentication isn't the same everywhere.** `POST /pet` uses OAuth2, but `POST /store/order`, the call you picked, has no security at all.
- **You missed two required fields.** They're on the pet, not on the order: `name` and `photoUrls`.
- **"Nothing required" isn't easy, it's a gap.** The API won't tell you what it needs to accept an order, or stop you from sending one without a pet.

### Call chain

| Call | We send | We get back | Feeds into |
|---|---|---|---|
| 1. `POST /pet` | `name`, `photoUrls` | Only the 405 error is documented | `petId` for the order |
| 2. `POST /store/order` | `petId`, `quantity`, `status` | 200 with the `Order` | Order id, saved on our case |
| 3. `GET /store/order/{orderId}`, maybe later | Order id | 200 with the `Order` | Case status |

| Resource | Create | Read | Update | Delete | Needed? |
|---|---|---|---|---|---|
| Pet | `POST /pet` | `GET /pet/{petId}` | `PUT /pet` | `DELETE /pet/{petId}` | Create |
| Order | `POST /store/order` | `GET /store/order/{orderId}` | None | `DELETE /store/order/{orderId}` | Create, maybe read |
| User | `POST /user` | `GET /user/{username}` | `PUT /user/{username}` | `DELETE /user/{username}` | Unclear (step 3) |

**How the data is connected:** an `Order` points to a pet through `petId`. Nothing links a `User` to a `Pet` or an `Order`, so the API can't say who Luna's owner is.

**Naming warning:** here a pet is stock for sale. `Pet.status` is available, pending, or sold. For you, the pet is the patient. Luna is not for sale, so never show that status.

### Findings

**Blockers**

- **B1. It looks like a public demo, not PetStore CRM's API.** See the evidence in step 0. Its only server is the public one, so there's no partner test environment either. Nothing after this is final until PetStore CRM confirms its real API.
- **B2. You can create an order without authentication.** `POST /store/order` has no security entry. If the real API works like this, anyone could create a case in your name.
- **B3. The savings can't be checked.** No schema has a field for the treatment cost or the discount.
- **B4. The case details have nowhere to go.** `Order` has no field for the treatment, the owner, or the clinic. The vet would receive Luna's name, but not that her paw hurts.
- **B5. No privacy terms.** The vet needs to contact the owner, but nothing says how owner data is used or kept.

**Design impacts**

- **D1. The pet's ID isn't documented.** `POST /pet` lists only `405 Invalid input` and no success response. You need that ID for the order.
- **D2. No order field is required.** Your own form has to check that there's a pet.
- **D3. The OAuth2 flow doesn't fit.** `petstore_auth` uses the implicit flow. General knowledge, confirm with engineering: it's built for a person logging in through a browser, not for one system calling another.
- **D4. Errors are partly documented.** No authentication or server errors on the calls you'd use.
- **D5. No rate limits on your calls.** Only `GET /user/login` returns an `X-Rate-Limit` header.
- **D6. Status is hard to follow.** `GET /store/order/{orderId}` accepts only ids from 1 to 10, and the API can't notify you of changes.

**Documentation hygiene** (one partner request): a typo, "will generated exceptions", and an order described as "purchasing the pet".

**To confirm:**

1. Did PetStore's team tell you in writing that a case is an order?
2. Who leads engineering on your side, for B2 and D3?

**Your next action:** ask Sales to put B1 to PetStore CRM today. Everything else depends on it.

### Step 3. Connect the dots

1. Map your concepts to theirs: pet, owner, treatment, clinic, case status, discount. Which have no match?
2. Working backwards: what's the last call that creates the case, and what does it need?
3. What's the smallest first version you'd ship?

## You

> Pet = `Pet`, owner = `User`, treatment = maybe a tag on the pet? Clinic has no match. Case status = order status, so "delivered" means treated. Discount has no match. The last call is `POST /store/order` and it needs the `petId` from `POST /pet`. First version: all clinics in Q1, with live status and a savings dashboard.

## Assistant

You worked backwards perfectly this time: the order needs the pet, so the pet comes first. Three corrections on the mapping:

- **Owner = `User` has no link to anything.** You could create Luna's owner, but nobody would know she's theirs. It's a guess, not a match.
- **The treatment in a tag is a workaround the partner never agreed to.** A vet may never look there. Ask first (B4).
- **"Delivered" may not mean treated.** The file only lists three words: placed, approved, delivered. It doesn't say what they mean for a vet.

### Translation table

| Our concept | Their concept | Evidence | Confidence | Confirm with partner? |
|---|---|---|---|---|
| Case | `Order` | PetStore's technical team told you | Medium | Yes, in writing |
| Patient | `Pet` | `Order.petId` points to it | Medium | Yes |
| Case status | `Order.status`? | placed, approved, delivered, not explained | Low | Yes |
| Owner | `User`? | Not linked to `Pet` or `Order` | **Blocked** | B4 |
| Treatment | None | No field in any schema | **Blocked** | B4 |
| Clinic | None | No field in any schema | **Blocked** | B4 |
| Cost and discount | None | No field in any schema | **Blocked** | B3 |

**Calls a day:** 1,200 cases a month is about 40 a day, so about 80 calls. That's low, but ask for the limits anyway (D5).

### Decisions you own

| # | Decision | Options | Owner | Needed before |
|---|---|---|---|---|
| C1 | First version | A) Everything at once, as you proposed. Waits on B1 to B5 and D6. B) **Proposal:** send new cases one way to a few clinics, save PetStore's ids, and check the discount on the invoices. Still waits on B1, B2, B4 and B5. Rough size: medium (assumption for engineering to confirm). C) Keep calling, but only clinics that use PetStore, and ask for the discount by phone. No API needed. | You, with engineering and claims | Engineering estimates |
| C2 | What a case contains | Pet and treatment / plus owner contact / plus chosen clinic | You, with legal and claims | Partner data agreement |
| C3 | How savings are proven | PetStore reports the cost / you read it from the invoices / both | You, with finance | Launch |

**To confirm:**

1. Does the deal give you the discount if you send the case by phone? That decides whether option C can start now.

**Your next action:** take C1's three options to your head of claims and your engineering lead.

### Step 4. Draw it

Before I draw anything: sketch the main flow in words, from the claims agent's first action to the created case.

## You

> The deal covers phone cases too, so we start with C and build B. Sketch: 1. The claims agent fills in the case form. 2. We create the order. 3. We create the pet. 4. The vet gets the case. 5. The agent sees that it worked.

## Assistant

Good decision: you start saving before anyone writes code. Noted: C1 is C now, then B.

Your sketch has all the pieces. Here's what to fix:

- **Steps 2 and 3 are the wrong way round.** In step 3 you told me the order needs the pet's ID, so Luna goes first. This is why drawing helps: it's easy to say it right and still draw it wrong.
- **There's a hidden arrow between them.** PetStore has to give you Luna's ID. That answer isn't documented (D1).
- **Step 4 is an assumption.** Nothing in the file says how or when the vet sees the order.

```mermaid
sequenceDiagram
    actor CA as Claims agent
    participant ES as ExampleShield Backoffice
    participant PS as PetStore API
    actor V as Vet
    CA->>ES: Fill in the case form and submit
    ES->>PS: POST /pet with name and photoUrls
    alt Pet created
        PS-->>ES: Pet ID (assumed, not documented)
        ES->>PS: POST /store/order with petId
        PS-->>ES: 200 with the order
        ES-->>CA: Show that the case was created
        PS->>V: Vet sees the case (assumed)
    else Invalid input
        PS-->>ES: 405 Invalid input
        ES-->>CA: Case not sent, check the pet details
    end
    Note over PS,V: API never reports the cost or the discount
```

**To confirm:**

1. How will the vet find out that there's a new case: a screen, an email, or a call?

**Your next action:** explain the drawing to a claims agent, and ask what's missing.

### Step 5. The devil is in the details

Go through the drawing arrow by arrow and start with what would hurt Luna most:

1. If PetStore rejects the pet, what does the agent see?
2. If Luna is created but the order fails, what do you do?
3. If PetStore doesn't answer at all, what happens to the case?

## You

> 1. We show "405 Invalid input". 2. We start again from the beginning. 3. That won't happen, PetStore is a big company.

## Assistant

- **1. An agent can't do anything with "405 Invalid input".** Tell them what to fix, such as "Check the pet's name and photo".
- **2. Starting again creates a second Luna.** You already have her ID, so keep it and retry only the order. That's a new finding and a new decision:
  - **D7. A case can be half created or duplicated.** The two calls are separate, and no duplicate check is documented.
  - **C4. If the pet is created but the order fails:** retry the order with the same pet, or hold the case for the agent. Owner: you, with engineering and claims. Needed before design.
- **3. It will happen, even to big companies.** You don't need a perfect solution on day one. Save the case, alert the team, and let the agent call the vet. You already know how to do that, because it's what you do today.

### Error table

| Call | Code | What it means | Customer sees | Proposed behaviour | Who decides |
|---|---|---|---|---|---|
| `POST /pet` | 405 | Invalid input | Nothing. The agent sees "Check the pet's name and photo" | Keep the form filled in, so the agent only fixes what's wrong | You, with design |
| `POST /store/order` | 400 | Invalid Order | Nothing. The agent sees "Case on hold" | Keep the pet's ID and follow C4 | You, with engineering |

**Undocumented cases:** no answer from PetStore, authentication failures, server errors (D4), rate limits (D5), and an order whose pet doesn't exist.

Share this with the people who'll build and test it, such as design, engineering, and QA. They will help you complete it.

**To confirm:**

1. How long can a case wait before an agent must call the vet?

**Your next action:** send the error table to your designer and QA lead.

### Step 6. Try it

The documented server, `petstore.swagger.io`, is a public demo, so it counts as a test environment. Which 3 calls would you try first in Swagger's "Try it out", and what would each prove?

## You

> 1. `POST /pet` with a real customer's dog, to see if it works. 2. `POST /store/order` with that pet's ID. 3. `GET /pet/{petId}` with an ID that doesn't exist.

## Assistant

- **1: right call, wrong data.** This is a public demo, so anyone could see it. Use a made-up Luna, never a real customer's pet.
- **2 is good.** Also check that it works without any key (B2).
- **3 is good.** You're testing a failure, which most people forget.

| Test | What to check |
|---|---|
| `POST /pet` with a made-up Luna and an empty photo list | Whether it's accepted, and whether it returns an ID (D1) |
| `GET /pet/{petId}` with that ID | Whether Luna was really saved |
| `POST /store/order` with that `petId` and no key | Whether it accepts an order with no authentication (B2) |
| `POST /store/order` without a `petId` | Whether an order without a pet is accepted (D2) |
| The same order sent twice | Whether it creates a duplicate (D7) |
| `GET /pet/{petId}` with an ID that doesn't exist | Whether you get the documented 404 |

Results describe the demo, not PetStore CRM's real API (B1).

**To confirm:**

1. Can you run these yourself, or do you need someone with Postman?

**Your next action:** run the first three tests and note what comes back.

### Step 7. Connect with users

1. What will the claims agent see, screen by screen?
2. Which information does the vet need to treat Luna?

## You

> I ran the first three. Creating Luna returned her with an ID, I could read her back, and the order worked without a key. The agent sees the case form and then "Case created". The vet needs the pet's name, species, age, what's wrong, and the owner's phone number.

## Assistant

Useful results. In the demo, D1 has an answer: the ID does come back. Ask PetStore to document it for the real API. The order without a key confirms B2 in the demo, so raise it with your engineering lead.

Your vet list shows the biggest problem: **of the five things the vet needs, only the name has a clear place in the API** (B4).

### Product impact

- **Changed for the agent:** the case form needs a photo, or a decision to send none, because `photoUrls` is required.
- **States the agent sees:**
  - **Sending:** a few seconds.
  - **Created:** the case is in PetStore. Don't write "the vet has seen it", because you don't know that.
  - **Not sent:** what to fix.
  - **On hold:** PetStore isn't answering, so call the vet.
- **Legal display** (general knowledge, confirm with an expert): the owner must know that their data goes to a vet, and why.
- **Where you lose sight of the case:** once it's in PetStore, neither the agent nor the owner can see what happens next (D6).

### Data mapping

| Direction | Field | Documented as required? | Can be empty? | Do we have it, or what do we do with it? | Validation |
|---|---|---|---|---|---|
| We send | `Pet.name` | Yes | Not stated | **Ask** | Text |
| We send | `Pet.photoUrls` | Yes | Not stated | **Ask.** Could be an empty list, if the real API accepts it | List of text |
| We send | `Pet.category`, species? | No | Not stated | **Ask** | `id` and `name` |
| We send | `Pet.status` | No | Not stated | Leave out: it means for sale | available, pending, sold |
| We send | `Order.petId` | No, but you need it | Not stated | Yes, from `POST /pet` | int64 |
| We send | `Order.quantity` | No | Not stated | Proposal: always 1 | int32 |
| We send | `Order.status` | No | Not stated | Proposal: placed | placed, approved, delivered |
| We send | Age | Not in schema | | **Ask** | |
| We send | What's wrong with the pet | Not in schema (B4) | | **Ask** | |
| We send | Owner's phone number | Not in schema on `Pet` or `Order` (B4, B5) | | **Ask** | |
| We receive | `Pet.id` | Response not documented (D1) | | Save it on the case | int64 |
| We receive | `Order.id` | Not stated | Not stated | Save it on the case. If it's missing, alert the team | int64 |
| We receive | Treatment cost and discount | Not in schema (B3) | | Read them from the invoice (C3) | |

**To confirm:**

1. Which of the five things does your case form already ask for?

**Your next action:** ask two vets what they need to know before a pet arrives.

### Step 8. Rollout

1. Which clinics go first, and why?
2. What would make you stop and roll back?

## You

> All PetStore clinics from the first day of Q1, because the target is Q1. We'd roll back if we save less than expected.

## Assistant

Two corrections:

- **All clinics on day one is the riskiest option.** If something fails, it fails for every pet at once. You're already saving by phone (C1), so you can afford a pilot.
- **Low savings isn't a rollback trigger.** It's a business signal you review. Rollback triggers are about harm.

Every threshold below is an example to agree with your team.

- **Approach:** a pilot launch first, because a lost case means a pet without treatment. Then progressive, for example 25%, 50%, then 100% of clinics.
- **Pilot scope:** a few clinics in one city that your agents already know.
- **Rollback triggers:**
  - Any case that shows as created but never reached the vet.
  - Cases on hold above an agreed rate.
  - Any owner data sent without consent (B5).
- **Tell before launch:** claims agents, support, legal, PetStore CRM, and the pilot clinics.

**Expanded, since this is Coach mode:**

- **Sandbox testing:** 10 to 20 cases on PetStore CRM's real test environment, once B1 is answered. Cover a normal case, a pet without a photo, a rejected order, a repeated case (D7), and no answer from PetStore.
- **Pre-mortem:** "It's the end of Q1 and this failed. Why?" Likely answers: the real API never arrived (B1), vets didn't know what was wrong with the pet (B4), or nobody could prove the discount (B3).
- **Communication plan:** the target owner gets the €18,000 from step 1, not the ceiling. The clinics get a one-page guide. The agents get a short training and a number to call.

**To confirm:**

1. Is there a start date in the contract, or is Q1 only your target?

**Your next action:** run the pre-mortem with claims and your engineering lead.

### Step 9. Business data and metrics

What will you track from day one, so you can check the €18,000 later?

## You

> Cases sent per month, and money saved.

## Assistant

Those are the results. But if you save €5,000 instead of €18,000, they won't tell you why. You need the steps before them.

- **Track from day one:**
  - Cases opened, and how many customers accepted the suggested vet
  - Cases sent, on hold, and not sent, with the reason
  - Luna's pet ID, order ID, and clinic, saved on your side
  - Final cost and discount on each invoice (C3)
- **What the API can't report:** the cost, the discount (B3), and which clinic treated the pet (B4). Your invoices must fill that gap.
- **Alerts that matter most:**
  - No cases sent for an agreed time during working hours
  - Cases on hold above an agreed limit
  - Invoices without the discount
- **Targets:** 1,200 cases and €18,000 a month (step 1). Clinics at 3 months: 50 (your number).

**Expanded:**

- **Technical:** error rate, time to create a case.
- **Business:** share of customers who accept, average cost per case, discount really applied.
- **Operational:** time an agent spends per case, compared with today's calls.

Review daily in the first month, weekly in the first quarter, then monthly.

**To confirm:**

1. Who checks the invoices today, and can they record the discount?

**Your next action:** add these events to the requirements, so they're built in from the start.

### Step 10. Teach it

Five questions a senior engineer would ask. Answer in a line each.

1. Why do we create the pet before the order?
2. What happens to Luna's case if PetStore doesn't answer?
3. If the order fails, why don't we start again from the beginning?
4. How do we know that a vet applied the discount?
5. What must PetStore CRM answer before engineering starts?

## You

> 1. Because the order needs the pet's ID. 2. We save it, alert the team, and the agent calls the vet. 3. We'd create Luna twice. 4. PetStore tells us in the order. 5. Whether the API is real.

## Assistant

- **1. Right.** That's the heart of this integration.
- **2. Right,** and the pet still gets treated.
- **3. Right.** We keep her ID and retry only the order (C4).
- **4. Wrong.** An order has no cost or discount (B3). For now, the invoice is the only proof (C3).
- **5. Right, B1 first.** But a real API may still have no place for the treatment and the owner (B4), or no security on orders (B2). Ask in the same message.

Now the 30-second version: explain this integration to the owner of the savings target, in your own words.

## You

> "We're integrating with PetStore CRM so we can send cases to vets by API. We'll save €150k a month. We're waiting on some API answers."

## Assistant

It's short, which is good. Three problems:

- **€150k is the ceiling,** not the plan (step 1).
- **"By API" means nothing to them.** Say what changes for the agent and the customer.
- **There's no ask.** The listener doesn't know what you need from them.

An improved version:

> "When a customer's pet needs treatment, we'll send the case to a vet who gives us a 5% discount. With the cases we expect, that's about €18,000 a month, not the €150,000 in the target. We can start now by phone, and the integration will save our agents the calls. Before we build it, PetStore has to send us their real API and tell us where the treatment and the owner's details go. I need you to agree on a realistic target."

### Questions for the partner

1. Is `petstore.swagger.io` your real API? If not, please send your definition file, with its version, its date, and a test environment. (B1)
2. How should our system authenticate, including to create orders? (B2, D3)
3. Can you confirm in writing that a case is an order, and what each status means for a vet? (D6)
4. Where do we send the treatment, the owner's details, and the clinic? (B4)
5. How do you use and keep owner data, and is there a data processing agreement? (B5)
6. How will you report the treatment cost and the discount? (B3)
7. What does `POST /pet` return, and is an empty photo list accepted? (D1)
8. Which order fields do you really need, and what happens without a `petId`? (D2)
9. What happens if we send the same case twice? (D7)
10. Can you document all errors and your rate limits? (D4, D5)
11. Can you notify us when an order changes? (D6)
12. Can you fix the typo and the order description in the file? (documentation hygiene)

**To confirm:**

1. Who will tell the clinics that cases may start arriving by phone, and then through PetStore?

**Your next action:** send the partner questions through Sales today, with question 1 first.
