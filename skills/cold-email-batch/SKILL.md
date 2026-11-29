---
name: "cold-email-batch"
description: "Run one batch of internship cold emails for [Your Name]: check replies, find leads, dedupe against the tracker, draft, attach CV + portfolio, schedule, verify, and log."
---

# Cold email batch

Use this whenever [Your Name] asks for a batch of cold emails / 自荐邮件 / outreach to companies. Follow every step in order. Do not skip the checks; each one exists because something went wrong without it.

## Fixed facts (fill these in)

- Facts file: `templates/my-facts.md`. Every claim in an email must come from it. If it is missing something, ask.
- Sender: [your.email@example.com] ([Outlook web / Gmail], open in the browser)
- Attachments, ALWAYS both: `[YourName]_CV.pdf` and `[YourName]_Portfolio.pdf` (stored at: [path]). If either is missing, ask before drafting.
- Tracker: [link or path to the tracker], tab 目标公司 (columns: 公司, 状态, 岗位/切入点, 做什么, 远程, 报酬, 联系方式/投递渠道, 为什么适合你, 注意, 发送日期, 跟进日期, 见面礼思路) and tab 判断记录.
- Signature block: copy it from `templates/my-facts.md`.

## Rules

- Never invent experience, numbers or quotes. Only use facts from the facts file, worded the way the facts file words them.
- Never mention anything listed under 「不提」 in the facts file.
- Skip company types listed under 「不投」.
- Short and direct: 3 short paragraphs + one ask (a 15-minute chat). One concrete hook per company.
- Prefer a named person's email over hello@/info@. Note in the tracker when only a shared inbox exists.
- [Add your own naming rules here, e.g. which name to use on which platform.]

## Steps

0. **Check for replies first, every day.** Before any new outreach, run `workflows/daily-reply-check.md`: inbox (all tabs) plus Junk, and in-site messages on every job site listed in the facts file. One-on-one replies are shown to [Your Name] in full and sent only when they say 发 / "send".
1. **Read the tracker first.** Read columns 公司 and 状态 to get every company already contacted. Skip duplicates.
2. **Find leads** (target 10–20): job boards, company sites, press releases, funding news. For each, confirm a public email on the company's own site and record the source. Show the list (company, what they do, email, why it fits) and wait for [Your Name] to pick.
3. **Write the prediction** before sending: add a 判断记录 row (日期, 决定, 你的预测 = ask [Your Name], Claude 的预测, 依据, 对答案日期 = send date + 7 days).
4. **Draft each email** and show all drafts in full. Wait for approval.
5. **Build the drafts in the mail client**: To (type the address then `;` so it becomes a chip) → subject → body → signature. A compose deeplink does NOT fill Cc: click the Cc field, type the address and `;`, confirm the chip.
6. **Make every URL a clickable link before attaching or scheduling.** Pasted text stays plain. Click right after the last character of each URL and press Space so the client auto-links it, then screenshot and confirm every link is blue and underlined. If one stays plain, select it and use Insert link (Cmd/Ctrl+K).
7. **Attach both PDFs BEFORE scheduling.** Use "Attach file → Browse this computer". Do NOT use the option that uploads to cloud storage (that sends a link, not the file). Confirm both attachment chips appear.
8. **Schedule**: Send ▾ → Schedule send → wait for the dialog to load → [tomorrow 8:00 in the recipient's time zone, or the time set by the user] → Send.
9. **Verify** (mandatory): reload Drafts, confirm every email in the batch shows "Scheduled" AND a paperclip icon. List labels can be stale until reload. To fix one: open → cancel send → edit → reschedule.
10. **Sync the tracker** in the same turn: new rows with 状态 已排程, 发送日期, 跟进日期 (+7 days).
11. **Report**: a short table (company, address, hook), the prediction row, and what [Your Name] can do meanwhile.

## Follow-up (7 days later)

For rows with no reply past 跟进日期: one short reply on the same thread with a new angle or a small piece of work, then update 跟进日期 and 状态 已跟进. Fill 实际结果 and 差在哪 in 判断记录.
