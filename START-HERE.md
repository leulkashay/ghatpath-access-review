# Start here: Task 2, Quarterly User Access Review

This is all you need for your certificate. `README.md` describes the full project. It is optional, for those who want to do more.

## Steps

1. **Understand the job.** People who leave a company must lose their access. Read in policy/ACCESS-POLICY.md how fast this must happen, and which date the review uses.
2. **Find who left.** Open hr/hr_roster.csv. Filter the column "status" for Left. These people should have no account any more.
3. **Check the main list.** Open exports/directory_accounts.csv. Find each person who left with the employee_id. Is the account still switched on (enabled = TRUE)?
4. **Check the VPN.** Do the same with exports/vpn_accounts.csv. Use the username.
5. **Check the contractors.** In hr/contractors.csv, whose access_end is over? Do they still have an account?
6. **Write the list and a message.** Table: person, system, problem, what to do. Then write a short, friendly message to the IT team: what is the most urgent, and why?

## What you submit

- One public link to your table and the message (Google Drive or GitHub)

Write this title at the top of your work: **Task 2: Quarterly User Access Review**

Paste one link that opens without signing in into Task 2 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- Each person in the table left the company or has an old contract, and the account is still on.
- Each row says what to do.
- The message names the most urgent point.
