# The portal

[Back to the main page](../README.md)

**Live site:** https://99s-dashboard.vercel.app

The portal is the website that sits on top of the outreach tool.

## Public pages

- **Home**: who 99 Staffing is and what we do, with a strip at the top for Call and WhatsApp.
- **Employers**: how companies can hire through us. Packages coming soon.
- **Candidate marketing / Executive search**: for experienced and senior candidates. Packages coming soon.
- **Login** menu: Admin, Candidate, Employers, Executive search.

## Candidate login

1. The candidate gets a sign-in email from us with their 6-digit PIN.
2. They open **Login > Candidate** and type the email address we have on file and the PIN.
3. Too many wrong tries locks the login for an hour.

Once in, a candidate sees:

- each job role they were put forward for,
- the tailored CV for that role,
- a copy of the cover letter with the company name and the hiring person taken out,
- interview preparation for that role: likely questions, points to stress, and things to read up on.

A candidate never sees which company or person was contacted, the email itself, or any reply. This keeps employer conversations confidential and avoids candidates contacting employers directly mid-process.

## Admin login

The 99 Staffing team signs in with a password. The admin page shows:

- all candidates and their applications,
- approvals and sending status,
- replies,
- interview preparation, which can be created from here,
- candidate logins: send a sign-in email or reset a PIN.

## How the website gets its data

The website does not store candidate data itself. When a page needs something, the website's server asks the outreach sheet for it, using a private key that never reaches anyone's browser. The sheet answers with only what that page is allowed to show. If a candidate is signed in, the sheet only ever returns that candidate's own data.
