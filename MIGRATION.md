# Migrating to v5.0.0

v5.0.0 aligns the blueprint with Memory's built-in schema.org catalog and
replaces the v4 property spelling where the catalog uses a different name. It
keeps all 39 blueprint types (no type renames or deletions) and adds catalog
parents to 37 of them; `Invoice` and `FinancialTransaction` stay root because
the catalog has no compatible display `name`.

v5 also carries the v4.1 presentation changes: every type has a `ui.view` block
and a `ui.icon` name from the Memory icon catalog, and long-form text fields use
`format: markdown`. Those are presentation-only and need no separate migration.

The breaking changes are:

- **17 currency properties** moved from `type: string, format: currency` to
  `type: currency`. Values are unchanged ISO 4217 codes; older servers/CLIs
  that do not know `type: currency` must be upgraded first.
- **Property renames** on existing objects (listed below).
- **`Game.platform` and `Game.genre` are arrays.** The rename hints can move
  `genres → genre`, but they do not split a string into an array; convert
  these values before running the migration (step 2).
- **`Loan.loan_type`** now accepts the catalog values `personal`, `auto` and
  `line_of_credit` in addition to the existing blueprint values. Values are
  not rewritten automatically; mapping `consumer → personal`, `car → auto` or
  `overdraft → line_of_credit` is optional and done by hand.
- **Catalog parents** are projected by Memory 0.117.0+ on install. Do not
  install the full catalog alongside the blueprint: ten blueprint types share
  a name with catalog types (`Person`, `Organization`, `Project`, `Event`,
  `Place`, `Vehicle`, `InsurancePolicy`, `Invoice`, `Trip`, `Claim`).

## 1. Prerequisites and backup

- Memory CLI **and** server **0.117.0 or newer** (`memory --version`).
- Work on a graph branch (`graph-branch-create`, e.g. `migration/v5`) and
  review before merging.
- Back up the project and record the installed packs:

```bash
memory blueprints dump ./backup-$(date +%F) --project <project>
memory schemas installed --project <project> --output json > ./backup-$(date +%F)/schemas.json
```

## 2. Present the data for the migration

### Game arrays (required for clean coercion)

The migration hints rename keys, but they do not turn a scalar into an array.
`Game.platform` and `Game.genres` change from strings to arrays, so prepare
them while the project is still on the v4 schema:

- Clear `platform` on every `Game` object (set it to null or remove it). The
  v4 `platform` enum rejects a JSON-array string, so it cannot be staged in
  place. Keep the original values from the backup in step 1.
- Either convert `genres` to a JSON-array string (v4 accepts it because
  `genres` is an unconstrained string):

  ```text
  genres: "RPG, roguelike"  →  genres: '["RPG","roguelike"]'
  ```

  or clear `genres` too and restore it after the migration.

Either entity UI or API updates work. The v5 migration then renames
`genres → genre`, and the property validator parses that JSON-array string
into a real array. A bare scalar such as `"ps5"` or a comma-separated list
cannot be coerced and leaves those objects failed/blocked.

After the v5 migration completes, restore every cleared field under v5 as a
real array, for example `platform: ["ps4","ps5"]` and (if you cleared it)
`genre: ["RPG","roguelike"]`. Use `[]` when a list is empty. If you have no
`Game` objects, skip this section.

### Property renames applied by the migration hints

| Pack | Renames |
|---|---|
| `personal-memory` | `Organization.website → url`; `Obligation.title → name`; `Task.title → name`; `Contact.display_name → name`; `Place.website → url`; `Note.title → headline`; `Note.content → text`; `Note.tags → keywords`; `File.mime_type → file_format`; `Fact.statement → text` |
| `pm-companies` | `LegalEntity.founded_on → founding_date`; `Contract.title → name` |
| `pm-assets` | `Vehicle.make → brand_name` |
| `pm-belongings` | `Item.brand → brand_name` |
| `pm-knowledge` | `Guide.title → headline` (`Guide.content` is unchanged) |
| `pm-travel` | `Booking.reference → reservation_id`; `Booking.status → reservation_status` |
| `pm-documents` | `Document.summary → description` |
| `pm-review` | `OpenQuestion.question → name` |
| `pm-loans` | `Loan.loan_kind → loan_type`; `Loan.principal → principal_amount` |
| `pm-maintenance` | `ServiceRecord.title → name` (`service_kind` is unchanged) |
| `pm-home` | `UtilityService.service_kind → service_type` |
| `pm-shopping` | `PurchaseIdea.title → name`; `ProductOption.currency → price_currency`; `ProductOption.product_url → url`; `Preference.statement → name`; `Purchase.order_ref → order_number`; `Purchase.ordered_on → order_date`; `Purchase.total → total_amount`; `Purchase.status → order_status` |
| `pm-media` | `Game.title → name`; `Game.genres → genre`; `Game.age_rating → content_rating` |
| `pm-money`, `pm-legal` | no property renames (currency fields only) |

Other names that stay as they are: `Item.order_ref`, `Game.order_ref`,
`Claim.reference`, `Person.display_name`, `Contact.first_name` and
`Contact.last_name`. Existing `migrations.type_renames` from v2.x
(`Memo → Note`, `CalendarEvent → Event`) remain in the core pack.

## 3. Upgrade the blueprint and run the migration

```bash
task validate:strict
task upgrade PROJECT=<project>
```

The migrated packs carry `migrations.from_version` hints (`personal-memory`
from `4.2.0`, area packs from their v4 versions). On a server/CLI pair that
resolves the old pack version, the upgrade enqueues the per-pack migration: it
renames type/property keys in SQL and then walks affected objects to rename,
coerce and stamp their properties. Follow any returned job with:

```bash
memory schemas migrate job --job-id <job-id> --wait --project <project>
```

If the automatic job is blocked or was not enqueued (for example a local CLI
upgrade that updates the pack row in place), run the migration for each pack
explicitly using its old and new schema IDs:

```bash
memory schemas migrate preview --from <old-schema-id> --to <new-schema-id> --project <project>
memory schemas migrate execute --from <old-schema-id> --to <new-schema-id> --project <project>
```

If the old pack row is no longer available, use the System B rename CLI and
re-save the affected objects (the JSON-array string on `Game.platform` and
`Game.genre` becomes an array when re-saved under v5):

```bash
memory schemas migrate --project <project> \
  --rename-property Organization.website:Organization.url \
  --rename-property Obligation.title:Obligation.name \
  --rename-property Task.title:Task.name \
  --rename-property Contact.display_name:Contact.name \
  --rename-property Place.website:Place.url \
  --rename-property Note.title:Note.headline \
  --rename-property Note.content:Note.text \
  --rename-property Note.tags:Note.keywords \
  --rename-property File.mime_type:File.file_format \
  --rename-property Fact.statement:Fact.text \
  --rename-property LegalEntity.founded_on:LegalEntity.founding_date \
  --rename-property Contract.title:Contract.name \
  --rename-property Vehicle.make:Vehicle.brand_name \
  --rename-property Item.brand:Item.brand_name \
  --rename-property Guide.title:Guide.headline \
  --rename-property Booking.reference:Booking.reservation_id \
  --rename-property Booking.status:Booking.reservation_status \
  --rename-property Document.summary:Document.description \
  --rename-property OpenQuestion.question:OpenQuestion.name \
  --rename-property Loan.loan_kind:Loan.loan_type \
  --rename-property Loan.principal:Loan.principal_amount \
  --rename-property ServiceRecord.title:ServiceRecord.name \
  --rename-property UtilityService.service_kind:UtilityService.service_type \
  --rename-property PurchaseIdea.title:PurchaseIdea.name \
  --rename-property ProductOption.currency:ProductOption.price_currency \
  --rename-property ProductOption.product_url:ProductOption.url \
  --rename-property Preference.statement:Preference.name \
  --rename-property Purchase.order_ref:Purchase.order_number \
  --rename-property Purchase.ordered_on:Purchase.order_date \
  --rename-property Purchase.total:Purchase.total_amount \
  --rename-property Purchase.status:Purchase.order_status \
  --rename-property Game.title:Game.name \
  --rename-property Game.genres:Game.genre \
  --rename-property Game.age_rating:Game.content_rating
```

## 4. Verify and merge

- `memory schemas compiled-types --verbose --project <project>` lists all 39
  blueprint types once, with their catalog parents; the catalog loan kinds
  (`MortgageLoan`, `ConsumerLoan`, `AutoLoan`, `StudentLoan`, `BusinessLoan`,
  `LineOfCredit`) are available under `LoanOrCredit` when the server's catalog
  includes the companion batch.
- `memory schemas validate --project <project>` reports no stale objects.
- Spot-check renamed properties on existing objects, especially `Note`,
  `Purchase`, `Booking`, `Loan` and `Game`.
- Optionally normalise `Loan.loan_type` legacy values (`consumer → personal`,
  `car → auto`, `overdraft → line_of_credit`) with entity updates.
- Every active `Obligation` has `next_due`; run `obligations-watcher` once by
  hand and check the tasks it creates.
- Merge the graph branch.

---

# Migrating from v3.x / personal-kb (v3 → v4 → v5)

A v3.x project (and/or the older `personal-kb` pack) first goes through the
v4 procedure below, then through the v5 procedure above. Do not run
`memory blueprints install … --upgrade` as a substitute for the migration:
existing objects still carry old type names and property keys until they are
moved.

## 0. Prerequisites

- Memory CLI **0.117.0** or newer (`memory --version`).
- If your CLI config pins a project and project token, run the commands below
  with `--config` pointing at a config for the target project, or pass
  `--project` and make sure no other project's token is active.

## 1. Back up

```bash
memory blueprints dump ./backup-$(date +%F) --project <project>
memory schemas installed --project <project> > ./backup-$(date +%F)/schemas.txt
```

## 2. Uninstall the superseded packs

List what is installed, then remove every `personal-kb` and old
`personal-memory` pack version (keep unrelated packs such as `meetings`):

```bash
memory schemas installed --project <project>
memory schemas uninstall <assignment-id> --project <project>   # repeat per old pack
```

Check that no registry row still claims the core type names (`Person`,
`Event`, `Note`, `Task`, …) for an old pack. A pack from another blueprint
that also defines one of these names (e.g. `meetings` defines `Person`) will
keep it; that is acceptable, but note it (see step 5).

## 3. Install v5 fresh

```bash
task validate:strict
task dry-run PROJECT=<project>
task install PROJECT=<project>
```

Then confirm the registry, not only the compiled view, carries the v5
definitions:

```bash
memory schemas compiled-types --verbose --project <project>
# and spot-check GET /api/schema-registry/projects/<project>/types/Person
```

## 4. Re-type the data (on a graph branch)

Do this on a branch (`graph-branch-create`, e.g. `migration/v5`), review the
diff, then merge. Same-name types (`Account`, `Guide`, `Person`, `Project`,
`Event`, `Note`) need no rename — only their properties are reshaped as
described above. Types that split or change name are moved object by object
(create the new object with the same `key`, re-point its edges, delete the old
one):

| Old (v3 / personal-kb) | New | Rule |
|---|---|---|
| `Asset` with category `Vehicle` | `Vehicle` | plate, brand/model from name/details |
| `Asset` with category `Server` | `Server` | hostname, IPs, role; drop any key or credential mention |
| `Asset` that is an institution (school, office) | `Organization` | `org_kind` from context |
| `Account` with category `Domain Registration` | `Domain` | `name` = FQDN; renewal → `Obligation` |
| `Account` with category `Insurance` | `InsurancePolicy` | insurer → `Organization` via `issued_by`; renewal → `Obligation` |
| `Account` for a tax/ZUS payment | `Account` (`account_kind` tax_payment / social_insurance) | the payment deadline → `Obligation` |
| `Account` describing a business partner | `Organization` (+ `Contract` if an agreement exists) | |
| `Project` describing a company | `LegalEntity` | tax/registration numbers, `status`, `closed_on` |
| `Event` describing a recurring payment, filing, or renewal | `Obligation` | `recurrence`, `next_due`, `auto_pay`; delete the Event |
| `Document` describing a court case | `LegalCase` | `case_number` from the name |
| other `Document` | `File` | |
| `Email` | `Note` (`source: email`) | keep `mentions` / `sourced_from` edges |
| `Guide` with empty properties | `Guide` | fill `content` from the source document, or mark for review |

Also in this step:

- Give every object a `key` following the conventions in the README.
- Merge duplicates (same person / organisation / account recorded twice):
  keep the richer object, move edges, delete the other.
- Set `Person.is_self` on the user and `relationship` where known.
- Close what has ended (`Account.status=closed`, `LegalEntity.status=deregistered`)
  instead of deleting it.
- Re-point existing edges whose names the blueprint declares (`owns`, `works_on`,
  `manages`, `advises`, `related_to`, `mentions`, `sourced_from`, `used_by`,
  `documented_in`, `insures`); rename `uses` (Project → Account) to the
  reverse `used_by`, and `sources_from` to `sourced_from`.
- Then run the v5 migration above so the objects move to the v5 property names
  (`Note.title → headline`, `Note.content → text`, `Purchase.order_ref →
  order_number`, etc.).

## 5. Verify and merge

- `memory schemas compiled-types --verbose`: every type listed once and not
  shadowed (or shadowed only by a pack you chose to keep, e.g. `meetings` →
  `Person`).
- No objects left on the retired types (`Asset`, `Email`, `Document`).
- Every `Obligation` with status=active has `next_due`.
- Run `obligations-watcher` once by hand and check the tasks it creates.
- Merge the branch.
