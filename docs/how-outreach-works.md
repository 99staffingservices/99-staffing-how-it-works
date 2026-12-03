# How the outreach works

[Back to the main page](../README.md)

The outreach tool is the behind-the-scenes part. It turns "this candidate would suit this job" into a tailored, checked, politely sent application.

## The spreadsheet

Everything is managed in one Google Sheet with five tabs.

| Tab | What it holds |
|---|---|
| **Main** | One row per job per candidate: hiring person, company, job title, job description, chosen candidate, the tailored files, the draft email, AI notes, approval, sending status and reply. |
| **Candidates** | One row per candidate: name, contact details, location, LinkedIn, current CV and cover letter, and their Drive folder. |
| **Mailboxes** | The Gmail accounts we send from, the name shown to the recipient, daily limit and how many were sent today. |
| **Settings** | Test mode on or off, test inbox, sending days and hours, gaps between emails, AI model, signature and the opt-out line. |
| **Stats** | Totals and reply rate. |

A custom menu in the sheet lets the team make or remake files for a row, rebuild PDFs after manual edits, and run checks.

## Step by step

### 1. Add the candidate
Fill one row in **Candidates** and attach a link to their current CV (Word, PDF or Google Doc). A folder is made for them in Drive.

### 2. Add the job
In **Main**, add the hiring person's name and email, the company, the job title and paste the whole job description. Pick the candidate from the dropdown.

### 3. The system tailors the application
About every 10 minutes the sheet looks for new rows. For each one it:

- reads the candidate's real CV and the job description,
- asks the AI model to rewrite the CV so the most relevant real experience comes first, in a clean layout that applicant tracking systems can read,
- writes a cover letter for this job,
- writes a short email subject and body,
- writes **AI Notes** for the team: what was emphasised, and anything the job wants that the CV does not show.

The CV and cover letter are saved twice in the candidate's Drive folder: as an editable document and as a PDF. Every job gets **new** files with a version number, for example "Name - CV V3" and "Name - CL V3", so nothing is ever overwritten.

The row status becomes **Ready for review**.

### 4. A person reviews it
A team member opens the PDFs and reads the draft email. They can:

- edit the email text directly in the sheet,
- edit the CV or cover letter document and use the menu to rebuild the PDFs,
- choose **Redo** to make a fresh version,
- choose **Rejected** to drop it,
- choose **Approved** to send it.

### 5. The sender sends it
A small program on a free cloud computer checks the sheet every few minutes. When it finds an approved row and it is inside the sending window, it:

- picks the mailbox that has sent the fewest emails today,
- sends the email with the CV and cover letter PDFs attached,
- shows the sender as "*Candidate name* by 99staffingservices",
- waits a random 8 to 25 minutes before the next email from that mailbox,
- writes back to the sheet when and from where it was sent.

While **test mode** is on, the email goes to our own test inbox instead, with "[TEST to ...]" in the subject, so the team can see exactly what the employer would get.

### 6. Replies are tracked
The sender also checks the mailboxes for replies and bounces and writes them into the right row, usually within 15 minutes. The candidate is never shown replies; the team follows them up.

## The writing rules the AI follows

- Only reword and reorder what is truly in the candidate's CV.
- Never add a job, skill, qualification, number or date that is not there.
- Plain, human wording. No decorative symbols.
- Keep emails short, specific to the job, and end with an easy way to say no.

If a job asks for something the candidate does not have, the AI says so in the private notes. It is up to the team whether to still apply.
