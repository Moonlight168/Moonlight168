<img src="./moonlight.svg" width="960" alt="Moonlight · Java 后端与 AI 应用">

## 关于我

我是 Moonlight，2027 届计算机本科生。主要写 **Java 后端**，也做把大模型接进业务系统的工作。

在券商项目里改保证金协议时，我学到：配置改了，已有方案还得照常跑。做企业微信助手时，我也碰到过另一个问题：模型知道用户想干什么，还得把指令转换成后端能校验的参数。

我把这两点用到了 **FlowMind**：AI 生成的表单和审批路径先经过校验，用户看过、改过之后再发布；会话里的草稿不会直接影响正在运行的审批。

## FlowMind · 智能审批工作流

从一句「请假超过三天需要部门负责人审批」开始，FlowMind 可以先搭好表单和审批路径，再让人预览、调整并发布。流程由 **Flowable** 执行，生成和校验交给 **LangGraph**。

**[体验在线演示 ↗](https://flowmind.dpdns.org/process/form?demo=ai-form)**　·　[查看源码](https://github.com/Moonlight168/flowmind)　·　[架构图](https://github.com/Moonlight168/flowmind#系统架构)

<a href="https://github.com/Moonlight168/flowmind#演示图"><img src="https://raw.githubusercontent.com/Moonlight168/flowmind/main/assets/demos/ai-form-design.png" width="960" alt="FlowMind：左侧描述需求，右侧预览表单变更"></a>

## 技术笔记

[**个人博客 ↗**](https://codebyggbond.dpdns.org/)　·　[笔记源码](https://github.com/Moonlight168/blog)

记录 Java、数据库和部署实践。
