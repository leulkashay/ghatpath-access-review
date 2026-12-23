# Task 2: Quarterly User Access Review

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

**Field:** Cyber Security · **Level:** Foundation · **Time:** about 11 hours

## The situation

Ghatpath Coach Lines Pvt Ltd (fictional) runs sleeper and seater coaches from Kolhapur to Pune, Mumbai, Belagavi, Goa and Hyderabad. It has a head office with a call centre, four depots and about 210 staff. Its IT team is five people, and one of them is the security lead.

Every quarter the company must check **who can get into what**. People join, leave and change jobs. Agency staff come and go. Each time, someone should add or remove access in four different systems, and each time something can be missed. A former employee who can still sign in, or a clerk who can both create and approve a bank payment, is exactly how money and data get lost.

The security lead has pulled exports from all four systems and from HR on the morning of **Monday 30 November 2026**. She wants you to run the review against the company's written standard, list every finding with evidence, and tell her what needs action today.

You work only on the files in this kit. There is no live system to log in to.

## What is in this kit

| Path | What it is |
| --- | --- |
| `policy/ACCESS-POLICY.md` | The access review standard: scope, time rules, how to match accounts to people, the 8 review rules plus the SoD rules, severities, actions and the `findings.csv` format. **Read this first, twice.** |
| `policy/role_matrix.csv` | 20 rows (`job_title, directory, booking_console, finance, vpn`): which roles each job title may have in each system. `none` means no access to that system. |
| `policy/sod_rules.csv` | 4 segregation-of-duties rules (`rule_id, system_a, role_a, system_b, role_b, why`). |
| `policy/service_accounts_register.csv` | 9 registered non-person accounts (`account, system, account_kind, owner_employee_id, purpose, last_reviewed`). |
| `hr/hr_roster.csv` | 211 HR rows (`employee_id, full_name, department, job_title, location, employment_type, status, join_date, exit_date, title_changed_on, previous_job_title`). Drivers and mechanics have no system accounts. |
| `hr/contractors.csv` | 14 agency and vendor staff (`contractor_id, full_name, agency, contractor_role, sponsor_employee_id, work_email, access_start, access_end`). |
| `exports/directory_accounts.csv` | 117 staff directory accounts (`username, display_name, email, employee_id, account_type, enabled, created_utc, last_logon_utc`). |
| `exports/booking_console_users.csv` | 98 Booking Console logins (`login_email, full_name, user_type, roles, status, last_login_ist`). Roles are separated by `;`. |
| `exports/finance_users.csv` | 16 Finance System users (`user_code, name, type, roles, active, last_login`). Roles are separated by `\|`. |
| `exports/vpn_accounts.csv` | 30 VPN accounts (`username, enabled, group, created_on`). |
| `exports/vpn_sessions.csv` | 264 VPN sessions from 1 September 2026 to the export (`session_id, username, start_utc, end_utc, client_ip, bytes_in, bytes_out`). |
| `templates/findings.template.csv` | The header your `findings.csv` must use. |
| `templates/identity_map.template.csv` | The header for your identity map. |
| `templates/report-outline.md` | The outline for your review report. |
| `tools/check_findings.py` | Checks the **shape** of your `findings.csv` (header, codes, severities, that each account exists). It does not tell you if your findings are right. |

The exports came from four different systems, built by four different vendors. They do not agree on date formats, time zones, status words or how they name people. Handling that correctly is part of the job.

## What you can use

- **Python 3.9 or newer** with the standard library (recommended), **or** a spreadsheet (LibreOffice Calc, or Google Sheets). Both are free. If you use a spreadsheet, keep one tab per step so a reviewer can follow your work.
- `tools/check_findings.py` needs Python. Run it like this from the kit folder: `python tools/check_findings.py path/to/findings.csv`

## Steps

1. **Set up.** Create a public GitHub repository called `ghatpath-access-review` (or a Google Drive folder shared as "Anyone with the link can view"). Copy the kit into it.
2. **Read the standard.** Read `policy/ACCESS-POLICY.md`. Write down, in your own words, the time rules in section 2, what "enabled" means in each system (section 4) and the precedence rules in section 7.
3. **Build the people list.** From `hr/hr_roster.csv` and `hr/contractors.csv`, make one current record per person. Decide who is a leaver and which contractors are expired on 30 November 2026. Check every date column for format before you trust it.
4. **Match every account to a person.** Go through all four systems in the order given in section 6 of the standard. Save the result as `identity_map.csv` with the columns `system, account, person_id, matched_by`. In `matched_by`, write how you matched it: `employee_id`, `contractor_email`, `name`, `directory_email`, `user_code`, `vpn_username`, `non_person` or `unmatched`. Every account in every export must appear once.
5. **Apply the rules.** Work through AR-1 to AR-8 and SOD-1 to SOD-4. Follow the precedence rules. Convert every timestamp to IST before you compare it with an HR date.
6. **Write `findings.csv`** in the format of section 9, one row per finding, with evidence in plain words. Run `tools/check_findings.py` and fix every FAIL line.
7. **Write `ESCALATION.md`.** If you found any post-exit activity, write a short memo to the security lead: who, which system, the exact times in IST, what the logs show (for example the client IP and data volume for VPN sessions), and the immediate steps from section 8. Do not guess motives. If you found none, say so and explain how you checked.
8. **Write `ACCESS-REVIEW-REPORT.md`** using `templates/report-outline.md`: a count table that matches your `findings.csv`, the top three risks, problems in the role matrix itself, the data problems you handled, your method and the limits of the review. About two pages.
9. **Write your repository `README.md`:** how to repeat your review (the command or the spreadsheet steps) and the full output of `tools/check_findings.py`, pasted as text.

## Deliverables

One public link (GitHub repository, or Google Drive folder with "Anyone with the link can view") that contains:

- `findings.csv` — every finding, in the format of section 9 of the standard.
- `identity_map.csv` — every account in every export, matched to a person or marked `non_person` or `unmatched`.
- `ESCALATION.md` — the memo for any post-exit activity.
- `ACCESS-REVIEW-REPORT.md` — the review report (about two pages).
- Your working: the Python script(s) or the spreadsheet file (`.xlsx` or `.ods`), or a Google Sheets link with view access written in your README.
- `README.md` — how to repeat your work, and the pasted output of `tools/check_findings.py`.

## How to submit

Open your link in a private (incognito) browser window to make sure it works without a login. Paste the link into the Task 2 box on your Torodo dashboard. Do not upload files anywhere else. Do not paste these exports into any online AI tool or website: treat them as you would treat real staff data.

## Acceptance criteria

Your submission is accepted when all of these are true:

1. The link opens without a login and contains every deliverable listed above.
2. `tools/check_findings.py` gives 0 FAIL lines on your `findings.csv` (the reviewer runs it again).
3. Your `findings.csv` matches the reviewer's answer key closely: at least 90% of the expected findings are present, **every** post-exit activity finding is present, and there are no more than 4 findings that should not be there.
4. `ESCALATION.md` names the right accounts, gives the post-exit times correctly **in IST**, and recommends disabling access, keeping the logs and not contacting the former employee.
5. The count table in your report matches your `findings.csv` exactly, and the report explains which SoD conflicts come from the role matrix itself.
6. The report lists at least four real data problems from the exports, each with one example (file and value).

## Before you submit, check yourself

- A VPN session started at `2026-11-14T19:05:33Z`. The person's `exit_date` is 14 November 2026. Is this session after their exit?
- In the Booking Console, what date is `02/11/2026 10:12`? Is it before or after 31 October 2026?
- An `employee_id` appears twice in the HR roster. Which row did you use, and why?
- A Booking Console account is `Locked`. Did you treat it as enabled?
- A contractor's `access_end` is 30 November 2026. Is that contractor expired on the review date?
- Did you raise `DORMANT` or `EXCESS_ROLE` for an account that already has `LEAVER_ENABLED`? (The standard says you should not.)

## Rules for this task

- Work only on the files in this kit. Do not try to log in to, look up or contact any system, company or person named in it. Ghatpath Coach Lines, its agencies and its staff are fictional.
- Your job is to report and recommend. You do not disable anything yourself.

Data notice: all data is synthetic and created for Torodo. The company, agencies, people, accounts, email addresses and IP addresses are fictional; the email domains end in `.example` and the IP addresses come from ranges reserved for documentation.
