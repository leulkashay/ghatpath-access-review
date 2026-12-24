#Q3 2026-27 User Access Review — Ghatpath Coach Lines

Prepared by: Access review (Torodo Task 2) · Date: 30 November 2026 · Review date: 30 November 2026

# 1. Summary

I reviewed all 261 accounts in the four system exports (directory 117, Booking Console 98, Finance 16, VPN 30) against the HR roster (211 rows → 210 current employee records + 14 contractors), applying rules AR-1 to AR-8 and SOD-1 to SOD-4 of the access standard. The review raised **48 findings**: 3 Critical, 22 High, 12 Medium and 11 Low. The one thing the security lead must do **today** is treat the two former employees with sign-in activity after their exit (Aarti Deshpande, Ashwini Ghorpade) as possible incidents: disable all their accounts, preserve the VPN and login logs, and do not contact them — see `ESCALATION.md`.

# 2. Findings by type and system

Every number below is taken directly from `findings.csv` (48 rows).

| finding_type | directory | booking_console | finance | vpn | booking_console+finance | Total |
| --- | --- | --- | --- | --- | --- | --- |
| POST_EXIT_ACTIVITY | 1 | 1 | 0 | 1 | 0 | 3 |
| LEAVER_ENABLED | 2 | 3 | 1 | 3 | 0 | 9 |
| CONTRACTOR_EXPIRED | 1 | 1 | 0 | 1 | 0 | 3 |
| EXCESS_ROLE | 0 | 4 | 3 | 1 | 0 | 8 |
| DORMANT | 6 | 2 | 1 | 2 | 0 | 11 |
| UNMATCHED_ACCOUNT | 1 | 1 | 1 | 1 | 0 | 4 |
| UNREGISTERED_SERVICE | 1 | 1 | 1 | 0 | 0 | 3 |
| ORPHANED_OWNER | 1 | 0 | 0 | 0 | 0 | 1 |
| SOD_CONFLICT | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | **13** | **15** | **9** | **9** | **2** | **48** |

# 3. Top three risks

**1. Post-exit activity — possible incident (Critical).** Aarti Deshpande (GCL-0181, left 14 Nov 2026) has two VPN sessions that started after her access window closed: 15 Nov 00:35 IST and 21 Nov 22:10 IST, both from the same client IP 192.0.2.201, moving ~1.0 GB of data outward; her directory account was last logged on 21 Nov 22:11 IST and is still enabled. Ashwini Ghorpade (GCL-0138, left 31 Oct 2026) logged into the Booking Console on 02/11/2026 10:12 IST and that login is still Active. For a coach operator this looks like someone who left still pulling data or selling/refunding seats; the fix is the section 8 incident path: escalate today, disable everything, keep logs, do not contact them.

**2. Leavers and an expired contractor can still sign in (High).** Nine enabled accounts belong to leavers — notably Harshad Shaikh (GCL-0182) still has finance `payment_creator` plus `gl_viewer` and a working directory login five weeks after leaving — and three Booking Console accounts of leavers are Active or Locked. Seema Pujari (CTR-04, contract ended 31 Oct) keeps enabled directory and Booking Console logins, and Kailas Sawant (CTR-12, contract ended 15 Nov) still has vendor VPN access. Any of these is a ready-made channel for refund fraud or data theft; the fix is disabling within 1 working day and telling the sponsor.

**3. Payment and refund SoD conflicts, some built into the role matrix (High).** Rakesh Kamat (GCL-0093) can both create and approve bank payments; Ganesh Naik (GCL-0013) can add suppliers and approve payments to them; Aarti Bhosale (GCL-0053) and Madhuri Lokhande (GCL-0088) can approve customer refunds *and* create the bank payments — a direct money-loss path from ticket sales to the bank account. Two of these pairings (SOD-2 for Finance Manager, SOD-4 for Refunds Officer) are allowed by the role matrix itself, so no admin error needs to occur for the fraud path to exist (see section 4).

#  4. Problems in the role matrix itself

Three of the six SoD conflicts come from the matrix, not from an admin mistake, because the matrix rows hand both conflicting roles to one job title:

- **Finance Manager** allows `payment_approver` and `vendor_master` together (SOD-2): Ganesh Naik legitimately holds exactly what the row lists, yet can add a fake supplier and approve payments to it. Suggestion: move `vendor_master` to a second approver, or split supplier-master edits from payment approval in the matrix.
- **Refunds Officer** allows `refund_approver` in the Booking Console and `ap_clerk|payment_creator` in Finance (SOD-4): both Aarti Bhosale and Madhuri Lokhande hold exactly the matrix roles, yet can approve a refund and create the bank payment for it. Suggestion: drop `payment_creator` from the Refunds Officer row (keep `ap_clerk`), or add a second-person approval before bank upload.
- Related design smell: the matrix gives Call Centre Team Lead `refund_approver` but not `refund_initiator`, while Booking Agents get `refund_initiator` but not `refund_approver` — a sensible split that the live accounts break in both directions (Ashwini Jagtap added `refund_initiator`, Manisha Mane added `refund_approver`), which is why these two SOD-3 conflicts are admin mistakes, not matrix faults. I would also write the split explicitly into the matrix header notes so vendors and admins see it.

# 5. Problems in the data

Each item: what I found, one example (file and value), and what I did.

1. **Two date formats in one HR column.** `hr/hr_roster.csv` mixes DD-MM-YYYY (`GCL-0001` `join_date` = `01-03-2015`) and ISO YYYY-MM-DD (`GCL-0003` `join_date` = `2021-05-08`). I parsed by the position of the 4-digit year and converted everything to real dates before comparing.
2. **Duplicate `employee_id`.** `GCL-0060` appears twice in `hr_roster.csv`: `join_date 2026-02-02 / Active` and `join_date 01-07-2021 / Left`. Per section 3 I kept the latest `join_date`, so Komal Salunkhe is a current employee, not a leaver; the older row is history.
3. **Day-first dates that look ambiguous.** Booking Console writes day/month/year: `ashwini.ghorpade` `last_login_ist` = `02/11/2026 10:12` is **2 November 2026** — after her 31 October exit, which is exactly what makes it a finding. I parsed all Booking Console times as DD/MM/YYYY and treated them as IST (the file is already in IST).
4. **Two email domains for the same mailbox.** Booking Console uses the retired `@ghatpathcoaches.example` domain for 16 staff (e.g. `anand.lokhande@ghatpathcoaches.example`) while the directory uses `@ghatpath.example`. Per section 6 I treated the two domains as the same mailbox, case-insensitively.
5. **Inconsistent capitalisation of emails.** `SARIKA.NAIK@GHATPATH.EXAMPLE`, `Amit.jadhav@ghatpath.example`, `Kailas.dessai@ghatpath.example` in `booking_console_users.csv` do not byte-match the directory. I lower-cased every email before matching.
6. **Name styles and stray spaces.** HR writes `MORE, Nikhil` (GCL-0015) while the directory shows `Nikhil More`, and names carry doubled spaces (` Bhagyashree  Pujari`, GCL-0069). I normalised `LASTNAME, Firstname` to `Firstname Lastname`, collapsed spaces and ignored case, then matched only when exactly one person fit. A display-name quirk (`snehal.kamat` shows "Snehal Naik" while HR GCL-0200 is Snehal Kamat) was resolved by the employee_id, and noted.
7. **Finance identifiers and separators.** `finance_users.csv` writes `user_code` without the hyphen (`GCL0040` = employee `GCL-0040`), roles separated by `|` (Booking Console uses `;`), and `last_login` values with a trailing ` UTC` (`2026-11-12 09:57:01 UTC`). I inserted the hyphen, split on the right separator per system, and stripped the suffix before parsing as UTC.
8. **Status vocabularies differ per system** (`TRUE/FALSE`, `Active/Locked/Disabled`, `Y/N`, `yes/no`). I mapped them per section 4, counting `Locked` as enabled — which is why Pallavi Hiremath's Locked Booking Console login (left 30 Oct) is a LEAVER_ENABLED finding.
9. **A username built from initials.** VPN account `r.kulkarni` matches no directory username; section 6 forbids guessing on initials, so it stays unmatched (AR-6) even though `rahul.kulkarni` and `rohini.kulkarni` exist.
10. **Job changes left old roles behind.** `title_changed_on`/`previous_job_title` show Sameer Dessai became Depot Supervisor on 01-09-2026 (previous: Accounts Executive) and Ajay Chavan became Marketing Executive on 05-10-2026 (previous: IT Support Engineer). I evaluated AR-4 against the **current** title, which is why their old finance roles and VPN admin group count as excess.


#  6. Method

Python 3 script (`scripts/review_access.py`, standard library only) that reads the kit and regenerates every deliverable in one run, so the review is repeatable end-to-end (see `README.md` for the command). It builds one current record per person (deduplicating `employee_id` by latest `join_date`), then matches every account in the order of section 6 of the 261 export rows: 99 by directory `employee_id`, 90 by directory email (including the legacy domain), 29 by VPN username, 13 by finance `user_code`, 11 by unique normalised name, 1 by contractor email; 12 are non-person accounts and **6 could not be matched** (`test.booking`, `old.trainee`, `training01@`, `training02@`, `GCL0999`, `r.kulkarni`). Every UTC timestamp is converted to IST (+5:30) before comparison with an HR calendar day; exit-day activity is allowed up to 23:59:59 IST; VPN sessions count at start time. Rules AR-1…AR-8 and SOD-1…SOD-4 are then applied with the precedence rules (no AR-4/AR-5/SoD on accounts already flagged AR-1/AR-3; AR-2 always in addition). `tools/check_findings.py` passes with 0 FAIL lines (output pasted in `README.md`).


# 7. Limits

1. The review sees only the exports taken 09:00 IST on 30 November 2026; nothing was tested live, so an account shown disabled could have been re-enabled since, and vice versa.
2. `vpn_sessions.csv` covers only 1 September 2026 00:00 IST onward; activity before that is invisible to AR-2 and AR-5 (that includes the 18 leavers who exited before September, e.g. GCL-0001 who left in January 2026), and no created dates exist for Booking Console and Finance "never used" accounts, so I proxied them with the person's `join_date`/`access_start` as the standard directs.
3. The exports carry no authentication data (passwords, MFA, lockout history) and no workflow logs, so I cannot tell whether any SoD pairing was actually used to create/approve a payment or refund — only that the entitlements exist; the ~1.0 GB outbound VPN volume is described from the logs without knowing what was downloaded.
4. Matching quality depends on export accuracy: shared depot counters (`klp.counter@`, `pun.counter@`, `bgm.counter@`, `goa.counter@`, `relief.counter@`) hide whoever actually types the password, and the unregistered `relief.counter@` has no recorded owner at all.
5. Per the standard I raised nothing for disabled accounts except AR-2 evidence, and I did not act on any system — all actions are recommendations for the security lead and IT team.
