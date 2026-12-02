# Anthropic 每日简报 2026-12-03

> 共 **5** 篇中文摘录

---

### [在没有通用bug oracles的情况下查找逻辑bug](https://www.anthropic.com/research/finding-logic-bugs)

**来源**: Red Team

**发布日期**: 2026-12-02

**原文**: https://www.anthropic.com/research/finding-logic-bugs

**中文摘录**：

逻辑错误很少触发自动化工具检测到的故障。我们测试了四种使用 LLM 的方法来找到它们，发现最简单的方法效果最好。当软件的行为与控制其应如何工作的隐式规则 (即其不变式) 冲突时，就会发生逻辑错误。这些错误比平时更难发现，因为开发人员在他们可以用来找到它们的工具方面受到限制。大多数通用检测工具依赖于通用的 “bug oracles”-识别不正确程序行为的自动检查，如程序崩溃或错误访问内存。然而，逻辑错误通常不会导致这些类型的失败，这意味着它们需要不同的方法。

---

### [幸福和AI使用: 对2,000 Claude 个用户的研究](https://www.anthropic.com/research/wellbeing-ai-use)

**来源**: Anthropic Research

**发布日期**: 2026-12-02

**原文**: https://www.anthropic.com/research/wellbeing-ai-use

**中文摘录**：

我们研究了 Claude 用户的健康2,000与他们的AI使用有关。他们接触人工智能的方式往往比他们使用 Claude 的程度与幸福感更密切相关。AI对使用它的人有好处吗？类似的问题也被问到智能手机、视频游戏和社交媒体等技术 -- 通常是在它们已经广泛融入日常生活之后。我们有机会更早地研究AI的影响。这项研究是解决这个重大而新颖的问题的早期尝试。对早期技术的研究提供了一个起点。

---

### [在AWS上使用 Claude 进行构建的新方法](https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws)

**来源**: Claude Blog

**发布日期**: 2026-12-02

**原文**: https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws

**中文摘录**：

Amazon Bedrock的 Claude 托管代理和通过AWS AI工厂的 Claude 托管代理为AWS客户提供了关于 Claude 在何处运行以及由谁运营的新选择。Amazon Bedrock的 Claude 托管代理和通过AWS AI工厂的 Claude 托管代理为客户提供了更多构建代理和部署 Claude 的选择。

---

### [Claude Amazon Bedrock的托管代理](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock)

**来源**: Claude Blog

**发布日期**: 2026-12-02

**原文**: https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock

**中文摘录**：

团队可以在已与Amazon Bedrock的 Claude 托管代理一起使用的AWS治理控制下，使用 Claude 构建和部署代理。Claude 适用于Amazon Bedrock的托管代理现已推出公开预览版。Bedrock客户可以使用AWS管理的基础设施和数据处理构建自治代理。此版本为AWS客户提供了另一种使用 Claude 托管代理以及AWS上的 Claude 平台进行构建的方式 (在新选项卡中打开)。Claude 托管代理 (在新选项卡中打开) 是一套可组合的 API，用于大规模构建和部署代理，以及使长时间运行的代理投入生产的工具、安全控制和基础结构。线束被调整为 Claude, 因此工具调用、上下文处理和重试与模型的行为相匹配。

---

### [通过AWS AI工厂在本地运行 Claude](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)

**来源**: Claude Blog

**发布日期**: 2026-12-02

**原文**: https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories

**中文摘录**：

在由AWS构建和运营的基础设施上，在您自己的数据中心中访问 Claude 系列模型。

---
