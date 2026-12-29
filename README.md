# API Documentation Analyzer

**Understand it. Draw it. Teach it.**

A set of instructions that turns an AI assistant (Claude, ChatGPT, Gemini…) into an integration lead. It helps you understand an API integration from the first request to the rollout, even if you don't have a technical background.

You give it the partner's API documentation and the request you received. It gives you back:

- **What's blocking you:** things you can't build, test or launch without, such as no authentication described or no test environment.
- **What changes your product:** fields you don't have, screens you'll need, limits that shape the user experience.
- **The decisions you own,** with options and who should decide.
- **Questions for the partner,** sorted by owner (technical, legal, business), ready to send.
- **One diagram** of the flow, and a data map of what you send and receive.

It's for product managers, analysts, founders, operations and project leads, designers, and developers new to integrations.

> AI can read the documentation for you. It can't understand the integration for you.

## How to use it

The analyzer is one file, [`skills/api-documentation-analyzer/SKILL.md`](skills/api-documentation-analyzer/SKILL.md). It works as a skill or as plain instructions.

**As a plugin (Claude Code):** run this in Claude Code (version 2.1.275 or later):

```
/plugin install api-documentation-analyzer --marketplace daviddlh11/Product-API-Documentation-Analyzer
```

On older versions, add the marketplace first, then install:

```
/plugin marketplace add daviddlh11/Product-API-Documentation-Analyzer
/plugin install api-documentation-analyzer@api-documentation-analyzer
```

**As a skill (Claude):**

- **Claude Code, without the plugin:** copy the `skills/api-documentation-analyzer` folder into `~/.claude/skills/` (for you) or `.claude/skills/` in a project (for your team).
- **Claude.ai:** zip the `api-documentation-analyzer` folder and upload it under Settings → Capabilities → Skills.

Claude then uses it automatically when you share API documentation and ask about an integration.

**As instructions (any AI chat: Claude, ChatGPT, Gemini…):** upload `SKILL.md` to a chat or project, or paste it into the project's instructions. Uploading it as a file works best, because some tools limit instructions to a few thousand characters.

**Then:**

1. Share the API documentation: an OpenAPI (Swagger) file, a WSDL with its XSD files, or PDFs.
2. Send a message like this:

> Mode: Analyze. My role: product manager. Documentation: [the file, with its version and date]. The request: "[the email or ticket, in the sender's words]". About us: [your product or team, and its users]. What exists today: [the current process or provider, if any]. Numbers: [volumes, prices, costs or revenue rules].

You don't need to say whether the integration sends or reads data, how fresh the data must be, or whether the API is a demo. The analyzer works those out and shows you what it inferred so you can correct it.

## Three modes

| Mode | Use it when | You get | Example |
|---|---|---|---|
| **Coach** (default) | It's your first integration, or you want to learn | One step at a time. It asks you first, then fills the gaps. | [Petstore conversation](examples/petstore-coach-conversation.md) |
| **Analyze** | You know the basics and want a report to act on | A report with a main body of about 1,500 words, plus appendices | [Petstore report](examples/petstore-analyze-report.md) |
| **Quick scan** | You want a first look in 10 minutes | The flow diagram, blockers, top design impacts and the top 5 questions for the partner, in about 400 words | [Petstore quick scan](examples/petstore-quick-scan.md) |

## What an Analyze report looks like

1. **Decision summary:** readiness in 7 areas, blockers, decisions you own, a proposed first version, and your next 3 actions
2. **Why:** the business case and its weakest assumption
3. **How it works:** the call chain, a sequence diagram, and naming traps
4. **Design impacts**
5. **Product impact:** new screens, states to design, what users see
6. **When things go wrong:** errors and what the customer sees
7. **Questions for the partner:** up to 10 must-ask questions
8. **Rollout and metrics**

Appendices hold the full data mapping, documentation issues, remaining questions and test calls.

Every finding gets a number (B1 for blockers, D1 for design impacts, C1 for decisions) and is explained once. Every claim about the API points to where it comes from in the documentation, and anything that isn't documented is labelled as an assumption.

## Examples

Generated on two public demo APIs, with fictional businesses:

| Mode | Example |
|---|---|
| Coach | [Petstore conversation](examples/petstore-coach-conversation.md): the full workflow from intake to teach-back (steps 0 to 10), with a user who gets things wrong and is corrected |
| Analyze | [Petstore report](examples/petstore-analyze-report.md): an insurer that must **send** cases to a partner (Swagger Petstore v2) |
| Analyze | [FakeRESTApi report](examples/fakerestapi-analyze-report.md): a reading app that wants to **show** a partner's book catalog (FakeRESTApi.Web V1) |
| Quick scan | [Petstore quick scan](examples/petstore-quick-scan.md): the same insurer case as the report, in about 400 words |

The prompts for the reports and the quick scan are at the end of the analyzer file, under "Test prompts". The Coach conversation uses an earlier version of the PetStore story, based on revenue instead of savings. The method is the same.

## What it has been tested on

- Two public OpenAPI files (Swagger Petstore v2 and FakeRESTApi.Web V1)
- One real set of PDF partner documentation (not published)

WSDL (SOAP) support follows the same rules but hasn't been tested on real files yet. Feedback and examples are welcome.

## Limits

It helps you prepare, ask better questions, and spot risks. It doesn't replace your engineering, security, legal, or privacy review.

Don't upload API keys, passwords, customer data, or confidential partner documents to an AI tool unless your organization has approved it.

## Author

Created by David de la Horra, from his guide "How to survive an API integration".

## License

[CC BY 4.0](LICENSE). You're free to use, share, and adapt it, including commercially, as long as you credit the author, for example: "Based on the API Documentation Analyzer by David de la Horra".
