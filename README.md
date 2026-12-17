<img src="./moonlight.svg" width="960" alt="Moonlight · Java 后端与 AI 应用">

## 关于我

我是 Moonlight，2027 届计算机本科生。我主要写 **Java 后端**，也做和业务系统打交道的 **Agent**。

实习时，我参与了券商保证金管理系统的开发。扩展协议配置时，我改了后端接口和数据库迁移脚本，让历史方案能继续使用；保存账户配置时，按账户 ID 只写入发生变化的记录，避免整批数据被重新覆盖。

同一段实习里，我也参与了企业微信 Agent 从 Dify 迁移到 LangGraph 的验证和调试。调试期权指令时，我对齐了 Agent 生成的参数和 Java 接口的入参，也处理了多轮对话中追踪记录重复累积的问题。做 **FlowMind** 时，我把这段经验用到了审批设计上：给模型输出定好格式和校验规则，把发布留给用户确认。

## FlowMind · 智能审批工作流

这是我的毕业设计。输入「请假超过三天需要部门负责人审批」，就能得到一份可编辑的表单和审批流程草稿。**LangGraph** 负责生成和校验，校验失败时重试；**Redis** 保留多轮修改的状态；用户确认发布后，由 **Flowable** 执行审批。

**[体验在线演示 ↗](https://flowmind.dpdns.org/process/form?demo=ai-form)**　·　[查看源码](https://github.com/Moonlight168/flowmind)　·　[架构图](https://github.com/Moonlight168/flowmind#系统架构)

<a href="https://github.com/Moonlight168/flowmind#演示图"><img src="https://raw.githubusercontent.com/Moonlight168/flowmind/main/assets/demos/ai-form-design.png" width="960" alt="FlowMind：左侧描述需求，右侧预览表单变更"></a>

## 技术笔记

[**个人博客 ↗**](https://codebyggbond.dpdns.org/)　·　[笔记源码](https://github.com/Moonlight168/blog)

记录 Java、数据库和部署实践。
