# ESCALATION — Possible post-exit access incidents

**To:** Security lead, IT team, Ghatpath Coach Lines (fictional)
**From:** Access review (Q3 2026-27)
**Date:** Monday 30 November 2026
**Subject:** Two former employees show sign-in activity after their exit dates — action needed today

This memo covers only the POST_EXIT_ACTIVITY findings (rule AR-2) from `findings.csv` (F-010, F-011, F-012). Per section 8 of the standard, these are treated as possible incidents. The review does not guess at motives and has contacted nobody.

---

## 1. Aarti Deshpande (GCL-0181) — VPN and Directory

Fleet Engineer, Belagavi depot (HQ-listed), left on **14 November 2026**. Access was allowed until **23:59:59 IST on 14 November 2026**. Both accounts below are still enabled today.

**VPN (`aarti.deshpande`, group staff) — two sessions started after the allowed window** (all times converted from UTC to IST, from `exports/vpn_sessions.csv`):

| Session | Start (IST) | End (IST) | Client IP | Bytes in | Bytes out |
| --- | --- | --- | --- | --- | --- |
| VS100227 | **15 Nov 2026 00:35 IST** (2026-11-14T19:05:33Z) | 15 Nov 2026 03:18 IST | 192.0.2.201 | 2,118,004 | **389,551,210** |
| VS100247 | **21 Nov 2026 22:10 IST** (2026-11-21T16:40:12Z) | 21 Nov 2026 23:32 IST | 192.0.2.201 | 1,004,877 | **612,904,335** |

What the logs show: the first session crossed midnight IST — it began at 19:05:33 UTC on 14 November, which is already **00:35 IST on 15 November**, one hour after her access window closed. Both sessions came from the **same client IP, 192.0.2.201**, and together moved roughly **1.0 GB of data outward** (1,002,455,545 bytes out vs 3,122,881 bytes in). The second session, a week later, lasted about 1 hour 22 minutes.

**Directory (`aarti.deshpande`):** `last_logon_utc` is **2026-11-21T16:41:07Z = 21 November 2026 22:11 IST**, one minute after the 21 November VPN session started — consistent with the same person signing in through the directory account that evening.

## 2. Ashwini Ghorpade (GCL-0138) — Booking Console

Counter Clerk, Panaji depot, left on **31 October 2026**. Access was allowed until **23:59:59 IST on 31 October 2026**.

**Booking Console (`ashwini.ghorpade@ghatpath.example`):** `last_login_ist` is **02/11/2026 10:12** — i.e. **2 November 2026, 10:12 IST**, about 34 hours after her window closed. The login is **still Active** today. (Her directory account is disabled and shows no logon after 26 October 15:09 IST, and she has no VPN or finance account, so the Booking Console is the only system showing post-exit activity for her.)

---

## Immediate steps (per section 8 of the standard — action for POST_EXIT_ACTIVITY)

1. **Escalate today**: treat both cases as possible security incidents and take ownership of them now.
2. **Disable all of the person's accounts** (Aarti Deshpande: directory + VPN; Ashwini Ghorpade: Booking Console — and verify no other logins exist for either).
3. **Keep all logs**: preserve `vpn_sessions.csv` entries VS100227 and VS100247 (and the raw VPN/firewall logs behind them, including client IP 192.0.2.201), the directory logon records, and the Booking Console login records. Do not rotate or purge the relevant log stores before the review is complete.
4. **Do not contact the former employee** — no calls, emails or messages to Aarti Deshpande or Ashwini Ghorpade about this activity. All follow-up goes through the security lead and, if needed, HR and legal.

Also recommended by the standard: check what was accessed during the two VPN sessions (the ~1.0 GB outbound volume deserves an explanation from the logs, not from the person), and confirm whether any data or fare/refund records were changed in the Booking Console on 2 November.

No other leaver or expired contractor shows post-exit activity. One near-miss checked and cleared: Madhuri Gavade (GCL-0037, exit 30 September 2026) has a VPN session that started 30 September 2026 18:10 UTC = **23:40 IST on 30 September** — still inside her window, which ends 23:59:59 IST that day, so it is not post-exit activity. Harshad Shaikh (GCL-0182), the other leaver with enabled VPN, last used it 14 October 09:32 IST, before his 16 October exit.
