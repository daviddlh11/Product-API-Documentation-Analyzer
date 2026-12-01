# FakeRESTApi integration: API analysis

Analyze · 2026-11-30 · Founder (treated as non-technical) · FakeRESTApi.Web V1 definition file (OpenAPI 3.0.1, version "v1", no date in the file) · Read-only daily catalog update, with a purchase hand-off the API doesn't cover

A reminder, once: don't paste keys, passwords, customer data, or confidential partner contracts into an AI tool unless your organization has approved it.

**Inferred** (assumptions about the context, not facts)

| Item | Inferred | Evidence |
|---|---|---|
| Direction | Inferred: we read only | The request says "show our catalog"; the goal needs only `GET` calls on Books, Authors, CoverPhotos |
| Freshness | Inferred: daily is enough | It's a catalog, and the API offers no webhooks or "changed since" filter |
| Real or demo API | Inferred: possibly a demo | `info.title` is "FakeRESTApi.Web V1", and there is no `servers` section |
| Volume | Inferred: about 20,000 partner-book opens a month | 400,000 monthly users × 5% (your numbers) |
| Goal | Inferred: earn 8% commission on partner books your users buy | The request |

---

## 1. Decision summary

**What we're building:** a daily copy of the partner's books, authors, and covers, shown in your app. The money needs a buy path and commission tracking, which the API lacks.

An **API** lets two systems talk, like a waiter between you and the kitchen. Each **endpoint** is one thing you can ask it.

**Readiness**

| Area | State | Why |
|---|---|---|
| Business case | Blocked | Commission can't be measured (B3) |
| Authentication | Blocked | None documented (B4) |
| Capabilities | Blocked | Catalog yes, buying no (B2) |
| Data | Needs answers | Everything can be empty, one author per book (D2, D3) |
| Errors | Blocked | Only success documented (B5) |
| Limits and performance | Needs answers | No limits, no paging (D4) |
| Security and privacy | Blocked | B4, and passwords in responses (D1) |

**Blockers**

- **B1. A demo API with no address.** The title says "Fake" (`info.title`) and there's no `servers` section. We don't know where to send calls, or whether a real API exists.
- **B2. No way to buy.** The `Book` schema (the shape of a book record) has no price, currency, availability, ISBN, or buy link, and there's no order or cart operation. Users can browse but not purchase.
- **B3. No way to measure the commission.** No operation reports orders, referrals, or sales. You'd have no data to check the 8% you're paid.
- **B4. No authentication documented.** **Authentication** is how the API knows who's calling. There's no `securitySchemes`, yet `POST`, `PUT`, and `DELETE` exist on `/api/v1/Books`, `/Authors`, and `/CoverPhotos`. Anyone could alter the catalog you show.
- **B5. No error codes.** An **error code** is a number saying how a call went. Every operation documents only `200 Success`, so we can't design what users see when things fail.

**Decisions you own**

| # | Decision | Options | Owner | Needed before |
|---|---|---|---|---|
| C1 | First version scope | **Proposal:** (a) browse-only catalog pilot, daily copy, measure opens; rough size small (assumption, engineering to confirm). (b) Full catalog with buying, after B2 and B3. (c) Wait for the partner's answers. | You, with engineering | Engineering starts |
| C2 | How we get the data | (a) **Proposal:** one daily copy on our server, the app reads our copy. (b) Each app calls the partner live. | You, with engineering | Engineering starts |
| C3 | What users see when data is missing | (a) Hide books with no title or cover. (b) Show a placeholder. | You, with a designer | Design starts |
| C4 | How sales are attributed | (a) Require tracked links or codes in the API. (b) Accept a monthly partner sales report, with audit rights. | You, with legal and finance | Signing |

**Next 3 actions**

1. Send the section 7 questions to the partner, starting with B1, B2, and B3.
2. Ask engineering to size C1 and C2, and to run Appendix D once the partner gives a test address.
3. Agree C4 and the commission terms with legal and finance before anything is signed.

## 2. Why

Kind of value: revenue (commission), plus a richer experience for readers.

Monthly case from your numbers:

1. 400,000 users × 5% open a partner book = 20,000 openers
2. 20,000 × 4% buy = 800 buyers
3. 800 × €18 = €14,400 in sales
4. €14,400 × 8% = **€1,152 a month**, about **€13,824 a year**

Checks: it assumes one book per buyer a month (repeat buying: **Target to agree**); commission on the full €18, though VAT and returns may change the base (general knowledge, confirm with an expert); and every sale counted, which the API can't do (B3).

| Scenario | What changes | Commission a month |
|---|---|---|
| Low | Only sales we can prove today (B3) | €0 provable |
| Expected | Your guesses | €1,152 |
| High | Repeat buying | **Target to agree** |

The value looks small: what would it cost to build and maintain?

**Weakest assumption:** that 4% of openers buy, on a partner shop we can't link to, with sales we can't see.

**Success questions:** What does success look like at 3 months, 6 months, and 1 year? How will we measure it (opens are measurable in your app, purchases aren't)? What's the minimum viable integration (see C1)?

## 3. How it works

**Call chain** (in order, for one daily update)

| Call | We send | We get back | Feeds into |
|---|---|---|---|
| `GET /api/v1/Books` | Nothing | All books: id, title, description, pageCount, excerpt, publishDate | Our catalog copy |
| `GET /api/v1/Authors` | Nothing | All authors, each with one `idBook` | Author names on each book |
| `GET /api/v1/CoverPhotos` | Nothing | All covers, each with `idBook` and `url` | Cover images |
| Purchase hand-off | Not in API | Not in API | B2, B3 |

That's 3 calls a day. Using the per-book calls instead would take 1 + 2 × the number of books.

**Capability map**

| Resource | Create | Read | Update | Delete | Needed? |
|---|---|---|---|---|---|
| Books | Yes | Yes | Yes | Yes | Read only |
| Authors | Yes | Yes, also by book | Yes | Yes | Read only |
| CoverPhotos | Yes | Yes, also by book | Yes | Yes | Read only |
| Activities | Yes | Yes | Yes | Yes | No |
| Users | Yes | Yes | Yes | Yes | No (D1) |

**How the data is connected:** `Author.idBook` and `CoverPhoto.idBook` point to `Book.id`. Each author has only one `idBook`, so a person who wrote three books appears three times, and the real world doesn't match (D3).

**Translation table** (only uncertain rows)

| Our concept | Their concept | Evidence | Confidence | Confirm with partner? |
|---|---|---|---|---|
| Price | None | `Book` schema | Blocked | Yes (B2) |
| Buy link | None | All paths | Blocked | Yes (B2) |
| Purchase, commission | None | All paths | Blocked | Yes (B3) |
| Book's author | `Author` with `idBook` | `Author` schema | Medium | Yes (D3) |
| Cover | `CoverPhoto.url` | `CoverPhoto` schema | Medium | Yes (D2) |
| Preview text | `excerpt` | `Book` schema | Medium | Yes, rights (section 7) |

The main flow, from the daily update to a purchase:

```mermaid
sequenceDiagram
    actor R as Reader
    participant APP as Our app
    participant SRV as Our server
    participant FR as FakeRESTApi
    participant SHOP as Partner shop (assumed)
    SRV->>FR: GET /api/v1/Books
    FR-->>SRV: All books
    SRV->>FR: GET /api/v1/Authors and GET /api/v1/CoverPhotos
    FR-->>SRV: All authors and covers
    alt Update fails
        SRV-->>SRV: Keep yesterday copy (assumed)
    end
    R->>APP: Opens partner catalog
    APP->>SRV: Get catalog
    SRV-->>APP: Books with authors and covers
    alt Book has no title or cover
        APP-->>R: Hidden or placeholder, per C3
    else Complete
        APP-->>R: Book page
    end
    R->>SHOP: Taps buy (assumed, no link in API)
    Note over SHOP,SRV: Blind spot, purchase never reported back
```

The records we'd store and how they link:

```mermaid
erDiagram
    BOOK ||--o{ AUTHOR : has
    BOOK ||--o{ COVERPHOTO : has
    BOOK {
        int id
        string title
        string description
        int pageCount
        string excerpt
        datetime publishDate
    }
    AUTHOR {
        int id
        int idBook
        string firstName
        string lastName
    }
    COVERPHOTO {
        int id
        int idBook
        string url
    }
```

**Naming warnings:** the partner's "Users" are login accounts with a username and password, not readers or buyers. Don't use them to link your readers to sales.

## 4. Design impacts

- **D1. Passwords in responses.** `GET /api/v1/Users` returns `User.password`. Why: it signals weak security at the partner. What to do: never call Users; have security review the partner.
- **D2. Every text field can be empty, and covers may be missing or several.** No schema has a `required` list. `title`, `description`, `excerpt`, `firstName`, `lastName`, and `url` are `nullable`. Covers come as a list per book. Why: users may see blank books. What to do: C3, and question 8.
- **D3. One author per book.** `Author.idBook` is a single number. Why: co-authored books show wrongly, and author pages would duplicate people. What to do: question 8; names only, no author pages, in C1.
- **D4. No paging, filters, change detection, or limits.** The list calls return everything at once, with no **pagination** (getting a long list in pages), no "changed since" filter, and no **rate limit** (maximum calls allowed) documented. Why: a large catalog may be slow, and live calls from many readers could be refused. What to do: C2, full daily reload, question 4.

## 5. Product impact

- New screens: a partner catalog list and a book page (title, cover, authors, description, excerpt, page count, publish date).
- States: loading; success; empty (no books, or a sync failed: show yesterday's copy); missing data (C3); not available (a book the partner deleted).
- Display duties: showing the partner's description, excerpt, and covers may need permission and attribution (question 9).
- Users leave your app to buy (B2), and you lose sight of the sale (B3).

## 6. When things go wrong

No error codes are documented: every operation lists only `200 Success` (B5). The standard cases below are questions for the partner, not facts.

**Undocumented cases:** a book id that doesn't exist, a broken cover url, a timeout or server failure during the update, a very large response, too many calls, and authentication failures.

Share this with the people who'll build and test it, such as design, engineering, and QA. They will help you complete it.

## 7. Questions for the partner

**Technical**

1. Is FakeRESTApi.Web V1 your real API? What are the production and test addresses? (B1)
2. How do we authenticate, and who is allowed to create, change, or delete catalog data? (B4)
3. Which error codes can each call return, including not found and server errors? (B5)
4. How many books are there, what are the rate limits, and can you add paging and a "changed since" filter? (D4)
5. Why does the Users list return passwords, and will that change? (D1)

**Business**

6. Where do we get each book's price, currency, availability, and buy link? (B2)
7. How will purchases by our users be tracked and reported: tracked links, codes, or reports, and how often? (B3, C4)
8. Can a book have several authors, and which cover is the main one? (D3, D2)

**Legal**

9. May we show descriptions, excerpts, and covers in our app, and with what attribution? (section 5)
10. What's the commission base (VAT, returns, cancellations), payment schedule, and audit right? (C4)

## 8. Rollout and metrics

- Approach: pilot with a small group of readers, then everyone. Read-only, so low risk.
- Rollback triggers (examples to agree): the daily update fails 2 days in a row; more than an agreed share of books shows blanks; any wrong price, once prices exist.
- Tell before launch: support, and the partner.
- Track from day one: catalog opens, book page views, buy taps, by reader and book. Purchases and commission must come from the partner (B3).
- Alerts: daily update failed; book count drops to zero or falls sharply; buy taps with zero reported sales for an agreed period.
- Targets: €1,152 a month from section 2, otherwise **Target to agree**.

---

## Appendix A. Full data mapping

No field in any schema is marked required (no `required` lists).

| Direction | Field | Documented as required? | Can be empty? | Do we have it, or what do we do with it? | Validation |
|---|---|---|---|---|---|
| We receive | `Book.id` | No | No | Store, link authors and covers | int32 |
| We receive | `Book.title` | No | Yes | Show; if empty, per C3 | None documented |
| We receive | `Book.description` | No | Yes | Show; if empty, hide the section | None documented |
| We receive | `Book.pageCount` | No | No | Show; hide if 0 (proposal) | int32 |
| We receive | `Book.excerpt` | No | Yes | Show as preview if allowed (question 9); else hide | None documented |
| We receive | `Book.publishDate` | No | No | Show as date only | date-time, time zone not stated |
| We receive | `Author.id` | No | No | Store | int32 |
| We receive | `Author.idBook` | No | No | Link to book (D3) | int32 |
| We receive | `Author.firstName`, `lastName` | No | Yes | Show; if both empty, hide the author line | None documented |
| We receive | `CoverPhoto.id` | No | No | Store | int32 |
| We receive | `CoverPhoto.idBook` | No | No | Link to book | int32 |
| We receive | `CoverPhoto.url` | No | Yes | Show image; if empty or broken, per C3 | uri |
| We receive | Price, currency | Not in schema | — | Needed for buying (B2) | — |
| We receive | Buy link | Not in schema | — | Needed for buying (B2) | — |
| We receive | Availability | Not in schema | — | Needed to avoid dead buy buttons (B2) | — |
| We receive | Order or referral id | Not in schema | — | Needed for commission (B3) | — |

## Appendix B. Documentation hygiene

One partner request covers all of these: "Send a complete definition file with descriptions, examples, servers, and security."

- No operation or field has a description or example.
- Responses advertise `text/plain; v=1.0` alongside JSON for the same object schemas.
- `POST /api/v1/Books`, `PUT /api/v1/Books/{id}`, `POST /api/v1/Users`, `GET` and `PUT /api/v1/Users/{id}`, and every `DELETE` document no response content.
- Path names repeat themselves: `/api/v1/Authors/authors/books/{idBook}`, `/api/v1/CoverPhotos/books/covers/{idBook}`.
- `publishDate` and `Activity.dueDate` are `date-time` with no stated time zone.
- The `info` block has no date, contact, or terms.
- Activities (title, dueDate, completed) has no link to books, so its purpose is unclear.

## Appendix C. Remaining partner questions

1. How are versions changed, and what's your deprecation notice period? (only `v1` in paths and `v=1.0` in media types)
2. What time zone is `publishDate` in?
3. Are cover urls on `https`, and may we cache or copy the images?
4. Is there a test environment with sample data, and a ready-made collection of example calls?
5. What uptime do you commit to for the catalog?

## Appendix D. Test calls

These wait for a server address (B1). Then use the test environment only, with made-up data, never real customer data. In a tool like Postman, import the definition file.

| Test | What to check |
|---|---|
| `GET /api/v1/Books` | Returns the fields in the `Book` schema; count books and time the call |
| `GET /api/v1/Books/{id}` with an id that doesn't exist | Which error code comes back (B5) |
| `GET /api/v1/Authors` | How many authors share a name across books (D3) |
| `GET /api/v1/CoverPhotos/books/covers/{idBook}` for a few books | How many covers per book, and whether urls open (D2) |
| `GET /api/v1/Books` twice, a day apart | Whether data changes, and how (D4) |

## To confirm

1. What exists today: do readers already buy books through you or another partner, or is this new? (section 2)
2. Who else is involved: do you have engineering, design, legal, and finance people for C1 to C4?
3. Do you have a server that can store a daily copy (C2)?
4. Is there a signed agreement or launch date already?
5. Do your 5% and 4% guesses come from data, and does one buyer mean one book?
