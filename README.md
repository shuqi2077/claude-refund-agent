# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

An independent, open-source Agent Skill for Claude subscription refunds, account recovery, consumer advocacy and privacy complaints. The agent does the research and drafting so users can focus on getting their money and data back.

## What it does

- Routes Apple App Store and Google Play purchases through the appropriate store refund process. For direct website card payments, prioritizes an eligible chargeback after the merchant refuses or fails to resolve the refund request.
- Escalates rejected disputes through formal complaints to banks or payment providers, financial ombudsmen and competent authorities.
- Seeks human support, executive escalation, consumer mediation, BBB, state consumer protection offices, and local and international consumer and technology media in parallel.
- Helps with privacy access requests, review of account restrictions, data recovery and appropriate legal routes.
- Reuses existing evidence, avoids repeating failed steps, and provides copy-ready messages and direct contact routes.
- Includes 29 public case records, including successful, partial and unsuccessful outcomes. These are not 29 confirmed refunds.

## Quick start

Download and extract the project. Import the folder containing `SKILL.md` and `references/` into a compatible Agent Skills tool, or provide those files to your AI assistant. Installation varies by product. The skill instructions are in English and the agent responds in the user's language.

> Use the claude-refund-agent skill. My Claude account was suspended and my refund was refused. Identify my payment route, find actionable channels in parallel, and draft concise messages. Do not repeat steps I have already tried.

## Project files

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

## Privacy and contributions

The case library contains summaries of publicly available third-party records, not a private customer case history. No private user correspondence, account identifiers or payment credentials are packaged. Case summaries omit private contact details, and no screenshots or direct refund-image links are bundled. Source links are retained for verification; the external pages may identify their authors or contain information we cannot redact. This is data minimization, not a guarantee of full anonymity. Do not submit private records in public issues. Contributions with original public sources, corrected contacts and outcome updates are welcome.

Independent community project; not affiliated with or endorsed by Anthropic. Refunds are not guaranteed. Contacts and procedures may change. Installation across agent platforms has not been tested.

Original project instructions, templates and documentation: [MIT License](LICENSE). External sources and trademarks remain subject to their respective rights.
