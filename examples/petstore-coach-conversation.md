# Coach mode: example conversation (Swagger Petstore v2, fictional business)

Coach mode goes one step at a time: it asks first, waits for your answer, then fills the gaps. These are the first two turns.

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
