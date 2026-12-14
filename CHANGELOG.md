# 更新记录

## 2026-12-14

一个多月实际使用后的第二版。第一版是一个对话 + 一两个定时任务；这一版是六个定时任务围着一张追踪表转，所以新增的大多是「几个 Claude 一起干活时怎么不出错」。

新增：
- `workflows/roles-and-handoff.md`：角色分工和追踪表里的「交接」页。只有一个角色回人；决定只在一个对话里说；所有角色动手前读交接页、做完写一行。
- `workflows/morning-report.md`：每天一条汇报。要你拍板的排最前（最多 12 条），低风险的按默认规则替你定，草稿全文放附录。
- `workflows/application-pack.md` + `templates/fit-score.md`：每晚自动投网申，0 到 100 的适配分，60 分以上才投，长期授权写清哪些表可以直接交。
- `workflows/company-deep-dig.md`：半夜补冷邮件库存，只记官网上写着的邮箱，库存够就少做，顺手写「小诊断」。
- `workflows/alumni-referrals.md` + `templates/alumni-referrals.csv` + `templates/invite-log.csv`：在目标公司找校友，不附消息的邀请，所有任务共用每周 100 个的上限。
- `workflows/interview-prep.md` + `templates/interview-notes.md`：会前一页「介绍一下」的固定顺序、日历里的准备卡、录音提醒、会后笔记当数据存。
- `templates/handoff.csv`：交接页模板。
- `SAFETY_RULES.md` 第 8 节「一对一回复的三道关」（先看原文并标出歧义、再看写全时间的终稿、只对这一版说「发」才发、发前查已发送箱）和第 9 节「长期授权清单」。
- `templates/message-templates.md`：冷邮件第二段的「小诊断」写法；第一条 LinkedIn 消息不约 15 分钟；先给价值再谈钱。
- `templates/my-facts.md`：发出前自查清单（8 条）。
- `guides/scheduled-tasks.md`：重写，附一套跑了一个多月的时间表、库存规则和改任务的规则。
- `templates/CLAUDE.md`：加了第 8、9 条铁律和「长期授权」一节。
- `PROMPTS.md`：分工和早报、网申、找公司、校友、面试的提示词。

没变的：事实只来自 my-facts.md；一对一消息必须你说「发」；MIT 许可。

## 2026-11-30

第一版：冷邮件批处理、每天查回复、约时间、LinkedIn 每日运营、追踪表和判断记录、安全规则、两个 skill、上手指南、示范周、网页版。
