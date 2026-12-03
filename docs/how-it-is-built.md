# How it is built

[Back to the main page](../README.md)

This is a high level picture for anyone curious about the technology. No code is kept here.

## The pieces

```
                  +------------------------------+
                  |   Google Sheet (the brain)   |
                  |  tabs: Main, Candidates,     |
                  |  Mailboxes, Settings, Stats, |
                  |  Portal, Prep                |
                  +---------------+--------------+
                                  |
                 Apps Script inside the sheet:
                 - tailors CVs with an AI model
                 - makes Docs and PDFs in Drive
                 - offers a private, key-protected API
                                  |
             +--------------------+--------------------+
             |                                         |
 +-----------v------------+               +------------v-----------+
 |  Sender (Python)       |               |  Website (Vercel)      |
 |  on a free Google      |               |  plain HTML pages +    |
 |  Cloud computer        |               |  small server functions|
 |  - sends approved mail |               |  - admin page          |
 |  - reads replies       |               |  - candidate page      |
 +-----------+------------+               +------------+-----------+
             |                                         |
       Gmail mailboxes                         Candidates and team
                                               in their browsers
```

## Choices we made and why

- **A spreadsheet as the control panel.** Everyone already knows how to use one, and it is easy to see and fix any row by hand.
- **Apps Script.** It lives inside the sheet, can create Google Docs and PDFs, and runs on a timer for free.
- **An AI model for writing.** It is cheap per application and good at reordering and rewording. Firm rules stop it from inventing anything, and a person checks every result.
- **A separate always-on sender.** Google Sheets cannot send from several Gmail accounts or read their inboxes on its own schedule. A tiny free cloud computer runs a small program that does this all day, so no laptop needs to stay on.
- **No extra libraries on the sender.** It uses only what comes with Python, so there is very little that can break or need updating.
- **Plain web pages on Vercel.** No heavy framework. The free plan is enough, and each change to the code shows up as a preview link before it goes live.
- **Private code on GitHub.** Changes are made on a separate branch, reviewed, and only then merged into the live version.

## Accounts

Everything belongs to dedicated 99 Staffing accounts, kept separate from any other business the owner runs. No other system shares the sheet, the cloud computer or the website.

## Cost

Every part uses a free plan except the AI writing, which costs roughly a cent or a few cents per application.
