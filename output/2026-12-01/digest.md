# Anthropic 每日简报 2026-12-01

> 共 **3** 篇中文摘录

---

### [查找并修复服务器固件中存在18年的漏洞](https://www.anthropic.com/research/server-firmware-vulnerability)

**来源**: Red Team

**发布日期**: 2026-11-30

**原文**: https://www.anthropic.com/research/server-firmware-vulnerability

**中文摘录**：

通过使用内部研究模型，我们发现并帮助修补了EDK II中存在18年的漏洞，EDK II是支持大多数服务器固件的开源项目。在这里，我们解释了这个漏洞是如何工作的，谁可以利用它，以及为什么修复可能需要几个月才能到达部署的机器。在9月初，我们使用了一个未发布的内部研究模型来分析EDK II中的网络代码，EDK II是一个支持大多数服务器固件的开源项目，并发现了一个安全漏洞，CVE-2026-97631。我们的团队在受控实验室环境中重现了参考固件上的漏洞，并使用测试工具确认了代码执行。除了这些发现之外，Claude 还开发了一个补丁，我们的团队在披露过程中验证了该补丁并与EDK II的维护人员共享。

---

### [Claude 项目现在处于团队和企业计划的测试阶段](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)

**来源**: Claude Blog

**发布日期**: 2026-11-30

**原文**: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise

**中文摘录**：

Claude 项目处于团队和企业计划的测试阶段，因此成员可以使用 Claude 运行更大的项目，从研究和文档到代码。我们将重新设计的项目体验 (在新选项卡中打开) 引入团队和企业计划。每个项目都会为您提供一次对话，否则您将需要进行几次聊天，从研究和文档到代码。发送 Claude 每一个询问和修复，因为它涉及到你，它排序每一个到自己的线程 (在新选项卡中打开)，并并行运行它们。新的工作建立在项目已经知道的基础上，所以你做出的决定会继续下去。你看到什么完成了，什么需要你在一个地方。Claude 项目可在web、桌面和移动应用程序中运行，因此您可以从计算机或手机引导任何线程。

---

### [经过验证的美国公共部门网络防御者现在可以使用AWS GovCloud中的 Claude Mythos查找并修复隐藏的漏洞](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud)

**来源**: Claude Blog

**发布日期**: 2026-11-30

**原文**: https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud

**中文摘录**：

经过验证的公共部门安全团队现在可以使用AWS GovCloud (美国) 中提供的 Claude Mythos 5.2、 Opus 5.5和 Sonnet 5.5进行网络防御。经过验证的美国公共部门安全团队现在可以使用AWS GovCloud (美国) 中提供的 Claude Mythos 5.2、 Opus 5.5和 Sonnet 5.5进行网络防御。

---
