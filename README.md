<img src="./moonlight.svg" width="960" alt="Moonlight · Java 后端与 AI 应用">

## 关于我

我是 Moonlight，2027 届计算机本科生。我主要写 **Java 后端**，也做和业务系统打交道的 **Agent**。

实习时，我参与了券商保证金管理系统的 Java 后端开发，重构协议表并编写 SQL 迁移脚本，兼容历史方案。

做企业微信里的交易 Agent 时，我主要做评测和排障：用 Langfuse 追踪调用链、回放单个节点，再用 6 个评分器批量筛出需要人工复核的用例。那段实习也让我开始关注提示词版本怎么管、改完怎么验证。做 **FlowMind** 时，我把生成、规则校验和失败重试拆成独立步骤，方便逐步检查输出。

## FlowMind · 智能审批工作流

这是我的毕业设计。输入「请假超过三天需要部门负责人审批」，就能得到一份可编辑的表单和审批流程草稿。**LangGraph** 负责生成和校验，校验失败时重试；**Redis** 保留多轮修改的状态；用户确认发布后，由 **Flowable** 执行审批。

**[体验在线演示 ↗](https://flowmind.dpdns.org/process/form?demo=ai-form)**　·　[查看源码](https://github.com/Moonlight168/flowmind)　·　[架构图](https://github.com/Moonlight168/flowmind#系统架构)

<a href="https://github.com/Moonlight168/flowmind#演示图"><img src="https://raw.githubusercontent.com/Moonlight168/flowmind/main/assets/demos/ai-form-design.png" width="960" alt="FlowMind：左侧描述需求，右侧预览表单变更"></a>

## 技术笔记

[**个人博客 ↗**](https://codebyggbond.dpdns.org/)　·　[笔记源码](https://github.com/Moonlight168/blog)

记录 Java、数据库和部署实践。
