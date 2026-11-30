# AI Job Search Kit

中文 | [English](README.en.md) | [网页版](https://hailey-studio.github.io/ai-job-search-kit/)

用 Claude 找实习的一套现成流程：冷邮件批处理、求职追踪表、LinkedIn 日常运营、每天查回复、约面试时间，以及一套"AI 不许替你乱发消息"的安全规则。

## 为什么做这个

我想要的实习，大多根本没有挂出来。我翻过亚洲 AI 公司的 360 个招聘帖，增长类岗位只占 7%；我关注的香港初创公司，几乎不用招聘网站。所以我开始直接给创始人写信。

这样更有效，但活也多了很多：找公司，在官网上确认邮箱，每封信写出具体的内容，附上对的文件，一周后跟进，同时还要维持 LinkedIn。大部分是重复劳动，也出过错：链接点不开，浏览器掉线后漏了一步。

于是我把重复的部分交给 Claude，每出一次错就写下一条规则。我最看重的一条是：任何发给具体某个人的消息，都要我先看过。早期我的自我介绍里有一句话说得比事实更满，我改了过来，「只用确认过的事实」也成了一条规则。

这套模板就是那个系统，去掉了我的个人信息。

---

## 这个仓库里有什么

| 文件 | 用途 |
|---|---|
| [GETTING_STARTED.md](GETTING_STARTED.md) | **从这里开始。** 写给不会写代码的人的上手指南，一步一步来 |
| [PROMPTS.md](PROMPTS.md) | 每一步都能直接复制粘贴的提示词 |
| [SAFETY_RULES.md](SAFETY_RULES.md) | 安全规则：哪些事 AI 可以自己做，哪些必须等你说"发" |
| [workflows/cold-email-batch.md](workflows/cold-email-batch.md) | 冷邮件批处理：找公司 → 去重 → 写信 → 附件 → 定时发送 → 核对 → 记录 |
| [workflows/daily-reply-check.md](workflows/daily-reply-check.md) | 每天查回复：邮箱、垃圾箱、各个求职网站的站内信 |
| [workflows/interview-scheduling.md](workflows/interview-scheduling.md) | 约面试 / coffee chat 时间的规则 |
| [workflows/linkedin-workflow.md](workflows/linkedin-workflow.md) | LinkedIn 每日运营：加人、评论、私信、发帖、记录 |
| [templates/job-tracker.csv](templates/job-tracker.csv) | 求职追踪表模板（可导入 Google Sheets / Excel） |
| [templates/status-values.md](templates/status-values.md) | 追踪表「状态」列的可选值 + 回复率统计公式 |
| [templates/prediction-log.csv](templates/prediction-log.csv) | 判断记录：发信前写下预测，一周后对答案 |
| [templates/my-facts.md](templates/my-facts.md) | 你的"已确认事实清单"，AI 只能用这里面的事实写东西 |
| [templates/linkedin-log.md](templates/linkedin-log.md) | LinkedIn 每日记录模板 |
| [templates/message-templates.md](templates/message-templates.md) | 冷邮件、跟进、感谢信、LinkedIn 私信的骨架 |
| [templates/CLAUDE.md](templates/CLAUDE.md) | 现成的长期指令，复制到文件夹里就生效 |
| [guides/scheduled-tasks.md](guides/scheduled-tasks.md) | 设成每天定时自动跑（只准备，不发送） |
| [guides/privacy-checklist.md](guides/privacy-checklist.md) | 想分享你自己的版本？先过这份隐私清单 |
| [examples/sample-week.md](examples/sample-week.md) | 示范：一个虚构学生用这套流程的一周 |
| [skills/](skills/) | 两个可以直接装进 Claude 的 skill：`cold-email-batch` 和 `linkedin-story-post` |

## 核心思路（三句话）

1. **AI 做重复劳动，你做判断。** 找公司、查邮箱、写草稿、排程、记账交给 Claude；发给谁、说什么、要不要回，由你拍板。
2. **所有事实只来自你确认过的清单。** AI 不许编经历、编数字、编引用。
3. **一切都留记录。** 每发一封信、每加一个人都进追踪表，第二天的 Claude 才知道昨天发生了什么，也不会重复联系同一家公司。

## 需要什么

- 一个 Claude 账号（建议用 Claude 桌面版的 Code 功能，或 claude.ai 的 Projects）
- 一个能发邮件的邮箱（流程里以 Outlook 网页版为例，Gmail 也行）
- 一个 LinkedIn 账号
- 可选：Claude 的浏览器扩展（Claude in Chrome），让 Claude 能替你操作网页

不需要会写代码。

## License

MIT，见 [LICENSE](LICENSE)。随便用、随便改。
