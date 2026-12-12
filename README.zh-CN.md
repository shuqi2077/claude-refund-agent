# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

独立开源的 Agent Skill，帮助 Claude 用户追回订阅费、恢复账户和数据，并处理消费者及隐私投诉。调查和文书工作由 Agent 完成，减少用户的维权负担。

## 功能

- 根据 Apple App Store、Google Play 和官网支付分流退款。官网银行卡付款在商家拒绝或未解决退款后，优先尝试符合条件的银行拒付（Chargeback）。
- 拒付失败后，向银行或支付机构正式投诉，联系金融申诉专员及有管辖权的机构。
- 并行推进人工客服、高管、消费者调解、BBB、各州消费者保护部门及国内外科技和消费者权益媒体。
- 协助数据访问请求、封号审查、隐私投诉和适当的法律救济。
- 复用已有证据，不重复推荐失败渠道，提供可复制的邮件和直接联系方式。
- 收录29个公开案例，包括成功、部分解决和失败案例，并非29笔已到账退款。

## 快速开始

下载并解压，将包含 `SKILL.md` 和 `references/` 的文件夹导入兼容 Agent Skills 的工具，或将文件提供给 AI 助手。安装方法因产品而异。核心指令为英文，Agent 可按用户语言回答。

> 使用 claude-refund-agent。我的 Claude 账号被封，退款被拒。根据支付方式寻找可并行推进的维权渠道，提供简短邮件，不要重复我已尝试的步骤。

## 项目文件

- [`SKILL.md`](SKILL.md)
- [`references/payment-channels.md`](references/payment-channels.md)
- [`references/financial-complaints.md`](references/financial-complaints.md)
- [`references/privacy-complaints.md`](references/privacy-complaints.md)
- [`references/international-consumer-directory.md`](references/international-consumer-directory.md)
- [`references/us-state-consumer-offices.md`](references/us-state-consumer-offices.md)
- [`references/us-consumer-agency-playbook.md`](references/us-consumer-agency-playbook.md)
- [`references/anthropic-contacts.md`](references/anthropic-contacts.md)
- [`references/media-directory.md`](references/media-directory.md)
- [`references/case-and-resources.md`](references/case-and-resources.md)
- [`references/message-templates.md`](references/message-templates.md)

## 隐私与贡献

案例库仅整理公开第三方记录，不包含私人用户的案件时间线、原始邮件、账户标识或支付凭证。摘要不复制个人联系方式，不附截图或直接退款图片链接。保留原始公开链接便于核实；外部网页可能识别发帖者或包含无法由本项目删除的信息。因此属于信息最小化，而非保证完全匿名。请勿在公开 Issue 中提交个人资料。欢迎提供有公开来源的新案例、联系方式更正及结果更新。

本项目独立于 Anthropic，未获其背书，不保证退款。联系方式及程序可能变化，尚未完成各 Agent 平台的安装测试。

项目原创指令、模板及文档采用 [MIT 许可证](LICENSE)，外部资料及商标仍受各自权利约束。
