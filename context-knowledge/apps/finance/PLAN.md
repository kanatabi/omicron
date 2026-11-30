---
tags: [finance, plan, milestones]
updated: 2026-11-29
status: approved
---

# Finance & Budgeting — Implementation Plan

> Companion documents: [PRD](PRD.md) · [ADR](../../decisions/finance-app.md) · [Tech Spec](TECH_SPEC.md)

## Assumptions

- No new service/database; finance is a cms-plane module in lumen with tables in
  the env DB.
- Identity is the admin door; member names and invite search use the existing
  identity token.
- IDR-only MVP; currency fields are in the schema. Barcode, FX, offline and a
  native app are later.
- The API is versioned and DTO-based; the UI is portal-native.
- Migrations are new files only. `0014`/`0018` are frozen.

## Milestone execution protocol (owner ruling 2026-11-29)

Applies to **every** milestone, without exception.

1. **Sync `main` first.** For each repo the milestone touches (lumen, mellon,
   vortex; root docs/pins separately): fetch and fast-forward local `main` to
   `origin/main`. Never start from a stale base.
2. **Branch from latest `main`, per repo.** Name it `feat/finance-mN` (e.g.
   `feat/finance-m1` in lumen and mellon). One branch per touched repo, never a
   shared/stacked branch across milestones.
3. **Implement only that milestone.** Run its gates: Go unit/integration for
   lumen, `check`/`test:unit`/`lint`/`build` for mellon, and kustomize for
   vortex when touched.
4. **Self-review the diff.** Remove debug code, verify the ADR/Tech Spec
   contracts, migration classification, authz, money/date handling and tests.
5. **Spawn a fresh review subagent — this is the ONLY review gate.**
   The owner does not review manually. The reviewer is a fresh-context
   `general` subagent, read-only (review, do not modify), given the milestone
   brief, the ADR/Tech Spec/Plan, and the branch diff. It must **run the gates
   itself** (not trust the executor's summary), inspect the diff, and return a
   structured verdict: `APPROVE` or `CHANGES REQUESTED` with findings by
   severity (blocker / should-fix / nit). The executor addresses every blocker
   and should-fix and requests re-review; the branch stays unmerged until the
   verdict is `APPROVE`. The squash commit carries a `Reviewed-by: finance-review
   (<model>)` trailer for the audit trail.
6. **Squash-merge only after sign-off.** `git merge --squash <branch>` + ONE
   conventional commit on `main`, then push. Never fast-forward a branch merge;
   never rebase. Syncing `main` itself stays `--ff-only`.
7. **Bump the root pin** for every touched submodule after its pushed `main`
   (`git add lumen mellon vortex` + pin commit). The root docs/pins commit is
   separate from the milestone code.
8. **Only then start the next milestone**, forked from the updated `main`. If a
   milestone touches multiple repos, use one branch per repo, one combined
   review, and merge in dependency order: **lumen (migrations/API) → mellon
   (UI) → vortex/root**.

Review checklist for the subagent: correctness vs ADR/Tech Spec; workspace
membership/scope-role authz; last-admin; concurrency/version/idempotency/ledger
signs; migration classification and no edits to applied migrations; no users FK;
money in minor units/currency; dates/timezone; API DTO/status/pagination/
no-store; portal design grammar; tests and gates; no barcode/FX/offline code.

## Milestone overview

| Milestone | Outcome | Depends on |
| :--- | :--- | :--- |
| M0 | Signed docs; migrations/classification; module skeleton; auth/scopes plumbing | — |
| M1 | Workspaces, members, invites, permissions | M0 |
| M2 | Plans, periods, categories, budgets, copy policy | M1 |
| M3 | Accounts, ledger, income, transfers, balances | M1 |
| M4 | Expenses, baskets, items, filters | M2, M3 |
| M5 | Savings links, plan funding, workspace contributions, auto-confirm | M2, M3 |
| M6 | Credit cards/loans, analysis, accrual/cash/debt views | M3, M4, M5 |
| M7 | Desktop UI (shell, overview, budget, expenses, analysis, settings) | M2–M6 |
| M8 | Mobile shell, theme/mode QA, release hardening | M7 |
| Later | Barcode, FX/multi-currency, offline, dedicated mobile app/extraction | — |

---

## M0 — Contracts and skeleton

**Status:** merged to `main` on 2026-11-29 — lumen `f62f0e8`, mellon `a278d47`;
approved by the independent review gate (two rounds, final `APPROVE`).

**Goal:** lock the written contracts and make the empty module boot with correct
migrations, scopes and auth.

**Tasks**

- [x] Sign off PRD/ADR/Tech Spec/Plan.
- [x] Add `0019_finance_scope.sql` (admin) with the 11 scopes; update
      `internal/scopes/scopes.go` Seed.
- [x] Add `0020_finance_cms.sql` (cms) with the finance tables/indexes; no users
      FKs.
- [x] Add both to `migrationRoles` (0019 admin, 0020 cms) and the exact-role
      boundary test; verify cms subset has no users and admin subset no finance
      tables.
- [x] Create `internal/finance` package skeleton (store/service/dto; period/
      ledger land with M2/M3) and `internal/api/admin/finance.go` mount on the
      cms plane at `/admin/finance/v1`.
- [x] Wire the finance scope door (`requireAnyScope` with all finance scopes).
- [x] Add the mellon routing table entry `/admin/finance` → `CMS_URL`; add
      `finance` types/client/mock placeholders.
- [x] Add a fail-closed config check: cms finance requires the identity token
      (already present) but no new DSN.
- [x] Add `finance` to the `destinations.ts` Tools group, gated by any finance
      scope.

**Acceptance**

- `lumen migrate` for cms reports one more file and creates the finance tables;
  admin reports 0019.
- Route matrix tests: finance routes cms-only; admin 404s.
- No finance table references `users`.
- The portal rail shows Finance only for a finance scope; the route is 404/403
  otherwise.

**Tests**

- Migration classification/role-boundary tests.
- Route matrix + scope gate tests.
- Empty module boot test.

---

## M1 — Workspaces, members, invites, permissions

**Status:** merged to `main` on 2026-11-29 — lumen `0c48186`, mellon `db523a8`;
approved by the independent review gate (three rounds, final `APPROVE`).
Pending-invite list/revoke UI and workspace rename are deferred to the M7 UI
pass; the APIs exist.

**Goal:** a user can create a workspace, invite a portal user, accept/decline,
and see the correct role/permissions.

**Tasks**

- [x] Tables: workspaces, members, invites (already in 0020; add store queries).
- [x] Service: create/rename/archive; invite by username (identity door);
      accept/decline/revoke; role update; remove; last-admin guard.
- [x] Authorization: membership join on every workspace query; role admin
      required for `finance:workspace.manage`.
- [x] Effective permissions object; `finance:read` implication.
- [x] API: workspace list/detail, members, invites, roles.
- [x] Identity hydration for member names; anonymous/email never in payloads.
- [x] UI data plumbing: workspace switcher, members page/sheet; invite search
      (reuse the tasks people search pattern).
- [x] Tests: non-member 404; member/admin 403 matrix; last-admin 409; invite TTL
      410; duplicate invite upsert; identity unavailable maps 503.

**Acceptance**

- A user can create "Family", invite four members, promote one to admin, and
  cannot remove/demote the last admin.
- A member without `finance:workspace.manage` cannot invite/remove.
- The workspace selector shows all memberships with roles.

---

## M2 — Plans, periods, categories, budgets

**Status:** merged to `main` on 2026-11-29 — lumen `7b1da38`, mellon `dd0ccb2`;
approved by the independent review gate (five rounds, final `APPROVE`).
CopyBudget still reports counts rather than skipped category names; the plan
list is a pure read (opening a plan runs the lazy ensure).

**Goal:** recurring and fixed plans, generated periods, plan categories, and
per-period budgets with copy rules.

**Tasks**

- [x] Plan create/update/archive; validate schedule/currency/dates.
- [x] Period generator: weekly/monthly/quarterly/semiannual/yearly, anchored
      start, month-length clamp, optional end, fixed single period.
- [x] `ensurePeriods` on plan read/expense create; current/upcoming computation.
- [x] One cms-worker River daily job `finance.period_tick` (23:55): scan active
      recurring plans, ensure periods through a 7-day lookahead in the
      workspace timezone; idempotent under concurrent replicas; lazy path
      remains the fallback.
- [x] Plan-specific categories CRUD; recurring flag; archive.
- [x] Budget API: planned income PATCH (period version), per-line
      create/edit/delete (line version), expense/debt/card lines; savings
      commitments derived from links (stub until M5). No whole-budget PUT.
- [x] Copy policy: none/all/recurring_only at period generation; manual “Copy
      last period” merges missing lines only (never overwrites).
- [x] API: plans, periods, categories, budget lines, planned income.
- [x] UI: plan selector (+ New plan), empty state, budget table with per-row
      autosave/row save, copy button, plan settings; period selector.
- [x] Tests: period math (month-end, leap year, weekly/quarterly/yearly),
      copy modes, fixed plan one period, cross-plan category rejection,
      two-admin different-line edits succeed, same-line 409.

**Acceptance**

- Create "Family Monthly" recurring on the 25th; navigate periods; copy budget.
- Create "Vacation 2027" fixed; one period; budget is expected cost.
- A category from another plan is rejected with 400.
- New-period copy respects the mode and per-category recurring flag.
- Two admins editing different category lines simultaneously both save; the
  same-line second edit gets a 409 and refetches only that row.

---

## M3 — Accounts, ledger, income, transfers

**Status:** merged to `main` on 2026-11-29 — lumen `40f6b4a`, mellon `5afdfc0`;
approved by the independent review gate (three rounds, final `APPROVE`).
Account rename/archive UI is deferred to the M7 UI pass; the API supports it.

**Goal:** workspace accounts with signed balances and a ledger for actual money
movement.

**Tasks**

- [x] Accounts CRUD: cash/bank/ewallet/credit_card/loan; opening balance;
      credit limit/statement/due/interest fields.
- [x] Ledger table + service: signed entries; balance cache in the same
      transaction; transfer pair helper.
- [x] Income entries (workspace-level, planned vs actual).
- [x] Transfers (bank→card, bank→savings); debt payments + interest.
- [x] Reconciliation query/test `opening + sum(ledger) = balance`.
- [x] API: accounts, income, transfers, debt payments, ledger list (cursor).
- [x] UI: accounts settings; income/transfer/debt entry sheets; balance display
      (liability rendered as owed).
- [x] Tests: signs, transfer pairs, card/loan balances, reconciliation, idempotent
      client ids.

**Acceptance**

- Card purchase increases liability; payment reduces it; bank balance changes;
  no double-counted expense.
- Loan disbursement/payment/interest produce the expected balances.
- Account list shows asset vs liability correctly.

---

## M4 — Expenses and baskets

**Status:** merged 2026-11-29 — lumen `c81d91f`, mellon `f82db5b`; independent
review approved after two fix rounds.

**Goal:** manual expense entry, including multi-item baskets with mixed
categories.

**Tasks**

- [x] Expense + item store/service; total = sum items; plan/period derivation;
      primary category.
- [x] Create/edit/soft-delete with ledger entry adjustment in one transaction;
      plan/period immutable.
- [x] Category validation per plan; at least one item; quantity × unit price.
- [x] List/filter: plan, period, category, account, text; workspace-wide list
      with the plan name; keyset cursor.
- [x] Idempotent create with `clientId` (items included on replay; concurrent
      duplicates collapse to one posting).
- [x] API: expenses list/detail/create/update/delete.
- [x] UI: an inline basket builder (plan/account chips, item rows with
      quantity/price and category chips, totals, save), the recent list with
      item counts, and delete behind Confirm.
- [x] Tests: mixed-category basket analysis; total/ledger atomicity;
      zero-total baskets; cross-plan 400; soft delete; concurrent replay.

**Acceptance**

- A 12-item grocery basket with Groceries/Household items saves and attributes
  each item correctly.
- An individual expense is a one-item basket.
- Deleting an expense removes it from lists and reverses the ledger/balance.

---

## M5 — Savings links and contributions

**Status:** merged 2026-11-29 — lumen `7f53fa5`, mellon `ebc2518`; independent
review approved after three fix rounds.

**Goal:** plan funding and workspace contributions, including cross-workspace
links, envelope/transfer, anonymous, auto-confirm.

**Preflight contract/test matrix (written before code, 2026-11-29):**

*Domain/contract*
- Link: `purpose` plan_funding|workspace_contribution, source plan (source
  workspace), target plan or workspace, source/target accounts, amount > 0,
  cadence one_off|weekly|monthly|quarterly|semiannual|yearly, mode
  envelope|transfer, anonymous, auto_confirm, starts_on/ends_on, status
  active|paused|completed|unlinked, version.
- Contribution: link, source period, target period (nullable), due_on,
  amount, status planned|confirmed|skipped, confirmed_at, source/target
  ledger entry ids. Unique `(link_id, due_on)`.
- Generation: every source-period ensure tops up planned contributions for
  active sourced links through the last ensured period end; cadence anchored
  on `starts_on`, capped by `ends_on`; one-off is one due date. Cross-plan
  target period is resolved when it exists, otherwise at confirm.
- Confirm: planned only; transfer writes a paired `kind=transfer` ledger with
  `contribution_id` and moves balances; envelope writes no ledger. Skip
  releases the source reservation. Pause/unlink deletes future planned rows;
  confirmed rows stay.
- Auto-confirm: the daily tick ensures periods/generates, then confirms due
  planned rows for active auto links, idempotent by `(link_id, due_on)` and the
  planned→confirmed claim.
- Budget additions: `plannedSavingsMinor` (planned+confirmed sourced by the
  period) and `fundedMinor` (confirmed targeting the period).
- Workspace overview: current-month expected/actual workspace contributions
  plus per-plan funded/expected.
- Auth: reads ride `finance.ReadScopes()`; create/patch/unlink/confirm/skip
  require `finance:contribution.write` plus membership in BOTH workspaces;
  losing target access pauses the link and returns 403/404. Anonymous hides the
  contributor from callers who are only target-side.
- Routes (8): `GET/POST /plans/{id}/links`, `PATCH /links/{id}`,
  `POST /links/{id}/unlink`, `GET /workspaces/{id}/contributions`,
  `POST /contributions/{id}/confirm|skip`, `GET /workspaces/{id}/overview`;
  `FinanceRouteCount` 55, cms-only, admin 404.
- UI: Budget commitments (source plan links, progress, create dialog with
  target workspace/plan/account pickers, anonymous/auto flags), confirm/skip,
  pause/unlink, workspace expected-vs-actual block. Mock twin mirrors the
  contract.

*Test matrix*
- plan funding personal→family transfer: periods/planned rows, source budget
  reserve, confirm ledger pair/balances, target funded/expected, 100% flag.
- same-workspace plan funding + cross-workspace workspace contribution.
- envelope confirm: funded changes, no ledger/balance.
- skip releases reserve; pause/unlink cancels future planned; confirmed stays.
- auto-confirm in tick, second tick is a no-op; auto link with lost access
  pauses.
- anonymous target view hides `createdBy`; source view retains it.
- non-member create/confirm 403/404; invalid purpose/mode/account 400;
  non-planned confirm 409 (currency checks stay in the service; the API is
  IDR-only).
- keyset contribution list filters (link/status/period/plan/workspace role).
- route matrix 55/cms-only/admin 404; HTTP 403/404/409/428.
- twin: link create/generate/confirm/skip/overview/budget aggregates.

**Tasks**

- [x] Links table/service: purpose, source/target, accounts, cadence, mode,
      anonymous, auto-confirm, status.
- [x] Generate planned contributions per period/cadence; source budget reserves;
      target pledged.
- [x] Confirm/skip; transfer pair or envelope; target funded/actual; ledger.
- [x] Cross-workspace membership/scope checks on create/confirm; pause on loss
      of access.
- [x] Auto-confirm: inside `finance.period_tick`; claim due planned
      contributions; idempotent; workspace timezone.
- [x] Funded ≥ expected progress/alert; unlink/pause cancels future.
- [x] Workspace contribution expected/actual in the workspace overview; member
      contribution reporting (not earned income).
- [x] UI: commitments on Budget, contribution dialog, progress/funded, anonymous
      display, source/target account pickers.
- [x] Tests: plan funding from personal→family; workspace contribution; envelope
      vs transfer; skip releases; auto-confirm; anonymous hides contributor;
      cross-workspace 403/404.

**Acceptance**

- Personal Monthly reserves 1M and Family Vacation shows 1M/month pledge; a
  confirmation raises funded; 100% alerts.
- Family operating account receives a workspace contribution; it is reported as
  a member contribution, not earned income.
- Source and target memberships are both required; losing one pauses.

**Non-blocking follow-ups (M6/M7):** guard `sourceAccess` with live-workspace
membership; avoid post-commit `GetContribution` turning a settled confirm into
404; mirror workspace-archive link pausing in the twin; clear stale target
options while the picker loads; allow same-currency target plans even when the
workspace default differs; optional overview lazy ensure.

---

## M6 — Credit/loan analysis and reporting

**Goal:** correct accrual/cash/debt analysis.

**Preflight contract/test matrix (written before code, 2026-11-29):**

*Contract*
- Plan analysis endpoint: `/plans/{id}/analysis?period=` (period omitted =
  current). Returns accrual: planned income, expense budget, spent, remaining,
  allocated (lines + planned savings), unallocated, planned/funded/expected
  savings; category rows (budget, spent, remaining) including unbudgeted
  spending; pace (elapsed/total days, expected-to-date, variance); previous
  period comparison. Cash: asset cash, card due (outstanding owed), loan due
  (current commitment or outstanding), cash after debt. Income: earned income
  vs confirmed member contributions. Loan schedules: derived amortization from
  outstanding, rate, and the period's debt-payment commitment.
- Workspace analysis endpoint: `/workspaces/{id}/analysis` — current-month
  workspace contributions, earned vs member contributions, cash/debt rollup,
  workspace savings progress (funded/expected), and one row per active plan with
  its current-period accrual/savings totals.
- Scope: `finance:analysis.read` (or broad `finance:read`) + workspace
  membership; non-member 404.
- Accrual and cash are separate labelled views; no double count. `spent` is
  item-attributed; category rows sum to the period spent.
- Loan schedule is derived (no new table): payment from the period's
  `debt_payment` line for that account; if absent, outstanding is the due
  amount. Zero/negative/interest-only payments produce a finite or empty
  schedule, never a divide-by-zero or infinite loop.

*Tests*
- Formula fixture with mixed categories: budget 400k, spent 250k, savings
  100k => allocated 500k, unallocated, remaining 150k; category rows sum.
- Card/loan fixture: asset balances, card outstanding, loan installment,
  cash-after-debt; zero/negative unallocated allowed.
- Income vs member contributions separated (workspace contribution inflow is
  not earned income).
- Funded vs spent independence; previous-period comparison.
- Loan schedule amortization, interest-only/no-payment, payoff boundary.
- HTTP: route matrix 57/cms-only/admin 404; analysis scope gate; non-member
  404; period filter.
- Twin: plan/workspace analysis formulas and cash/debt; UI analysis card.

**Tasks**

- [x] Plan overview: expense budget remaining, allocated/unallocated, savings
      commitments, funded/spent/available.
- [x] Cash/debt card: asset balances, card due, loan due, cash after debt.
- [x] Plan analysis: category budget vs actual, pace, top categories, previous
      period.
- [x] Workspace analysis: totals/per-plan, earned income vs member contributions,
      workspace savings progress.
- [x] Loan schedule/installments: derived schedule; budget commitment; due
      amounts. Card outstanding/due computation.
- [x] UI: analysis block, SVG bars, period comparison; accrual vs cash labels.
- [x] Tests: formula fixtures; card/loan scenarios; zero/negative unallocated;
      funded vs spent.

**Acceptance**

- The 10M income / 2M debt example shows the correct cash-after-debt and accrual
  remaining, with no double counting.
- Analysis matches hand-calculated fixtures for mixed categories and savings.

---

## M7 — Desktop UI

**Status:** merged 2026-11-29 — mellon `932cab6`; independent review approved
after four fix rounds.

**Goal:** portal-native desktop finance app.

**Preflight contract/test matrix (written before code, 2026-11-29):**

*Contract*
- `/finance` remains the app door; a finance sub-sidebar carries the workspace
  selector plus Overview / Budget / Expenses / Analysis / Settings views
  (`?view=`), with the global rail unchanged.
- Content header: workspace breadcrumb as text, 30px view title, subtitle,
  plan/period selects, and a primary action (“Add expense”).
- Overview: workspace analysis + workspace contributions. Budget: plans,
  periods, budget table/categories, commitments. Expenses: basket + accounts/
  ledger. Analysis: plan/workspace analysis. Settings: workspace roster,
  invites, archive, accounts.
- One workspace selector only; plan/period selectors separate. Permissions
  hide write/settings actions; no route mount for unauthorized reads.
- Portal shape grammar (8/6/4px, mono money, no pill primary), keyboard/focus
  labels, light/dark and registered themes.

*Tests*
- View selection/query parsing; header plan/period controls; permission-based
  visibility; page smoke for each view; shape guard; typecheck/build.
- No backend or migration changes; the existing API contract is unchanged.

**Tasks**

- [x] `finance` route layout: global rail + finance sub-sidebar; workspace
      selector at top; nav.
- [x] Content header: breadcrumb (workspace as text), page title 30px, subtitle,
      plan/period selects, primary action baseline.
- [x] Overview, Budget, Expenses, Analysis, Settings pages with portal
      components.
- [x] Plan selector dropdown (+ New plan, Manage plans), empty states.
- [x] Shape audit (8/6/4px; no pill primary; mono money). Automated shape
      guard passes; the registered-theme visual pass is a manual release-QA
      item, recorded here rather than claimed as automated.
- [x] Accessibility: keyboard, focus, labels, contrast.
- [x] Link the Flowstep reference and the design decisions (app README).

**Acceptance**

- Desktop screens read as mellon, not a separate SaaS.
- One workspace selector only; plan/period selectors separate.
- Every theme/mode passes the visual QA.

---

## M8 — Mobile shell and release

**Status:** implementation merged 2026-11-29 — lumen `eec0bac`, mellon
`b3d0528`; independent review approved after two fix rounds. Production
release + first-household walk remain owner-gated (the v-tag/protected-
environment ladder), with the local household smoke green.

**Goal:** app-local mobile shell, release and first household.

**Preflight contract/test matrix (written before code, 2026-11-29):**

*Contract*
- Generic `AppTabBar`: fixed bottom, safe-area padding, 10px labels, brand
  active state, 48px FAB when the target action is readable/writable; hidden
  at `lg` where the sub-sidebar owns navigation.
- Mobile header: workspace selector + plan/period (8px controls), 24px view
  title; desktop keeps the 30px title and sub-sidebar.
- Same five views on mobile; cards stack, no horizontal scroll, expense
  save remains reachable (sticky/sheet behavior).
- Release smoke: household invite, plan/period/budget, basket, contribution,
  card payment, analysis; cms migration 0020/scope seed verified; finance
  routes remain cms-only.
- No new migration/DSN/secret; release order lumen → mellon.

*Tests*
- `AppTabBar` renders labels/active item/FAB and is hidden at lg (source or DOM).
- Mobile header workspace/plan/period selectors present; title 24px responsive.
- Household end-to-end integration test in lumen (invite, budget, basket,
  contribution, card payment, analysis).
- Existing gates: lumen tests/vet/build/finance integration; mellon
  check/lint/unit/build; shape guard.

**Tasks**

- [x] `AppTabBar` (generic) + FAB; safe area; 10px labels; brand active; 48px
      circle.
- [x] Mobile header: workspace/plan/period selects (8px), page titles 24px.
- [x] Mobile pages: overview, budget cards, expenses list, basket sheet,
      analysis cards.
- [ ] Responsive QA on phone/tablet; no horizontal scroll; sticky save
      (manual device pass remains release-QA).
- [ ] Release lumen (migrations/API) then mellon; verify cms migrate applies
      0020; grant scopes; create first workspace (owner-gated v-tag ladder).
      Local evidence: household smoke + 0020/0019 role-split tests green.
- [x] Smoke: household invite, budget, basket, contribution, card payment,
      analysis (`TestFinanceHouseholdSmoke`).
- [x] Docs/vault sync; update DESIGN/README; record lessons.

**Acceptance**

- A phone user can add a basket and confirm a contribution without a desktop.
- The console shell is unchanged outside `/finance`.
- The production/staging envs have the finance tables; the app is gated by
  scopes.

---

## M9 — Category sub-items and plan targets

**Status:** implemented on `feat/finance-m9` (lumen + mellon contract);
second independent review round in progress after the M9 re-review blockers
were addressed.

**Goal:** period-scoped category sub-item budgets with a derived category
total, expense-item detail links, and plan funding targets.

**Contract**

- `finance_category_items` is the reusable plan/category detail-name catalog,
  created by the Budget flow (not category settings). Archive/rename are
  deferred; names are reused by case-insensitive match.
- `finance_budget_subitems` is the period allocation. When a category has
  sub-items, `finance_budget_lines.amount_minor` is derived as their sum and
  is read-only; with no sub-items the category amount remains editable.
- Sub-items are dynamic per period: January can budget Fuel + Parking;
  February can add Public transport. Only the period's allocations are
  selectable on expenses for that period; a category with period allocations
  may still be free text; a supplied sub-item must be allocated in the period.
- Expense items carry optional `sub_item_id`; the item name remains a
  snapshot. New/replaced items may be free text even when the category has
  period allocations; a supplied sub-item stays strict.
  Metadata-only edits preserve historical free-text items and links even if
  the allocation was later deleted. A malformed id is 400, not 404.
- Deleting a budget line cascades its period/category allocations in the same
  transaction; the catalog names stay. Delete takes the period lock before
  the line lock, matching create, so concurrent create/delete cannot leave a
  stale derived amount.
- The internal `AllowHistoricalSubItem` flag exists only on the
  rebuilt-items path; explicit item patches and creates stay strict.
- Budget copy carries sub-item allocations (automatic and manual), takes
  `FOR SHARE` on the source lines present at copy start, and re-derives every
  copied target line that carries allocations from the TARGET allocations,
  never the source amount.
- Plan `target_minor` / `target_date` are optional; both plan read and
  settings carry them.
- API: `POST /periods/{id}/budget-lines/{lid}/subitems`,
  `PATCH/DELETE /budget-subitems/{id}`; budget lines include `subItems`;
  expense items expose sub-item ids/names; routes total 60.
- Migration `0021_finance_subitems.sql`, cms-only; 0020 frozen.

**Tests**

- Sub-item create/update/delete keeps the parent line equal to the sum.
- Derived amount is read-only; empty-category amount stays editable.
- Cross-category/period expense sub-item rejection; malformed id is 400.
- Expense read returns the sub-item name.
- Metadata-only edit preserves a historical link after allocation deletion;
  explicit items patches do not.
- Budget line create/delete concurrency preserves the derived-amount and
  no-orphan-allocation invariants.
- Automatic/manual budget copy carries allocations and stays consistent
  against a source allocation deleted mid-copy.
- Plan target create/update/read round-trip.
- Migration 0021 role/table/column boundary.
- Twin mirrors the contract (including the historical metadata-edit rule).

---

## M10 — UI structure rebuild

**Status:** merged to `main` (mellon `a8a8b81`, pinned); independent review
approved after five rounds.

**Goal:** replace the assembled inline forms with the Flowstep-style task
surfaces.

**Contract**

- Workspace selector is a dropdown (desktop themed Select; mobile variant).
- Plan create and plan settings are dialogs. Settings holds rename, copy mode,
  planned income, target amount/date, category create/rename/recurse/archive,
  and plan archive. Category management is not on Budget.
- Budget page holds the summary, allocations, sub-item budget allocations,
  commitments, generate periods and copy-last-period only. No plan pills or
  inline plan/category forms.
- Expenses page is list-only (edit/delete); New expense opens the expense
  dialog. The dialog uses plan/account/category/sub-item dropdowns, a portal
  date picker, uniform 36px controls, and a sticky footer. Accounts/ledger is
  not on Expenses.
- Settings shows Accounts & Ledger as Accounts/Ledger tabs.
- Sub-item budget rows are edited in Budget; the category amount is derived
  and read-only when children exist. First sub-item pre-fills the category
  total in the UI.
- No new backend changes; M9 API reused.

**Tests**

- `budget-drafts` unit tests: a derived line takes the server amount when a
  second sub-item is added and when the last child is removed; free-text
  drafts survive unrelated refreshes.
- DOM: plan income uses budget-write (not plan-write); metadata-only expense
  patches omit items; edited items keep barcode/sub-item links; a create
  cannot save with a blank item but can save when its date has no generated
  period; a budget-read failure and an edit 409 block Save until Reload;
  Accounts/Ledger tab switching.
- Source shell: one themed workspace selector per breakpoint (no native
  select), dialogs wired, plan-dialog writes refresh periods/categories/
  budget, derived/prefill rules, Settings visibility for expense-only readers.
- `npm run check`, `lint`, `test:unit`, `build`.

---

## M11 — Visual analysis and funding progress

**Status:** merged to `main` (mellon `4e304d4`, pinned); independent review
approved after three rounds.

**Goal:** make Overview/Analysis read like the Flowstep reference — animated
budget rings, category bars, cash/debt, funding progress — and keep them
current after mutations.

**Contract**

- Custom SVG only: `ProgressRing` uses `pathLength="100"` with an animated
  `stroke-dashoffset`; `ProgressBar` animates width. Both skip motion under
  `prefers-reduced-motion`. No chart dependency.
- Plan Analysis hero: budget ring (spent/budget with pace badge), cash &
  debt card (cash available, debt due, card/loan due, cash after debt), and a
  funding card. With `plan.targetMinor`, the ring is funded/target using
  `financeOverview.plans` (confirmed contributions across periods), shows
  milestone copy (First milestone / Momentum / Halfway / Final stretch /
  Target reached), 25/50/75/100 dots and target-date countdown; without a
  target it falls back to period savings funded/expected. A failed funding
  overview read renders "Funding progress unavailable" instead of a 0% ring;
  plan/workspace analysis errors clear when their own refetch succeeds.
- Category list keeps budget-vs-actual rows with animated bars, tone by
  usage (>100% danger, >=80% amber), percent used and over/left amounts.
- Overview uses the same analysis component with no plan: workspace budget
  ring, cash after debt, workspace savings ring, contributions/income, and
  per-plan spend bars.
- `financeRevision()` (`revision.svelte.ts`) is bumped after every successful
  budget line, sub-item, copy/ensure-periods, expense create/edit/delete,
  plan-dialog, account/ledger and contribution mutation; Analysis refetches
  in place without clearing the last good data.
- No backend, schema or route changes.

**Tests**

- Budget/target rings render `pathLength=100`; target progress shows 40% with
  "Momentum building" and funded/target amounts.
- Category bars render with an accessible spend label.
- Bumping the finance revision refetches the analysis; a stale error clears
  after a successful refetch.
- A rejected funding overview renders the unavailable state, not 0%.
- Existing analysis permission/failure/loan tests stay green.
- `npm run check`, `lint`, `test:unit`, `build`.

---

## M12 — UX polish round

**Status:** merged to `main` (mellon `15dda1b`, lumen `44db2ea`, pinned);
per-stream reviews approved.

**Contract**

- Reusable `ui/data-table` (one table, grouped/collapsible rows, sortable
  columns, row actions, mobile row slot) powers Expenses; search/group/sort/
  partial-page marker and Load more survive an empty filter.
- Shared `MoneyInput` (text, formatted on blur, Enter/blur commit, Escape
  revert, nullable null vs 0) replaces finance number steppers.
- Shared finance label maps remove wire spellings (`credit_card`,
  `recurring_only`, `debt_payment`).
- Accounts and ledger use dialogs and rich cards; no inline forms.
- Budget uses stat cards, collapsible sub-items, human copy-mode labels and a
  one-click save path; `Generate periods` is removed from the UI (periods
  remain auto-generated).
- Mobile finance nav is icon-only with a centered FAB, active dot and reserved
  top band.
- Analysis ring percentages are centered; captions sit outside the dial.
- **Free-text expense items are allowed even when the category has period
  allocations**; supplied sub-items remain validated. Twin/mock and tests
  mirror the lumen rule.

---

## M13 — Navigation and table refinement

**Status:** merged to `main` (mellon `7f5e457`, pinned); stream reviews approved.

**Contract**

- Mobile finance nav is a floating dock: workspace avatar cap + four icon
  destinations (Overview/Budget/Expenses/Analysis), sliding active pill,
  separately raised Create FAB. Settings lives behind the workspace avatar
  sheet; workspace switching and new-workspace creation are mobile-reachable.
- Expenses table: fixed `colgroup` widths + `table-fixed` (no resize between
  collapsed/expanded groups), clipped/truncated cells with titles, 5rem action
  column, 760px table floor. Group headers are inset surfaces with animated
  chevrons; rows animate in; mobile cards share collapse state.
- Budget sub-item groups animate with a grid-rows panel; money fields use
  ghost auto-width `MoneyInput` (no visible box), fitting 100.000.000.
- Accounts cards use auto-fit grids; header counter removed; empty sections
  are compact; ledgers can be seeded by kind.
- Plan settings: menu copy is singular (“Plan settings”); planned income uses
  MoneyInput; category/income writes refresh the current plan in place so the
  dialog cannot jump to another plan.
- No backend/schema changes.

---

## M14 — Mobile dock and table fit

**Status:** merged to `main` (mellon `ef7bea0`, pinned); review fixes applied.

- Dock and FAB are vertically centered; mobile content reserves
  `7rem + safe-area` and a bottom fade keeps scrolled cards clear of the
  floating nav.
- WorkspaceSheet uses an inset `border-2` selection (no clipped ring) and
  visible horizontal padding.
- StatCard values no longer truncate; responsive clamp font, 1-column grid on
  very narrow phones.
- Budget allocation table scrolls horizontally (`min-w-[560px]`, fixed cols)
  with a sticky category column/header and nowrap actions.
- Expenses toolbar search/group/sort share h-9.

---

## M15 — Allocation cards on mobile

**Status:** merged to `main` (mellon `df2699a`, pinned); review approved.

- Budget allocation layout switches at 768px: mobile cards (category,
  amount, wrapping Save/Remove/Add sub-item actions, animated sub-item panel)
  and the desktop table (sticky category column, fixed columns, no clipped
  actions).
- Sub-item toggle is chevron-only; its accessible name carries the count and
  expanded state.
- Mobile cards eliminate the sticky/action-column overlap and horizontal
  scroll on phones.
- Shared snippets keep money fields, actions and the sub-item panel identical
  across both layouts. No backend change.

---

## M16 — Allocation action streamlining

**Status:** merged to `main` (mellon `2e8c300`, pinned); review approved after queue fix.

- MoneyInput commits auto-save line/sub-item amounts (no per-row Save buttons);
  versions/CAS and 409 reload behavior stay.
- Each category has one ellipsis menu: Add sub-item, Remove allocation. Each
  sub-item has one ellipsis menu: Remove sub-item. The add form opens from the
  menu, so no persistent Add/Remove/Save row of text buttons.
- Saving shows a per-row spinner; negative amounts clamp to zero.
- Applies to both mobile allocation cards and the desktop table.

---

## M17 — Allocation alignment, help and account actions

**Status:** merged to `main` (mellon `55ac22d`, pinned); review fixes applied.

- Allocation rows place the chevron beside the title, amount flush right, and
  one actions menu at the far right. Mobile cards use a single header row.
- Desktop allocations table has no sticky/overflow split surface; one row
  surface, right-aligned amounts.
- Budget negatives show “Over-allocated” with absolute value, plus a
  no-planned-income hint.
- Reusable `SectionHint` help on Budget stat cards, Analysis cards,
  Contributions and Accounts/Ledger.
- Expenses table caption removed; `aria-label="Expenses"` retained.
- Add account / Record entry move into the Accounts/Ledger tab header, removing
  the empty action band.

---

## Budget spend read-model fix

**Status:** merged (lumen `b252ebf`, mellon `b05fdf3`).

`GetBudget` now fills `SpentMinor` from live expense items in the period,
matching the Analysis spend definition; the Budget stat card reads the field
directly. The twin computes the same item sum for the period. No schema or
wire-shape change.

---

## Cross-cutting work

- **Authz:** one helper for scope implication; role checks in SQL; no broad
  write; membership join on every query.
- **Money/currency:** minor units and a currency exponent table; IDR MVP; no
  floats.
- **Dates:** plan/period math in one package; client timezone for "today".
- **Observability:** structured logs without amounts/descriptions; metrics for
  finance mutations; no PII.
- **Docs:** PRD/ADR/Tech Spec/Plan kept in the vault; repo DESIGN/README updated
  in the same round as the code.
- **Migration discipline:** new files only; exact-role tests; no edits to 0014,
  0018, 0019, 0020 after they ship.

## Later backlog

1. Barcode lookup provider/key + server proxy + product cache; iOS scanner
   fallback.
2. Per-plan currency + FX rates + workspace display currency.
3. Offline-first mobile API (client ids, sync, conflicts) and dedicated mobile
   auth.
4. Receipt attachments via the media relay.
5. Recurring-expense automation and budget/debt notifications via the shared
   notifications door.
6. CSV import/export.
7. Extract `internal/finance` + schema + API into a dedicated service; move the
   mobile app to it.

## Risks / dependencies

- Identity door availability for member names; the token is already present.
- Cross-workspace authorization and atomic ledger pairs.
- Period/copy complexity; defaults and empty states.
- Shared workspace privacy; warn on invite.
- Performance with a growing ledger; balance cache and measured rollups.
- Scope catalog growth; group finance scopes in Users.
- Release order: lumen migrations/API before mellon; the cms migrate job is the
  only schema path.
