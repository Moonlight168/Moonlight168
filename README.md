<img src="./moonlight.svg" width="960" alt="Moonlight · Java 后端与 AI 应用">

## 关于我

我是 Moonlight，2027 届计算机本科生，主要写 **Java 后端**。实习时参与了一个运行在企业微信里的 Agent，用 **LangGraph** 把用户的指令接到业务接口。

**FlowMind** 是我的毕业设计。我想用它弄明白一件事：模型生成的东西，怎么接进一套真正跑业务的系统？我让 LangGraph 生成表单和审批配置，规则校验过不了就重试；用户补充需求时，从 Redis 里接着上一次的状态改。用户确认发布后，再由 Flowable 执行审批。

## FlowMind · 智能审批工作流

从一句「请假超过三天需要部门负责人审批」开始，FlowMind 可以先搭好表单和审批路径，再让人预览、调整并发布。

**[体验在线演示 ↗](https://flowmind.dpdns.org/process/form?demo=ai-form)**　·　[查看源码](https://github.com/Moonlight168/flowmind)　·　[架构图](https://github.com/Moonlight168/flowmind#系统架构)

<a href="https://github.com/Moonlight168/flowmind#演示图"><img src="https://raw.githubusercontent.com/Moonlight168/flowmind/main/assets/demos/ai-form-design.png" width="960" alt="FlowMind：左侧描述需求，右侧预览表单变更"></a>

## 技术笔记

[**个人博客 ↗**](https://codebyggbond.dpdns.org/)　·　[笔记源码](https://github.com/Moonlight168/blog)

记录 Java、数据库和部署实践。
