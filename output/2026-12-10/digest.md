# Anthropic 每日简报 2026-12-10

> 共 **6** 篇中文摘录

---

### [多主体治理的政治经济学](https://www.anthropic.com/research/multi-agent-governance)

**来源**: Anthropic Research

**发布日期**: 2026-12-09

**原文**: https://www.anthropic.com/research/multi-agent-governance

**中文摘录**：

即使每个人的行为都很明智，AI代理组也可能一起失败。我们研究了集体行动的五个典型失败，其中四个在我们自己的系统中观察到，并测试了从 “多人系统” 的历史中得出的潜在缓解措施。安德鲁·霍尔，海伦·王，卡罗琳·邹，迈尔斯·麦凯恩，而深层的甘古里政治经济学是研究人类社会如何做出集体决策和自我管理的。该领域的一个基本观点是，有共同目标的人即使每个人都明智地行动，也会给团队带来不好的结果。在 Anthropic, 我们已经看到类似的集体失败出现在我们的内部多智能体系统中-其中AI智能体组在团队中合作，从几个到数千个。

---

### [查找并构建您的同事共享的工件](https://claude.com/resources/articles/explore-artifacts)

**来源**: Claude Blog

**发布日期**: 2026-12-09

**原文**: https://claude.com/resources/articles/explore-artifacts

**中文摘录**：

探索可帮助您的团队找到工件同事共享并制作自己的版本。它在web和桌面测试中，有一个新想法的公共页面。从今天开始，当同事使用 Claude 制作一些有用的东西并将其分享到浏览页面 (在新选项卡中打开) 时，您可以使用它或制作自己的版本，而不是从头开始。Team和Enterprise上的公司拥有自己的 “探索” 页面，任何人都可以浏览公共页面。Explore在web和桌面上处于beta阶段。默认情况下，它在Enterprise上处于关闭状态，并且公共页面在欧盟或英国不可用。神器是你通过向 Claude 描述它来制作的东西，比如仪表板或定价计算器。

---

### [让客服人员在等待工具时也能继续工作](https://claude.com/resources/articles/async-tools)

**来源**: Claude Blog

**发布日期**: 2026-12-09

**原文**: https://claude.com/resources/articles/async-tools

**中文摘录**：

异步工具让 Claude 在工具运行时继续工作。通常在消息 API, 也可在 Claude 托管代理中使用。今天，我们推出了异步工具，通常在消息 API 中提供。异步工具也可以在 Claude 托管代理中使用，这是公共beta版。使用异步工具，等待一个工具不再占用任务的其余部分，因此 Claude 可以在构建或测试运行完成时继续工作。如果没有异步工具，Claude 将等待每个工具调用的结果，然后再继续。使用异步工具，您的应用程序可以告诉 Claude 结果稍后，因此 Claude 可以继续进行其他工作。例如，假设您要求 Claude 运行一个20分钟的测试套件，并编写不相关的发行说明。

---

### [Claude 企业版支持Microsoft权限范围敏感度标签 (MIP)](https://claude.com/resources/articles/microsoft-purview-sensitivity-labels)

**来源**: Claude Blog

**发布日期**: 2026-12-09

**原文**: https://claude.com/resources/articles/microsoft-purview-sensitivity-labels

**中文摘录**：

将公司用于文件和电子邮件的分类应用于员工使用 Claude 的方式。Claude Enterprise现在支持Microsoft Purview sensitivity labels (MIP)，因此您可以将公司已用于文件和电子邮件的分类应用于员工使用 Claude 的方式。您可以在Microsoft 365连接器和 Claude for Microsoft 365中阻止带标签的内容，使用推理挂钩实时检查上载到聊天和项目的文件，并在合规性 API 中追溯查看已上载文件的标签。安全中心现在也可用于 Claude Enterprise，管理员可以通过测试版中的管理员 API 和合规性 API 查看其组织的连接器。所有者现在可以选择要阻止的Microsoft权限敏感度标签。

---

### [我们的PR每45天翻一番。以下是代码审查保持的方式。/claude.Dev博客](https://claude.dev/blog/our-prs-doubled-every-45-days)

**来源**: Claude Blog

**发布日期**: 2026-12-08

**原文**: https://claude.dev/blog/our-prs-doubled-every-45-days

**中文摘录**：

我们如何决定哪些更改需要人工审查员: 在 Claude 代码CLI和 Claude 应用程序中，回复下降了约3分之2%，而我们获得的更改数量是其他更改的七倍以上。我们打开PRs的速度比我们清除它们的速度快。变化正在堆积。我们看到人们开发了两种模式来应对这一挑战: 这不是 Anthropic 独有的问题。我们的客户一直在使用它，即使有人工智能代码审查。哈佛大学对655公司的一项研究发现，编码代理提高了拉取请求的数量，而从提交到批准的时间却增加了。而且，这些企业中有79%已经采用了人工智能代码审查工具。根据我的经验，仅添加AI reviewer是不够的。如果一个人仍然必须批准每个更改，那么人仍然是极限。

---

### [Unhbling代理线束/claude.Dev博客](https://claude.dev/blog/unhobbling-agent-harnesses)

**来源**: Claude Blog

**发布日期**: 2026-12-08

**原文**: https://claude.dev/blog/unhobbling-agent-harnesses

**中文摘录**：

代理线束需要平衡增加结构和摆脱 Claude 的方式。线束工程通常涉及添加结构，例如说明性指令，以修补模型限制或修复观察到的代理故障。但是，随着 Claude 变得更有能力，通过移除不再有用的结构来摆脱 Claude 的方式变得很重要 (图1)。本文指出了若干会制约前沿模型发展的线束反模式。我们还在claude-api技能中分享了两个命令，即harness-audit和prompt-audit，以帮助您找到并修复它们。Claude 在检查其工作和长期任务方面做得更好，这使昨天的最佳实践变成了今天的反模式。下面的补丁如今往往只增加了成本，却并未带来任何性能提升。

---
