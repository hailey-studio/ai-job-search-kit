# 上手指南（不会写代码也能用）

这份指南假设你从没写过代码，也没用过 GitHub。照着做，大约 1 小时能跑通第一批冷邮件。

---

想先看看用起来是什么样子？读 [examples/sample-week.md](examples/sample-week.md)，一个虚构学生的一周。

## 第 1 步：把这个仓库下载下来

1. 在本仓库页面点绿色的 **Code** 按钮 → **Download ZIP**。
2. 解压，放到桌面，文件夹名叫 `ai-job-search-kit`。

不需要安装 git，不需要命令行。

## 第 2 步：准备 Claude

二选一：

- **Claude 桌面版（推荐）**：下载安装 Claude 桌面 App，打开 **Code** 标签，选择刚才那个 `ai-job-search-kit` 文件夹。这样 Claude 能直接读写里面的文件。
- **claude.ai 网页版**：新建一个 Project，把本仓库里的 `.md` 文件和 `.csv` 文件上传到 Project 的知识库里。

如果你想让 Claude 帮你操作网页（发邮件、在 LinkedIn 上加人），再装一个 **Claude in Chrome** 浏览器扩展。不装也行，那就让 Claude 写好草稿，你自己复制粘贴发出去。

## 第 3 步：填你的事实清单（最重要的一步）

打开 [templates/my-facts.md](templates/my-facts.md)，把所有 `[方括号]` 换成你自己的信息：

- 你的名字、学校、年级、邮箱、作品集链接
- 你**真实做过**的事和**确认过**的数字
- 你**不想被提到**的话题

Claude 以后写的每一封信都只会用这份清单里的内容。清单越准确，信写得越像你。

> 不知道怎么写？直接对 Claude 说：「请一条一条问我问题，帮我填 my-facts.md」。

## 第 4 步：建追踪表

1. 打开 Google Sheets，新建一个表格。
2. 文件 → 导入 → 上传 [templates/job-tracker.csv](templates/job-tracker.csv)，选「替换当前工作表」。
3. 文件 → 导入 → 上传 [templates/prediction-log.csv](templates/prediction-log.csv)，这次选「插入新工作表」。
4. **把两个工作表改名**（双击底部的标签）：第一个改成 `目标公司`，第二个改成 `判断记录`。skill 和统计公式都按这两个名字找表，名字不对会找不到。
5. 把示例行删掉。

用 Excel 也可以，双击 CSV 就能打开。用桌面版 Claude 的话，直接让它维护这两个 CSV 文件也行。

## 第 5 步：装 skill（可选，但很省事）

`skills/` 文件夹里有两个 skill。skill 就是一份"操作说明书"，装好以后你只要说「跑一批冷邮件」，Claude 就会按说明书一步步做。

1. 先打开每个 `SKILL.md`，把里面的 `[方括号]` 换成你自己的信息（或者告诉 Claude「用 my-facts.md 帮我填好这两个 skill」）。
2. 安装：
   - 桌面版 / Claude Code：把 `skills/cold-email-batch` 和 `skills/linkedin-story-post` 两个文件夹复制到你电脑的 `~/.claude/skills/` 里（Mac 上在 Finder 里按 `Cmd+Shift+G`，粘贴 `~/.claude/skills/`）。
   - claude.ai：设置 → Capabilities → Skills，上传 skill 文件夹（打包成 zip）。

## 第 6 步：放进安全规则

[templates/CLAUDE.md](templates/CLAUDE.md) 是一份现成的长期指令，已经包含 [SAFETY_RULES.md](SAFETY_RULES.md) 里最重要的规则。把里面的 `[方括号]` 换掉，然后：

- 桌面版：把它复制到 `ai-job-search-kit` 文件夹的最外层（和 README.md 放在一起）；或者
- 网页版：把内容粘贴到 Project 的 **Instructions** 里。

这一步决定了 Claude 会不会在你没同意的情况下给人发消息。**不要跳过。**

## 第 7 步：跑第一批

对 Claude 说：

> 按 workflows/cold-email-batch.md 跑一批冷邮件，先找 10 家公司给我看，我确认后再写信。

接下来 Claude 会：给你一张公司清单 → 你挑 → 它写草稿给你看 → 你改 → 你说「发」→ 它定时发送并核对 → 更新追踪表。

不知道怎么开口？[PROMPTS.md](PROMPTS.md) 里每一步都有能直接复制的提示词，写信时可以参考 [templates/message-templates.md](templates/message-templates.md)。

## 之后每天

| 时间 | 做什么 | 对 Claude 说 |
|---|---|---|
| 早上 | 查回复 | 「按 daily-reply-check 查一下今天的回复」 |
| 有人回了 | 约时间 | 「按 interview-scheduling 帮我起草回复」 |
| 中午 | LinkedIn | 「按 linkedin-workflow 跑今天的 LinkedIn」 |
| 每周一次 | 跟进 + 对答案 | 「把超过跟进日期没回的公司列出来，顺便对一下判断记录」 |
| 有面试了 | 会前一页 + 会后笔记 | 「介绍一下 [公司] 和 [面试官]」，会后「把这段录音整理成面试笔记」 |

想更省事，可以让 Claude 设成每天定时任务，见 [guides/scheduled-tasks.md](guides/scheduled-tasks.md)。但**审批那一步永远是你**。

## 第 8 步（两周之后）：加任务之前先分工

一个对话 + 一个定时任务的时候不需要这步。想再加「每晚投网申」「半夜找公司」「校友内推」之前，先读 [workflows/roles-and-handoff.md](workflows/roles-and-handoff.md)，在追踪表里加一个「交接」页（模板 [templates/handoff.csv](templates/handoff.csv)），并且定下一条：**只有一个对话替你回人**。不然两个任务会回同一封信。然后按 [workflows/morning-report.md](workflows/morning-report.md) 把所有任务的结果合成每天一条早报。

## 常见问题

**Claude 说找不到我的文件？** 确认你在桌面版里选对了文件夹，或者在网页版 Project 里上传了文件。

**Claude 编了我没做过的事？** 指出来，然后让它把这条规则写进 my-facts.md 的「说法规则」一栏。清单写得越细，越少出错。

**浏览器扩展断了？** 重新连接后让 Claude「先检查已发送列表，看哪些已经发出去了」，再继续。
