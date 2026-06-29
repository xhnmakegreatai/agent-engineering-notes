# Agent Engineering Notes · 从零构建 Agent 学习导读

> 一份**中文学习导读 + 整理者自撰的实操手册**,围绕「从零搭一个能跑、可验证、不失控的 agent」
> 这条主线,把 Google × Kaggle《5-Day AI Agents Intensive》课程及配套白皮书的核心思想,
> 用自己的话综合提炼成可照着做的手册。

📦 **本仓库包含:**
- 📕 [`从零构建Agent技术手册.pdf`](./从零构建Agent技术手册.pdf) —— **整理者本人**撰写的中文综合手册(10 章),
  用自己的话提炼、点评,并在文末标注了所综合的来源。
- 📑 本 README —— 章节地图 + 指向官方原文的链接。

⚠️ **关于版权:** 本手册是整理者的**二次综合 / 学习导读**(评论、教育用途),用自己的语言转述并标注来源,
**不是对任何官方白皮书原文的复制或再分发**。其中涉及的概念、数据来自 **Google / Kaggle 及各原作者**,
版权归原作者;**想读权威原文,请走下方官方链接。**

---

## 这套知识在讲什么(一句话坐标系)

把工程角色从「写代码的人」升级为「**生产代码的工厂**」:你真正交付的不是代码,而是一套能反复
重生成代码、且**可验证、可集成、不失控**的规范与护栏。瓶颈早已从「写得快」转移到「下游能不能信」。

主线:`prompt → context → harness → loop`,贯穿 **BUILD · OPERATE · SCALE** 三段。

---

## 章节地图(我的提炼,非原文)

> 下面是按学习顺序梳理的**主题索引**;每条是我自己的一句话框定,帮助你决定先读哪块。具体内容请看官方原文。

| # | 主题 | 一句话:它要解决什么 |
|---|------|----------------------|
| 00 | 先建坐标系 | 角色从程序员 → 架构师;代码可丢弃,规范才是资产 |
| 01 | 规范驱动开发 (SDD) | 文档即事实来源;文档和代码不同步,AI 就会幻觉 |
| 02 | 工具层:**MCP** | 一次集成、处处可用——给 agent 接外部能力的标准协议 |
| 03 | 能力层:**Skills** | 教 agent「怎么做」,把可复用的做法沉淀成技能 |
| 04 | 协作层:**A2A** | 单 agent 扛不住时才拆成多 agent,别上来就分布式 |
| 05 | 护栏与零信任 | 给「永不睡觉的工具」装边界——权限、审批、可回滚 |
| 06 | **Loop** 层 | 让 agent 自己推进,而不是你一拍一拍地敲(业界尚有争议的新概念) |
| 07 | 质量评估与过程审计 | 那个「**能说不**」的环节:可证伪、可审计,而非自评高分 |
| 08 | 记忆与会话 | agent 记不记得住:context engineering / sessions / memory |
| 09 | 落地路径 | 从零到一条可执行的路:最小可跑 → 可验证 → 可上线 |
| 10 | 从原型到生产与规模化 | 让一个 agent 扛住很多人同时用(AgentOps + 通用分布式工程) |

---

## 官方原文 · Official Sources（请从这里获取权威内容）

这套知识来自 **Kaggle × Google 的两期 5-Day 课程**及其配套白皮书:

- **5-Day Gen AI Intensive Course with Google**(基础篇,2025）
  → https://www.kaggle.com/learn-guide/5-day-genai
- **5-Day AI Agents Intensive Course with Google**(智能体篇）
  → https://www.kaggle.com/learn-guide/5-day-agents
- **5-Day AI Agents: Intensive Vibe Coding Course With Google**(2026-06 期）
  → https://www.kaggle.com/competitions/5-day-ai-agents-intensive-vibecoding-course-with-google
- Google 官方公告：
  → https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-genai-intensive-course-vibe-coding-june-2026/

配套白皮书(本导读涉及的章节对齐它们,版权归 Google）：
- 《Agent Quality》（对齐第 07 章 · 质量评估）
- 《Context Engineering: Sessions & Memory》（对齐第 08 章 · 记忆与会话）
- 《Prototype to Production》（对齐第 10 章 Part 1 · AgentOps）

> 上述白皮书随 Kaggle 课程官方免费发布,请从课程页内获取最新版本。

---

## 关于来源的诚实提醒（沿用原整理者的声明精神）

本导读综合自几篇前瞻性的厂商技术文章(标注 2026 年):
- 第 06 章 **Loop 层**取自 *Loop Engineering*(Addy Osmani 于 2026-06 命名,引自 Peter Steinberger、Boris Cherny)——这是一个**正在成形、业界尚有争议**的概念(有人视为新抽象层,也有人讥为「戴帽子的 cron job」),**请当框架而非定论**。
- 第 07/08/10(Part 1)章分别对齐 Google《Agent Quality》《Context Engineering: Sessions, Memory》《Prototype to Production》。
- 第 10 章 Part 2(高并发 / 多租户)**大部分不是这些白皮书的内容**,而是通用分布式服务工程应用到 agent 上。
- 其中一些具体数字(性能差、任务变差比例、Stripe 每周 PR 数等)更应理解为**支撑论点的示例**,出处不一定可考。

---

## License

- 本仓库**整理者原创的文字**(手册正文、导读、章节框定、索引)采用 **CC BY 4.0**——可自由引用,注明出处即可。
- 手册中**转述 / 综合的概念与数据**,其原始权利归 **Google / Kaggle 及各原作者**;本手册仅做评论与教育性转述,
  **不复制、不再分发**官方白皮书原文,**权威原文请通过上方官方链接获取**。
- 若任何来源方认为某处转述超出合理引用范围,欢迎提 issue,会及时调整。
