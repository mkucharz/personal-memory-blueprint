# personal-memory-blueprint

Emergent Memory blueprint for a personal AI agent's knowledge graph — the
agent's long-term memory about the user's life, built so that no deadline is
missed and the facts behind each one are one search away.

It installs **fifteen schema packs** — one core pack and fourteen area packs — and
**seven agents**, three of which work Task, OpenQuestion and PurchaseIdea cards on the Memory board.

```bash
memory blueprints install https://github.com/mkucharz/personal-memory-blueprint
```

Or in the web UI: **Blueprints → Import from GitHub**, paste the same URL.

> Upgrading an existing project from v3.x or v4.x: follow
> [MIGRATION.md](MIGRATION.md). v5 requires Memory CLI/server **0.117.0** or
> newer; it changes existing type definitions and moves their data, so a
> plain reinstall without the migration step is not enough.

## Layout

```
project.yaml              blueprint identity + the project description
schemas/
  personal-memory.yaml    core pack — shared types every area links to
  pm-companies.yaml       LegalEntity, Contract
  pm-money.yaml           Account, Invoice
  pm-assets.yaml          Vehicle, Property, InsurancePolicy, Domain, Server
  pm-legal.yaml           LegalCase
  pm-knowledge.yaml       Guide
  pm-travel.yaml          IdentityDocument, Trip, Booking, Claim
  pm-documents.yaml       Document (document registry)
  pm-belongings.yaml      Item (belongings registry)
  pm-review.yaml          OpenQuestion (questions for the user)
  pm-loans.yaml           Loan (mortgages and other debts)
  pm-maintenance.yaml     ServiceRecord (inspections, services, repairs)
  pm-home.yaml            UtilityService (electricity, water, internet, ... at a property)
  pm-shopping.yaml        PurchaseIdea, ProductOption, Preference, Purchase (buying process + order register)
  pm-media.yaml           Game (owned, claimed or wished-for games; who plays them)
agents/
  memory-extractor.yaml     builds and maintains the graph
  obligations-watcher.yaml  daily: upcoming obligations → tasks, roll forward when done
  daily-briefing.yaml       read-only morning briefing
  personal-kb-agent.yaml    saves and recalls on request
  kb-task-worker.yaml       board worker: prepares Tasks moved to `ready`
  question-researcher.yaml  board worker: researches OpenQuestions moved to `ready`
  purchase-advisor.yaml     board worker: compares the options of PurchaseIdeas moved to `ready`
Taskfile.yml              the local authoring loop (validate / inspect / install)
MIGRATION.md              moving a v3.x/v4.x project (and personal-kb data) to v5
examples/dev-seed/        fictional demo graph — NOT part of the blueprint
```

## Pack rules

These keep the packs installable together without type-merge conflicts
([emergent.memory#293](https://github.com/emergent-company/emergent.memory/issues/293),
[#295](https://github.com/emergent-company/emergent.memory/issues/295)):

1. **Every object type is declared in exactly one pack.** Area packs link to
   core types by name (`sourceType: Person`) and never redeclare them. The CLI
   validator (0.117.0+) accepts links to types owned by another pack in the same
   blueprint.
2. **A link name declared in several packs carries identical `properties` in
   each.** The server keeps one property schema per link name, so differing
   definitions would be picked arbitrarily. `owns`, `related_to`, `party_to`,
   `has_obligation`, `sourced_from`, `held_with`, `used_by`, `located_at`,
   `involves_person`, `issued_by` and `has_transaction` are shared this way.
   Within one pack a link name is declared once (list several `sourceTypes`
   instead of repeating the name).
3. **Due dates live on `Obligation`.** Other types link to their obligations
   with `has_obligation` instead of carrying their own due-date fields.
4. **No secrets.** No passwords, keys, tokens, or full card or account
   numbers — `Account.number_hint` holds at most the last four digits;
   `Server` is an inventory only. Identity document numbers are optional and
   stored only when the user wants them.
5. **Catalog parents.** 37 of the 39 blueprint types declare a Memory catalog
   `parent:` (everything except `Invoice` and `FinancialTransaction`, which
   stay root because they have no compatible catalog display `name`). The
   server projects the needed catalog ancestors automatically on install; do
   not install the full catalog pack alongside the blueprint — names such as
   `Person`, `Organization`, `Project`, `Event`, `Place`, `Vehicle`,
   `InsurancePolicy`, `Invoice`, `Trip` and `Claim` overlap.

## Typed pages (`ui.view`)

Every object type declares how its own page is laid out, next to the data type
itself — there is no per-project page configuration and no separate registry.
The block sits in the `ui` object that already carries the type's icon and
colour:

```yaml
ui:
  icon: "home"                    # a name from the Memory icon catalog
  color: "#A16207"
  view:
    inline: [property_kind, tenure]   # how a Property looks as a neighbour row
    sections:
      - title: Insurance
        relation: insures             # a relationship type this blueprint declares
        dir: in                       # in | out | both
      - title: Obligations
        relation: has_obligation
        dir: out
        limit: 5
```

- `inline` is the depth-1 preview shown when this type appears on another
  object's page.
- `sections` are the relationship groups on this type's own page, in reading
  order. `dir` is from this type's side: `out` = edges leaving it, `in` = edges
  arriving at it.
- A section that outgrows its `limit` collapses behind a "Show N more" control
  that also works without JavaScript; "Show all" stops at 200 rows and links to
  a filtered browse when there are more.
- Relations the view does not name still appear in a trailing "More
  connections" group, so adopting a view never hides an edge. That is why
  `sourced_from` is deliberately not claimed anywhere: provenance edges stay
  reachable without crowding the useful ones.
- Every `relation` must be declared by an installed pack; `task
  validate:strict` fails when one is not.

Icons are **names from the closed Memory icon catalog**, not emoji: the web UI
compiles a fixed set of glyphs, so a name outside it renders as a generic box
and an emoji renders as literal text. Every type here uses a catalog name (or a
`tabler--` name where the broader icon family fits).

## Object types

### Core — `personal-memory` 5.0.0

| Type | Description |
|---|---|
| `Person` | A person in the user's life; `is_self` marks the user, `relationship` is an enum |
| `Organization` | An outside organisation: bank, insurer, vendor, court, office, firm (**new**) |
| `Obligation` | Anything with a due date: filing, payment, renewal, expiry, subscription (**new**) |
| `Task` | A to-do item or action to complete |
| `Project` | A collection of related tasks and goals |
| `Event` | Something that happened or is planned; also calendar synced |
| `FinancialTransaction` | A bank or budget transaction |
| `Contact` | A raw address-book contact (Apple Contacts, Gmail) |
| `Place` | A physical location, city, venue, or address |
| `Note` | A free-form note, idea, captured memory, or imported email |
| `File` | A supporting document or attachment |
| `Fact` | A standalone durable fact |
| `Habit` | A recurring behaviour the user is tracking |

### Areas

| Pack | Types | Purpose |
|---|---|---|
| `pm-companies` 2.0.0 | `LegalEntity`, `Contract` | Companies the user owns or runs (JDG, sp. z o.o., AS) and their agreements |
| `pm-money` 2.0.0 | `Account`, `Invoice` | Bank, fintech, tax/ZUS payment, and online service accounts; invoices issued and received |
| `pm-assets` 2.0.0 | `Vehicle`, `Property`, `InsurancePolicy`, `Domain`, `Server` | Things that must stay legal, insured, and renewed |
| `pm-legal` 2.0.0 | `LegalCase` | Court and administrative cases |
| `pm-knowledge` 2.0.0 | `Guide` | Maintained how-tos, checklists, calendars, profiles |
| `pm-travel` 2.0.0 | `IdentityDocument`, `Trip`, `Booking`, `Claim` | Document expiries, journeys and reservations, complaints and compensation claims |
| `pm-documents` 2.0.0 | `Document` | Registry of important documents: kind, date, whether the paper original is held and where, best digital copy (Drive account / folder, email); `concerns`, `issued_by`, `party_to_document`, `has_copy`, `supersedes`. Also the map for Drive and email cleanup |
| `pm-review` 2.0.0 | `OpenQuestion` | The KB's own to-do list: questions agents could not answer from sources (which vehicle, still owned?, signed?). Linked with `asks_about`; closed with the user's answer after the linked records are updated. The daily briefing shows the top 3 |
| `pm-loans` 2.0.0 | `Loan` | Mortgages and other debts: agreement number, `principal_amount`, `loan_type`, indexation (e.g. CHF), status incl. annulled / in dispute; `lent_by`, `borrowed_by` (role), `secured_by` a property, `disputed_in` a court case |
| `pm-maintenance` 2.0.0 | `ServiceRecord` | Service history: technical inspections, heat-pump and boiler inspections (warranty conditions), repairs; `service_of` a vehicle, property, item or server, `serviced_by`, next due date as an Obligation |
| `pm-home` 2.0.0 | `UtilityService` | Supply contracts at a property (electricity, water, waste, gas, internet, mobile): supplier, customer/meter numbers, contract holder and whether it must be transferred, billing cycle, last meter reading; `supplied_by`, `serves`, `held_by`, `billed_through` |
| `pm-shopping` 2.0.0 | `PurchaseIdea`, `ProductOption`, `Preference`, `Purchase` | The buying process: a need (board card: idea → ready → review → waiting_for_deal / decided → bought), the products compared for it (price + date checked, pros/cons, value and fit scores, compatibility with owned Items), and the user's buying rules, one per record with strength and source; `option_for`, `must_work_with`, `compatible_with`, `applies_preference`, `resulted_in`. **Purchase** is the register of every online order — consumables, clothing and food delivery included (`purchase_of` → Items) |
| `pm-media` 2.0.0 | `Game` | Games owned, claimed with a subscription, or wished for — platforms and genres (arrays), content rating, how acquired, order number, who plays it (shared console) and the user's own interest; `played_on`, `played_by`, `addon_of`, `claimed_via` |
| `pm-belongings` 2.0.0 | `Item` | Registry of belongings: hardware, tools, appliances, gear; owner (person or company for business assets), `kept_at` a property or vehicle, serials, purchase and warranty data, `lent_to`, `documented_by` a Document |

## Key links

| Link | From → To | Meaning |
|---|---|---|
| `has_obligation` | any subject → Obligation | The deadline belongs to this person, company, contract, account, asset, policy, or case |
| `payable_to` | Obligation → Organization | Who is paid / filed with / provides it |
| `paid_from` | Obligation → Account | Which account pays it |
| `triggered_task` | Obligation, Event, Note → Task | Task created for an occurrence; done task = obligation done |
| `owns` | Person, LegalEntity → anything owned | Ownership, with `share_percent` / `holder_role` |
| `board_role_in` | Person → LegalEntity | Formal role (board chair, director), `sole_signing` |
| `serviced_by` | LegalEntity → Organization, Person | Accountant, bank, law firm for a company |
| `party_to` | Person, LegalEntity, Organization → Contract, LegalCase | Party with `role` |
| `held_with` | Account, Domain, Server → Organization | Provider / registrar / host |
| `insures` / `issued_by` / `brokered_by` | InsurancePolicy → asset / insurer / agent | Insurance structure |
| `issued_by` / `billed_to` | Invoice → LegalEntity, Organization, Person | Seller and buyer of an invoice |
| `under_contract` / `settles` | Invoice → Contract / Obligation | The agreement billed under; the invoicing duty it fulfils |
| `holds` | Person → IdentityDocument | Whose document it is |
| `part_of_trip` / `booked_with` | Booking → Trip / Organization | Trip structure and provider |
| `claim_against` / `claim_for` | Claim → Organization / Booking, Trip, InsurancePolicy, Account | Who a claim is against and what it is about |
| `sourced_from` | anything → Note, File | Provenance (imported email, scan) |

The full list, with descriptions, is in each pack file.

## Agents

| Agent | Trigger | Description |
|---|---|---|
| `memory-extractor` | manual | Extracts structured objects from emails, events, and conversations; sets stable `key`s; never stores secrets |
| `obligations-watcher` | daily 05:00 (server time) | Creates one Task per upcoming Obligation occurrence; rolls the Obligation forward when that Task is done; reports gaps |
| `daily-briefing` | manual | Read-only briefing: events, deadlines in the next 14 days, tasks, people, finance, habits, notes |
| `personal-kb-agent` | chat | Saves and recalls on request (`visibility: external`) |
| `kb-task-worker` | board: Task → `ready` | Prepares the knowledge part of a Task (facts, drafts, checklist) as a `Note` deliverable; moves it to `review`, or blocks it (badge) with what is missing |
| `question-researcher` | board: OpenQuestion → `ready` | Looks for the answer in the KB and its documents; writes `proposed_answer` and `proposed_updates`; moves it to `review` (approve → `answered`), or blocks it (badge) with what would answer it |
| `purchase-advisor` | board: PurchaseIdea → `ready` | Checks each ProductOption against the user's active Preferences and owned Items, scores value and fit, writes a comparison Note and the recommendation; moves it to `review` (approve → `decided`), or blocks it when options or fresh prices are missing (web research happens in a Claude session) |

No agent pins a model: each inherits the project's default model at run time.

## Board

`Task` and `OpenQuestion` are board types (`boardEnabled` with their own `allowedStatuses`), so both appear as swimlanes on the Memory board.

| Type | Statuses (lane order) |
|---|---|
| `Task` | `pending` (your backlog) · `ready` (hand to `kb-task-worker`) · `in_progress` · `waiting` (on someone else) · `review` · `revision` · `blocked` · `done` · `cancelled` |
| `OpenQuestion` | `open` (for you) · `ready` (hand to `question-researcher`) · `in_progress` · `review` · `revision` · `blocked` · `answered` · `dropped` |
| `PurchaseIdea` | `idea` (for you) · `ready` (hand to `purchase-advisor`) · `in_progress` · `review` · `revision` · `blocked` · `waiting_for_deal` · `decided` · `bought` · `dropped` |

- **Working a card yourself:** drag it between your own statuses.
- **Handing a card to an agent:** drag it to `ready`. The worker runs on it, and the card stays in `ready` while it works. The run then either:
  - calls `work_complete`, which moves the card to `review`. Approve it (→ `done` / `answered`) or request changes (→ `revision`, which starts a rework run); or
  - calls `work_block`, which puts a **blocked badge** on the card in its current lane, with the reason. Blocking doesn't change the status, and a blocked card is never picked up again until you clear it. Add what was missing (a document, an answer in `context`), then use **Retry/Unblock** on the card. Or drag it to your own lane (`pending` / `open`) and work it yourself.
- **`blocked` as a lane:** it is for your own use, e.g. a task stuck on someone else.
- **What agents can't do:** the platform owns board status, so agents can't set it. They may set it only through the work tools, on the item they were woken for. Cards created by the obligations-watcher or the extractor therefore start without a status, in the **Unknown** lane, until you triage them ([emergent.memory#422](https://github.com/emergent-company/emergent.memory/issues/422)).
- **Approved answers:** after approving a researched question, ask `personal-kb-agent` to apply answered questions. It writes each question's `proposed_updates` to the linked records and sets `applied_on`.

## Keys

Agents give every object a stable lower-case slug `key` and search by it
before creating, so re-runs update instead of duplicating:
`self`, `first-last`, `org-<name>`, `le-<country>-<name>`, `acct-<provider>-<qualifier>`,
`obl-<subject>-<what>`, `veh-<plate>`, `pol-<insurer>-<subject>`, `dom-<fqdn>`,
`srv-<hostname>`, `case-<case number>`, `guide-<slug>`, `task-<slug>`,
`inv-<seller>-<number>`, `iddoc-<holder>-<kind>`, `trip-<yyyy-mm>-<destination>`,
`booking-<provider>-<reference>`, `claim-<counterparty>-<reference>`.

## Authoring — the local loop

`memory` is the [Memory CLI](https://github.com/emergent-company/emergent.memory)
(**0.117.0+**). Everything below is offline except `install` / `upgrade`.

```bash
task validate          # packs, agents, types, relationship properties, migrations
task validate:strict   # same, with warnings promoted to failures (CI gate)
task inspect           # what would be installed
task dry-run PROJECT=<project>
task install PROJECT=<project>          # first install into an empty project
```

`task upgrade` re-applies the blueprint. On Memory 0.117.0+ a pack version
bump refreshes the definitions owned by that pack and registers new types; the
pack's `migrations` block is the contract for moving existing objects. v5 has
breaking property renames and two array conversions, so follow
[MIGRATION.md](MIGRATION.md) rather than relying on `task upgrade` alone.

If an older server leaves the registry showing a previous definition, or you
only need to refresh one pack, uninstalling that pack's assignment and
re-running the install is the fallback; objects of its existing types are
kept:

```bash
memory schemas installed --project <project>            # find the pack's assignment ID
memory schemas uninstall <assignment-id> --project <project>
task upgrade PROJECT=<project>
```

### Property types

Memory 0.117.0+ recognises the canonical scalar types (`url`, `email`,
`phone`, `country`, `currency`, `time`, ...). Currency fields use
`type: currency`; other semantic strings use `type: string` with a `format`.
The server validates and normalises both on write:

| Declared as | Used for | Stored as |
|---|---|---|
| `currency` | currencies | ISO 4217 code |
| `string` + `format: email` | emails, login emails | lower-case address |
| `string` + `format: phone` | phones | as typed (7–15 digits) |
| `string` + `format: country` | countries | ISO 3166-1 two-letter code |
| `string` + `format: time` | `Habit.target_time` | `HH:MM` |
| `date` | birthdays, due dates, start/end dates | RFC 3339 |
| `url` | links, websites | absolute http(s) URL |
| `array` | tags, keywords, platforms, genres | real array |
| `number`/`integer` + bounds | shares, mileage, lead times | bounded on write |

`enum` on a string property documents the allowed values and drives UI pickers.

## Data sources

| Source | Types written |
|---|---|
| Gmail (via `memory-extractor`) | `Note` (email), `Organization`, `Account`, `Obligation`, `Person`, `Task`, `LegalCase` |
| Google Calendar | `Event` (with `involves_person` edges) |
| Apple Contacts + Reminders | `Contact`, `Task` |
| Google Places | `Place` |
| Actual Budget / Enable Banking | `FinancialTransaction` |
| inFakt | `Obligation` (tax and ZUS), `Account`, `Organization` |
