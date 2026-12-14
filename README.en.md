# AI Job Search Kit

[中文](README.md) | English | [Web page](https://hailey-studio.github.io/ai-job-search-kit/)

A ready-to-use system for finding internships with Claude: batch cold emails, a job tracker, a daily LinkedIn routine, a daily reply check, rules for scheduling interviews, and a set of safety rules that stop the AI from messaging anyone without your OK.

## Why I built this

Most of the internships I wanted were never posted. When I went through 360 job posts from AI companies hiring in Asia, growth roles were 7% of them, and the Hong Kong startups I cared about barely used job boards at all. So I started writing to founders directly.

That worked better, and it made a lot more work. Find the company, confirm the email on its own site, write something specific, attach the right files, follow up a week later, keep LinkedIn going on top. Most of it was repetitive, and some of it went wrong: links that weren't clickable, a step skipped after the browser dropped.

So I gave the repetitive parts to Claude and wrote a rule each time something broke. The one I care about most is that nothing goes to a person until I've read it. Early on, one line in my pitch claimed more than the facts did. I fixed it, and "only confirmed facts" became a rule too.

This kit is that system, with my details taken out.

> The detailed guides are currently in Chinese. Claude can translate any file for you: just ask "translate GETTING_STARTED.md into English".

---

## What's inside

| File | What it's for |
|---|---|
| [GETTING_STARTED.md](GETTING_STARTED.md) | **Start here.** Step-by-step setup for people who don't code |
| [PROMPTS.md](PROMPTS.md) | Copy-paste prompts for every step |
| [SAFETY_RULES.md](SAFETY_RULES.md) | What the AI may do alone, and what must wait for you to say "send" |
| [workflows/cold-email-batch.md](workflows/cold-email-batch.md) | Find companies → dedupe → draft → attach → schedule → verify → log |
| [workflows/daily-reply-check.md](workflows/daily-reply-check.md) | Check inbox, junk folder, and job-site messages every day |
| [workflows/interview-scheduling.md](workflows/interview-scheduling.md) | Rules for booking interviews and coffee chats |
| [workflows/linkedin-workflow.md](workflows/linkedin-workflow.md) | Daily LinkedIn: connect, comment, message, post, log |
| [workflows/roles-and-handoff.md](workflows/roles-and-handoff.md) | **Running several Claudes at once without collisions**: named roles and a handoff tab in the tracker |
| [workflows/morning-report.md](workflows/morning-report.md) | One report a day: decisions for you first, the rest decided by default rules |
| [workflows/application-pack.md](workflows/application-pack.md) | Nightly job applications: find posted roles, score the fit, fill the forms, leave the hard parts for you |
| [workflows/company-deep-dig.md](workflows/company-deep-dig.md) | Nightly company sourcing for cold emails: named contacts and emails from official pages only, never guessed |
| [workflows/alumni-referrals.md](workflows/alumni-referrals.md) | Alumni at your target companies: no-note invitations under a weekly cap |
| [workflows/interview-prep.md](workflows/interview-prep.md) | Interviews: a one-page brief, a prep card, recording, structured notes afterwards |
| [templates/](templates/) | Tracker CSV, handoff tab, prediction log, fit score, your facts file, message templates, interview notes, a ready-made `CLAUDE.md` |
| [guides/](guides/) | Running it on a schedule (with a timetable that has run for over a month); privacy checklist before you share your copy |
| [examples/sample-week.md](examples/sample-week.md) | A fictional student's week with this kit (in Chinese) |
| [skills/](skills/) | Two Claude skills: `cold-email-batch` and `linkedin-story-post` |

## The idea in three lines

1. **AI does the repetitive work, you make the calls.** Claude finds companies, looks up emails, drafts, schedules and keeps the books. You decide who gets what, and when.
2. **Every fact comes from a list you confirmed.** No invented experience, numbers or quotes.
3. **Everything is logged.** Tomorrow's Claude knows what happened today and never contacts the same company twice.
4. **When several Claudes work for you, the tracker is the only shared memory.** One role replies to people; every other role writes to a handoff tab; one morning report sums it up. (Added December 2026, see [roles-and-handoff.md](workflows/roles-and-handoff.md).)

## What you need

- A Claude account (the desktop app's Code tab, or Projects on claude.ai)
- An email account (the workflow uses Outlook web as the example; Gmail works too)
- A LinkedIn account
- Optional: the Claude in Chrome extension, so Claude can operate web pages for you

No coding required.

## License

MIT. See [LICENSE](LICENSE).
