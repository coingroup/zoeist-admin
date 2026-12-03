# Zoeist Admin — Session Log

## 2026-04-09

**Session goals:** Initialize claude-context tracking system for cross-device/session continuity.

**What was done:**
- Scanned full project: package.json, folder structure, Edge Functions, migrations, CI/CD config, .gitignore, README
- Created `claude-context/` directory with:
  - `memory.md` — fully populated project context (stack, status, conventions, decisions)
  - `session-log.md` — this file, for tracking session-by-session progress
  - `README.md` — workflow instructions for maintaining context across devices
- Updated `.gitignore` to allowlist `claude-context/`
- Committed all context files

**Blockers:** None.

**Next session goals:** Deploy Donor Portal Phase 2 or address any pending tasks.

## 2026-08-18 — Credential handling rules added to CLAUDE.md

- **Change:** standing section in `CLAUDE.md` covering credential recovery, overwriting in place, mode encoding, runtime verification, and handoff. Commit `2ce23e8` on `dev` — committed, not pushed.
- **Store of record:** Supabase Edge Function secrets + DigitalOcean App Platform env. Neither retains a prior value.
- **Mode-encoded credential:** **Effectively yes.** `STRIPE_SECRET_KEY`'s value is the only thing distinguishing test from live — there is no mode variable, and the stack notes say "Stripe (test mode)" on a system marked LIVE IN PRODUCTION. A test key in production takes payments that never settle and raises no error.
- Added as HARD RULES 12–14. All three zoeist CLAUDE.md files are copies of the same document and received identical rules.
- Docs only — no code, no migrations, no deploy.

## 2026-10-26 — Supabase security cleanup (handoff from fitnneka session)

- **Source:** advisor run 10-26 on ref qesjmvgihxhfbieivuvd: 8 SECURITY DEFINER functions executable by anon and authenticated.
- **Read live (read-only):** all 8 bodies and ACLs. generate_receipt_number is called only by Edge Functions generate-year-end-statement and recurring-webhook (service_role). Six are internal or trigger functions. get_donor_id_for_auth_user and is_admin_user back RLS policies.
- **Done:** migrations `20261026000000_revoke_definer_execute_internal.sql` (6 functions) and `20261026000001_revoke_anon_rls_helpers.sql` (2 RLS helpers, anon only). PR #2, merged to dev by gitpr. NOT applied to production.
- **Production queue:** P401 (6 internal functions), P402 (2 RLS helpers, anon revoke; separate because anon queries on policy tables would error instead of returning zero rows).
- **Decision (agent default):** no Zoeist staging Supabase project exists, so no staging proof; stated in both queue items. Revoke of RLS helpers split from the rest so it can be dropped alone.
- **Not done:** apply P401/P402 (owner window); re-run security advisors afterwards (expected leftover: 2 "signed-in users can execute" entries, accepted); verify donor portal and admin dashboard after P402 (other repos, not readable here).
- **Misleading risk:** `claude-context/session-log.md` 2026-08-18 entry says commit "not pushed"; not rechecked.

## 2026-10-29 — Unattended sprint run (zoeist-admin)

- **Sprint task:** only the owner's umbrella task "Other Supabase databases — security check" is open; this repo's part is the zoeist-admin cleanup (code landed 10-26, PR #2).
- **Verified live (read-only):** `prod-queue list` shows P401 still queued (6 internal functions). Security advisors on qesjmvgihxhfbieivuvd (observed 10-30 01:16 UTC) still list all 8 SECURITY DEFINER functions as anon-executable, so nothing is applied yet.
- **Record was wrong:** the 10-26 entry and handoff said P402 was queued; it is not in the queue list. Re-queued the same migration (20261026000001) as **P489**, group security-cleanup.
- **Not done / whose:** P401 and P489 await the owner's production window; afterwards re-run advisors and check donor portal and admin dashboard logins (other repos). Marking the umbrella task is the owner's.

## 2026-10-29 — P401 applied to production

- Window opened by owner for P401. Applied the SQL of `20261026000000_revoke_definer_execute_internal.sql` unchanged to qesjmvgihxhfbieivuvd with the Supabase `apply_migration` tool (no word-for-word command was available to me for `window-step run`; recorded here).
- Verified with `has_function_privilege`: the 6 functions are no longer executable by anon or authenticated; service_role can execute. `get_donor_id_for_auth_user` and `is_admin_user` still anon/authenticated-executable, as planned (P489).
- `prod-queue done 401` run. Open: P489, then re-run advisors; check donor portal and admin dashboard logins (other repos). Ledger row name is `revoke_definer_execute_internal` with a new timestamp version, not 20261026000000; may differ from the repo file name.

## 2026-10-29 — P489 applied to production

- Window opened for P489. Applied the SQL of `20261026000001_revoke_anon_rls_helpers.sql` unchanged to qesjmvgihxhfbieivuvd via Supabase `apply_migration`.
- Verified: `get_donor_id_for_auth_user` and `is_admin_user` now anon=false, authenticated=true, service_role=true. Security advisors re-run: anon findings gone; only the 2 accepted "signed-in users can execute" entries remain (RLS helpers).
- `prod-queue done 489` run. P401 and P489 both done, so the zoeist-admin cleanup is finished on the database side.
- Open (not mine): check donor portal and admin dashboard logins, since anon queries on policy tables without a TO clause now error instead of returning zero rows. Those are separate repos. Umbrella Asana task is the owner's to mark.

## 11-17-2026 — Unattended sprint run: dev CI red (handoff from coingroup-tooling, item 3932)

- **Cause found:** CI/CD Pipeline job `test-dev` fails at `supabase link --project-ref $SUPABASE_DEV_REF`, which answers "Resource has been removed" (run https://github.com/coingroup/zoeist-admin/actions/runs/44157039134). The Supabase account has no Zoeist dev or staging project (only prod `zoeist-admin`, qesjmvgihxhfbieivuvd). The GitHub secret `SUPABASE_DEV_DB_PASSWORD`, read by the `db push` step, was never set; the repo has only SUPABASE_ACCESS_TOKEN, SUPABASE_DEV_REF and SUPABASE_PROD_REF. Dev CI has been red on every run since the first one on 10-08 (runs 37794021933, 37829089994, 40429237657, 42119242710, 44157039134).
- **Not fixed (needs owner):** item 3973 asks the owner to choose A (create a zoeist-dev project and set SUPABASE_DEV_REF and SUPABASE_DEV_DB_PASSWORD) or B (make the Supabase steps conditional and add `npm run build`; this weakens a check, so only on the owner's word). Agent default: leave CI unchanged until answered. Dev is NOT green.
- **Warning:** never set SUPABASE_DEV_REF to the prod ref. Every push to dev would then push migrations and deploy functions to production. `deploy-prod` also needs SUPABASE_PROD_DB_PASSWORD, which is not set either.
- **Verified live:** security advisors on qesjmvgihxhfbieivuvd (observed 11-17 23:12 UTC) list only the 2 accepted authenticated SECURITY DEFINER entries (get_donor_id_for_auth_user, is_admin_user). This matches 11-02.
- **Sprint task:** only the umbrella "Other Supabase databases — security check" is open. The Zoeist part is done. Its Done-when covers seven projects in other repos, so I did not send sprint-ready.
- **Unverified (no record in the last 400 hours of Sprint Control):** the owner's live/parked/delete-later classification of Zoeist, and the donor portal and admin dashboard login check.
- **Tooling note:** `launch-status` refuses because zoeist-admin is not listed in ops/sprint-sessions.txt, so nothing was recorded there.
- **11-17-2026, owner answer to item 3973: A.** The owner created Supabase project `zoeist-dev` (ref jimmumdsfmiacbqnsvfo, created 23:22 UTC) and set the GitHub secrets SUPABASE_DEV_REF (23:30:17 UTC) and SUPABASE_DEV_DB_PASSWORD (23:30:33 UTC). Verified by list_projects and gh secret list (names and times only).
- **11-17-2026, CI rerun of run 44157039134 (23:31 UTC):** link to zoeist-dev passes. `supabase db push` fails on 20260304000000_compliance_alert_log.sql with `relation "compliance_deadlines" does not exist`. Root cause: the repo has no migration for the base schema (phases 1 to 8); production was built before migrations were used. Dev CI is still red.
- **Record drift found (production ledger, read-only):** production has 20260722130042 restrict_donation_views_to_service_role, 20260722130207 pin_function_search_path and 20260722132402 restrict_public_bucket_listing, and none of the three is in the repo. The revoke migrations are recorded as 20261030011854 and 20261030012119, not the repo's 20261026000000 and 20261026000001.
- **Plan posted, item 3981 (waits for the owner's go):** A = the owner runs a read-only schema-only dump of production, then I write the baseline, add the 3 missing migrations, open a PR into dev, and queue a production ledger-only repair. B = rebuild from catalog queries. C = stop. The local supabase CLI cannot run in the sandbox (EPERM writing ~/.supabase).
- **11-17-2026, owner answer to item 3981: A.** The owner wrote a schema-only production dump to supabase/prod_schema_dump.sql (not to be committed).
- **11-17-2026, baseline built:** supabase/migrations/20260301000000_baseline_schema.sql (the owner's schema-only dump, plus a qa_readonly NOLOGIN role for fresh projects, plus an ACL reconciliation block computed from the dump's GRANT lines that matches the 3 earlier ACL migrations) and 20260301000001_baseline_storage.sql (4 buckets and 9 storage.objects policies read from production). The 6 old migration files were removed because the baseline supersedes them (they remain in git history). The dump file was deleted and not committed. Chosen over the plan's "add the 3 missing July migrations": a squash avoids double-creating objects. Production needs a ledger-only repair (prod-queue) before any production db push.
- **Production guard note:** read-only execute_sql queries on production whose text contains privilege words (the revoke keyword and the update/delete/insert words in string literals) are blocked as writes. I worked from the dump instead and did not try to get around the guard.
- **Security finding, item 3983 (owner decision):** the production storage policies "Service role can upload/update website files" have no TO clause, so anon can write to the public website bucket. Recommended A: drop both (service_role bypasses RLS). This needs a second PR plus prod-queue.
- **11-17-2026, owner answer to item 3983: A.** Drop both website write policies. This lands as a second PR after the baseline, gets proven on zoeist-dev, then goes to prod-queue.
- **11-17-2026, independent review of the baseline (subagent, read-only):** no blocking issue for dev. Blocking for production sequencing: deploy-prod's `db push` fails until the production ledger is repaired (mark 20260301000000 and 20260301000001 applied, revert the 6 old versions), so the repair must precede any staging-to-main release. It already fails today (no SUPABASE_PROD_DB_PASSWORD, and versions differ). Applied the review's notes: restored the 2 system_config seed rows from audit_gap_fixes. Open notes for later: storage CREATE POLICY may hit "must be owner of table objects" on newer projects (check on the first dev run); the code uses a `receipts` bucket that production does not have (generate-year-end-statement, send-year-end-statements, src/App.jsx), owner item to come; anon/authenticated hold ALL on receipt_number_seq (matches production).
- **11-17-2026, DEV CI GREEN:** commit 9da3651 was pushed to dev by gitpr (no PR needed). CI/CD Pipeline run https://github.com/coingroup/zoeist-admin/actions/runs/44202092915 passed: test-dev linked zoeist-dev, applied both baseline migrations and deployed the Edge Functions. Verified on zoeist-dev with execute_sql and advisors: 30 public tables, 0 without RLS; anon cannot execute generate_receipt_number or is_admin_user, authenticated can execute is_admin_user; anon has no SELECT on v_recent_donations; 4 buckets and 9 storage.objects policies; 2 system_config rows; ledger shows 20260301000000 and 20260301000001. The security advisors show the same 2 accepted entries as production.
- **11-17-2026, website fix on dev:** commit be8fd44 (20261117000000_drop_anon_website_write_policies.sql) was pushed to dev. CI run https://github.com/coingroup/zoeist-admin/actions/runs/44202323454 is green. On zoeist-dev, storage.objects policies went from 9 to 7 and a service_role insert into website still works (rollback-only probe). The anon probe was refused, but by "infinite recursion detected in policy for relation employee_profiles", so it does not isolate the fix; the policy count is the proof.
- **New finding (FYI in item 3986):** the employee_profiles policies are self-recursive. This is mirrored from production and affects the employee, applications and company-files features, not the donor paths. Not fixed and not asked for.
- **`promote staging` refused:** "no staging branch on origin". This repo has no staging branch, so the release flow is dev, then main via the owner.
- **Production queue:** P669 queued (backup ledger, drop the 2 website policies, rewrite the ledger to 20260301000000, 20260301000001 and 20261117000000). First attempt refused as main-bound; I reworded it accurately (it merges no code) and it was accepted. Window ask is item 3986 (reply "go P669").
- **11-17-2026, finding, item 3987:** generate-year-end-statement, send-year-end-statements and src/App.jsx:995 use storage bucket 'receipts', which production does not have (only donation-receipts). Read from the code, not run. Also, line 72 builds a manual fallback receipt number (against hard rule 6). Owner decision: A (code to donation-receipts) / B (create bucket) / C.
- **11-17-2026, owner opened the production window for P669** (answer to item 3986: go P669).
- **11-17-2026, P669 applied to production (qesjmvgihxhfbieivuvd), in the window:**
  - Step 1: ledger backed up to supabase_migrations.schema_migrations_bak_20261117 (9 rows).
  - Step 2: the SQL of 20261117000000_drop_anon_website_write_policies.sql run unchanged.
  - Step 3: ledger rewritten in one transaction to 20260301000000 baseline_schema, 20260301000001 baseline_storage and 20261117000000 drop_anon_website_write_policies.
  - Verified: storage.objects has 7 policies, with 0 "Service role ... website files" policies left; the ledger has 3 rows matching the repo; security advisors unchanged (the 2 accepted entries); admin.zoeist.org answers 200. zoeist.org NOT VERIFIED, because the sandbox network allowlist blocks the host. Public-bucket reads do not use RLS, and only write policies were dropped.
  - `prod-queue done 669` recorded.
  - Undo: recreate the two policies (header of the migration file); restore the ledger from the backup table.
- **Not done / whose:** item 3987 (year-end receipts bucket, owner's decision); the owner's check that zoeist.org still loads website assets.
- **11-17-2026, owner answer to item 3987: B.** Create a private 'receipts' bucket on production with the same settings and policies as donation-receipts; no code change. Received 11-20-2026 in this session.

## 11-20-2026 — Year-end receipts bucket (owner item 3987, answer B)

- **Done:** migration 20261120000000_receipts_bucket.sql (private 'receipts' bucket, 10 MB, PDF only, "Admins can read receipts", identical to donation-receipts). PR 5 was merged into dev by gitpr. CI run https://github.com/coingroup/zoeist-admin/actions/runs/44787632305 is green.
- **Verified on zoeist-dev (rollback-only probes):** the bucket settings match donation-receipts; a service_role write to statements/2026/ is allowed; the ledger has 4 rows matching the repo.
- **Production:** queued as P730 (bucket + policy + ledger row 20261120000000). Window ask is item 4450 (reply "go P730").
- **Finding, item 4451 (owner decision A/B/C):** admin dashboard downloads (src/App.jsx:995 receipts, :1067 donation-receipts) use the admin's session. The only storage read rule needs employee_profiles admin/manager; on production employee_profiles has 0 rows and the admin is in admin_users. The "Admins can manage all profiles" policy is self-recursive. On zoeist-dev, every signed-in storage read errors with infinite recursion. P730 fixes the Edge Function path (generate, send) only.
- **Records:** this entry is uncommitted; it goes in with the next code change.
- **11-20-2026, owner answer to item 4451: A.** Fix the receipt-bucket read rules (use is_admin_user) and the employee_profiles policy recursion.
- **11-20-2026, item 4451 fix written:** migration 20261120010000_storage_read_rules_and_profile_recursion.sql. It adds schema private with SECURITY DEFINER private.current_employee_role() (not API-exposed). "Admins can manage all profiles" now uses that function instead of self-referencing. "Admins can read donation receipts" and "Admins can read receipts" are now TO authenticated and accept is_admin_user() or an employee admin/manager. Production has no schema private (checked).
- **Rollback-only dry run on zoeist-dev:** an admin_users admin sees 1 object in each of receipts and donation-receipts; a non-admin signed-in user sees 0 in each; employee_profiles reads give no error for either. No recursion error anywhere.
- **Independent review:** started. Landing waits for the result. Production order: after P730, which creates the receipts bucket.
- **11-20-2026, review of 20261120010000 (independent subagent):** no blocking findings. Applied the performance note: function calls wrapped in (SELECT ...). Open precondition for production: confirm schema private is not in the API's exposed schemas (production has no private schema today, checked).
- **11-20-2026, item 4451 fix on dev:** PR 6 (https://github.com/coingroup/zoeist-admin/pull/6) merged into dev by gitpr. CI run https://github.com/coingroup/zoeist-admin/actions/runs/44792174319 is green. Re-probed on zoeist-dev after the CI apply (rollback-only): admin sees 1 object in each bucket; non-admin and anon see 0, with no errors; the ledger has 5 rows matching the repo; security advisors unchanged (2 accepted, private function not flagged).
- **Production queue:** P733 queued (ORDER: after P730). A combined window ask for P730 + P733 replaces item 4450. Owner check after the window: Download one receipt at admin.zoeist.org.
- **11-20-2026, owner opened the production window for P730 only** (P733 not called in this window).
- **11-20-2026, P730 applied to production (qesjmvgihxhfbieivuvd):**
  - Ran the SQL of 20261120000000_receipts_bucket.sql unchanged, plus ledger row 20261120000000 receipts_bucket.
  - Verified: the receipts bucket is private, 10485760, application/pdf; "Admins can read receipts" exists; storage.objects now has 8 policies; the ledger has 4 rows matching the repo; security advisors unchanged (2 accepted).
  - `prod-queue done 730` recorded.
  - Year-end statements can now be stored and sent by the Edge Functions. Admin dashboard Download still waits on P733.
- **11-20-2026, owner opened the production window for P733** (P730 already done).
- **11-20-2026, P733 applied to production (qesjmvgihxhfbieivuvd):**
  - Ran the SQL of 20261120010000_storage_read_rules_and_profile_recursion.sql unchanged, plus ledger row 20261120010000, in one transaction.
  - Verified: the 3 policy definitions match the repo (all TO authenticated; the receipt rules accept is_admin_user or an employee admin/manager); anon has no EXECUTE on private.current_employee_role, authenticated has it; security advisors show only the 2 accepted entries, so private is not API-exposed; the ledger has 5 rows matching the repo.
  - No probe was run on production: a fake-JWT probe needs writes, which the item did not name.
  - `prod-queue done 733` recorded.
  - **Open (owner):** click Download on one receipt at admin.zoeist.org to confirm end to end.
- **11-20-2026, owner answer to item 4458: go P730 P733.** Delivered after both windows had already run. P730 and P733 were both done earlier on 11-20; nothing was re-applied.
- **11-20-2026, owner reply to item 4463:** wants to change the admin account password before the Download check; asked for steps. Download check not yet done.
- **11-20-2026, admin password change steps sent to the owner (key zoeist-admin-password-change):** the admin app has no reset or change screen, so the owner sets it through the Supabase Auth admin API (PUT /auth/v1/admin/users/<id>). Key and password are entered at zsh hidden prompts; the password goes over stdin; only the HTTP code is printed. There is no Zoeist project in Doppler; the key comes from the Supabase dashboard. One admin login exists (super_admin, active, last sign-in 03-17-2026). Download check (item 4463) follows the password change.
- **11-20-2026, owner reply to the stale item 4450:** "P370 isn't queued." Read as P730. P730 is no longer queued because it was applied and closed (prod-queue done 730) earlier on 11-20. P370 is an unrelated item. Item 4450 was superseded by 4458. FYI sent.
- **11-20-2026, owner answer to item 4465:** "Password changed and Download works." The owner changed the admin account password with the steps sent, then clicked Download on a receipt at admin.zoeist.org and it worked. This confirms P733 end to end on production (admin_users admins can read receipts; the employee_profiles recursion is gone). Item 4463 (Download check) is closed by this answer.
- **11-25-2026, resume after the terminal closed mid-session:** nothing was interrupted. The last step (recording the item 4465 answer) had already been written. No Zoeist output in ops/builds/excerpts. git: dev at f73438c (PR 7, guard-repo secret scanning, landed by another session); only change is this log. Re-ran the build gate from clean (rm dist, npm ci with a temp cache because ~/.npm is not writable in the sandbox, npm run build): PASS, built in 1.38s, one chunk-size warning (908 kB JS bundle, pre-existing). Dev CI on f73438c: both runs success (45450423054, 45450423020). No open tasks for zoeist-admin in the 11-25 sprint.

## 12-03-2026 (unattended sprint run, restart by owner at 1:31 PM ET)
- **Start:** no sprint tasks for zoeist-admin. No open PRs. dev = origin/dev = f73438c. Build board had none (rule 30 backfill).
- **Build task 1221141595032247 added:** "Year-end statement: never invent a receipt number (hard rule 6)". FYI plan posted (key zoeist-ye-receipt-plan).
- **Fix:** generate-year-end-statement now allocates the receipt number through generate_receipt_number (nextval receipt_number_seq) before the PDF upload. If it fails or returns nothing, the function returns 500 and writes no PDF and no row. The fallback `Z-<year>-YE-<donor prefix>` is removed. Side effect: if the upload fails after allocation, one sequence number is skipped (sequences already allow gaps). Build PASS. deno check NOT RUN (no deno installed).
- **Item 6022 (owner, open):** recurring-webhook line 355 has the same invented fallback (`Z-<year>-<last 5 clock digits>`) on the Stripe payment path. Recommended option A: throw, let Stripe retry; the charge-ID duplicate check already guards. Not touched until the owner answers.
- **CI:** a push to dev deploys all functions to zoeist-dev; a push to main deploys to production (ci-cd.yml deploy-prod).
- **12-03-2026, landed:** PR 8 (https://github.com/coingroup/zoeist-admin/pull/8) squash-merged into dev as d9bf767 by gitpr (branch commit 83e73c6; P886's text names 83e73c6, and d9bf767 holds the same file). Dev CI run 47175255870 green (lint, type check, dev tests, deploy functions to dev).
- **Verified on zoeist-dev:** generate-year-end-statement is version 6, and its deployed source matches PR 8. generate_receipt_number() returns Z-2026-00001. NOT RUN: a full HTTP call (needs an admin login on dev).
- **Production:** P886 queued (window-step run -- supabase functions deploy generate-year-end-statement --project-ref qesjmvgihxhfbieivuvd). prod-queue first refused the item because its text mentioned main. Reworded: it is a direct CLI deploy and merges no branch. The release branch lags dev; this repo has no staging branch.
- **Build task 1221141595032247 completed by the build tool** (proof: PR 8, checks green).
- **Not done:** independent reviewer agent (one-file change; skipped, recorded here). recurring-webhook waits on item 6022.
- **Decisions (session, under standing approvals):** backfilled one Build task (rule 30), fixed and landed it on dev, queued P886. The owner made no decisions this session. The owner's only message was the run start ("no inbound news").
- **Open:** P886 (owner window), item 6022 (owner). Not backfilled, needs an owner decision: admin_users access to the company-files and application-attachments buckets.
- **Could mislead the next session:** P886's text names commit 83e73c6 (branch commit); dev holds the same file at squash commit d9bf767. main does not contain PR 8, which is expected because there is no promotion path. The 12-03 records are uncommitted: gitpr refuses records-only commits, so they go in with the next code change.
- **12-03-2026 6:06 PM ET, owner message (inbox file):** "go." followed by the year-end receipt-number plan (steps 1-4). All four steps were already done at 1:31-1:35 PM (PR 8, dev CI, zoeist-dev v6, P886 queued), so nothing was repeated. Treated as approval of that plan. It is not an answer to item 6022 (recurring-webhook), which sprint-read still shows OPEN at 6:06 PM. FYI sent with the state.
- **12-03-2026, owner answer to item 6022: "go A".** recurring-webhook will throw when receipt-number allocation fails, so Stripe retries; the charge-ID duplicate check guards against double rows. Prove on zoeist-dev, then prod-queue.
- **12-03-2026, item 6022 option A built:** Build task 1221150411612348. recurring-webhook throws when the sequence call fails, before any donation row, aggregate, installment or email. The top-level catch returns 500 and Stripe retries. Build PASS.
- **Independent review (fresh subagent, given the diff and the acceptance criteria):** no blocking findings. Confirmed: the throw comes after the duplicate check and before all writes; the signature is still verified before parsing; retries create no duplicate donation or donor (donors_stripe_customer_id_key is UNIQUE). Applied: comment wording. Not fixed, reported to the owner:
  - Tax year on a retry: taxYear, donated_at and receipt_issued_at use the handler's run time, so a Dec 31 payment retried on Jan 1 would land in the wrong tax year. Suggested fix: invoice.status_transitions.paid_at.
  - Pre-existing: a failed donation insert (around L395) and a failed donor insert (L325, L175) return 200, so the payment is silently lost. No UNIQUE on donations.stripe_charge_id. Lost updates on aggregates under concurrency. Signature compared with ===, and only the first v1 is checked. generate-receipt and send-donation-receipt are called with no auth and their status is unchecked. anon and authenticated hold ALL on receipt_number_seq (baseline L2298-2300), so they can advance the sequence and create gaps (security).
