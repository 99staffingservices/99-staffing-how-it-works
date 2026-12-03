# 99 Staffing: how our candidate outreach and portal work

This repository explains, in plain language, the tools 99 Staffing Services uses to market candidates to employers and to keep candidates informed. It holds **no code and no private links**. It is here so anyone (a new team member, a partner or a curious candidate) can understand what the system does and how it is put together.

**Live site:** https://99s-dashboard.vercel.app

---

## Contents

1. [The short version](#the-short-version)
2. [Who it is for](#who-it-is-for)
3. [The two parts](#the-two-parts)
4. [A job application from start to finish](#a-job-application-from-start-to-finish)
5. [What it is built with](#what-it-is-built-with)
6. [Safety rules built into the system](#safety-rules-built-into-the-system)
7. [What a candidate can and cannot see](#what-a-candidate-can-and-cannot-see)
8. [Where things stand](#where-things-stand) (and the roadmap)
9. [More detail](#more-detail)

---

## The short version

A candidate signs up with 99 Staffing and gives us their CV. For every job we find for them, the system:

1. Reads the job description.
2. Rewrites the candidate's **real** CV and cover letter so the most relevant experience comes first. Nothing is invented.
3. Drafts a short, polite email to the hiring person.
4. Waits for a person at 99 Staffing to check and approve it.
5. Sends the email from one of our mailboxes, slowly and within office hours, with the CV and cover letter attached as PDFs.
6. Watches for replies and bounces and records them.

The candidate logs in to our portal to see which roles they were put forward for, the tailored CV and cover letter for each, and interview preparation notes.

## Who it is for

| Person | What they get |
|---|---|
| **Candidate** | A CV and cover letter tailored to every single job, outreach done on their behalf, and a private page with their applications and interview prep. |
| **99 Staffing team** | One place to add jobs, review drafts, approve sends and track replies. |
| **Employers** | Clear, relevant, short applications instead of generic mass mail. |

## The two parts

### 1. The outreach tool (behind the scenes)

The working area is a spreadsheet. Each row is one job for one candidate. The team pastes in the job description and picks the candidate, and within a few minutes the row fills itself with a tailored CV, a tailored cover letter, an email subject and a draft email. A team member reads it, edits if needed, and marks it **Approved**. A small always-on computer in the cloud then sends approved emails during working hours and checks for replies.

Read more: [docs/how-outreach-works.md](docs/how-outreach-works.md)

### 2. The portal (the website)

The public website has company information, call and WhatsApp buttons, and a **Login** menu with four choices:

- **Admin**: for the 99 Staffing team. Shows candidates, applications, approvals, statuses, replies and interview prep.
- **Candidate**: sign in with your email and a 6-digit PIN. Shows only your own job roles, CVs, cover letters and interview prep.
- **Employers**: information for companies who want to hire through us. Packages are coming soon.
- **Candidate marketing / Executive search**: information for senior candidates. Packages are coming soon.

Read more: [docs/the-portal.md](docs/the-portal.md)

## A job application from start to finish

```
 Team adds a job          System tailors          Team reviews        Sender emails        Replies are
 + picks a candidate  ->  CV, cover letter   ->   and approves   ->   the hiring      ->   tracked and
 (one row)                and draft email         (or asks Redo)      person (slowly)      shown to the team
                                                                                              |
                                                                                              v
                                                            Candidate sees the role, CV, cover letter
                                                            and interview prep in the portal
```

1. **Add the candidate once.** Name, contact details, location, LinkedIn and their current CV.
2. **Add a job.** Hiring person's name and email, company, job title and the full job description.
3. **Tailoring.** An AI model reads the real CV and the job description. It reorders and rewords real experience to match the job, and writes a cover letter and a short email. It also writes private notes for the team: what it emphasised, and what the job asks for that the CV does not show.
4. **New files every time.** Each job gets its own fresh CV and cover letter, saved as PDF and as an editable document, in the candidate's own folder.
5. **Human check.** A team member opens the PDFs and the draft. They can edit the documents and rebuild the PDFs, ask for a fresh version, reject it, or approve it.
6. **Sending.** Approved emails go out one at a time, from whichever of our mailboxes has sent the fewest that day, with a random pause of several minutes between emails and only on weekdays in office hours.
7. **Replies.** The sender checks the mailboxes and records replies and bounces against the right row. A stats page shows the reply rate.
8. **Candidate view.** The candidate sees the role in their portal, with the CV and cover letter used and interview preparation for that role.

## What it is built with

Everything runs on free or very low cost services.

| Part | Built with | Why |
|---|---|---|
| Working area | Google Sheets | Easy for the team, no training needed. |
| Tailoring and file making | Google Apps Script (runs inside the sheet), Google Docs and Google Drive | Keeps documents in one organised Drive folder per candidate. |
| Writing | An OpenAI language model | Rewrites real CV content for each job. A few cents per application. |
| Sending and reply checking | A small Python program on a free Google Cloud computer | Runs all day without anyone's laptop being on. |
| Mailboxes | Gmail accounts | Sign in with an app password or Google sign-in. Passwords are never stored in the sheet. |
| Website | Plain HTML pages and small server functions on Vercel (free plan) | Fast, free, and updates automatically when the code changes. |
| Code history | Private GitHub repositories | Every change is reviewed before it goes live. |

The website never talks to the spreadsheet directly from your browser. Its server functions ask the sheet for only the data a page needs, using a private key, and pass back only what that person is allowed to see.

Read more: [docs/how-it-is-built.md](docs/how-it-is-built.md)

## Safety rules built into the system

- **Test mode is on by default.** Until it is switched on deliberately, every "sent" email goes to our own test inbox instead of the employer, with "[TEST]" in the subject.
- **A person approves every email.** Nothing is sent without a team member marking it Approved.
- **No invented experience.** The AI is told to only reword and reorder what is really in the CV. Gaps are written in private notes for the team, never added to the CV.
- **Slow, polite sending.** A small daily limit per mailbox, random gaps between emails, weekdays and office hours only, and an easy "just reply no" line at the end of every email.
- **Never sent twice.** A row that has been sent is never sent again.
- **Secrets stay out of the sheet and the code.** Keys and passwords are stored in protected settings only the owner can see.

Read more: [docs/safety-and-privacy.md](docs/safety-and-privacy.md)

## What a candidate can and cannot see

| Candidate CAN see | Candidate can NOT see |
|---|---|
| The job roles they were put forward for | The company name or hiring person |
| The tailored CV for each role | The email that was sent |
| A copy of the cover letter (company and hiring person removed) | Who replied or what they said |
| Interview preparation notes | Other candidates |

## Where things stand

**Phase 1 (now, December 2026): build everything and test with one candidate.**

- Outreach tool: built and running in test mode.
- Candidate portal: live at https://99s-dashboard.vercel.app. Candidate login emails are in test mode.
- Employer side: being added. Employers post their requirements and, once terms are agreed, receive shortlisted candidate profiles in small batches. A candidate's profile is only shared with their consent.

**Phase 2: real candidates, candidate packages and manual applications.** Each candidate's plan covers a set number of applications, with warnings before it runs out. Applications our team sends by other routes (for example a referral) are logged too, and CVs shared that way are view only.

**Phase 3:** day to day running and maintenance.

Full roadmap: [docs/roadmap.md](docs/roadmap.md)

## More detail

- [How the outreach works](docs/how-outreach-works.md)
- [The portal](docs/the-portal.md)
- [How it is built](docs/how-it-is-built.md)
- [Safety and privacy](docs/safety-and-privacy.md)
- [Questions and answers](docs/faq.md)
- [Roadmap](docs/roadmap.md)

---

This repository contains documentation only. The working code is kept private.
