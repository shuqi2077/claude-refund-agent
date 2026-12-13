# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

獨立開源的 Agent Skill，協助 Claude 使用者追回訂閱費、恢復帳戶與資料，並處理消費者及隱私申訴。由 Agent 負責調查與撰寫文件，減少使用者的負擔。

## 功能

- 依 Apple App Store、Google Play 或官網付款分流退款。官網刷卡付款在商家拒絕或未處理退款後，優先考慮符合資格的信用卡或金融卡爭議款（Chargeback）。
- 爭議款處理失敗後，向金融機構正式申訴，再尋求金融評議機構或主管機關協助。
- 同時聯絡人工客服、企業高階主管、消費者調解組織、BBB、美國各州消費者保護單位，以及本地和國際科技與消費者權益媒體。
- 協助個人資料存取、停權審查、隱私申訴及適當的法律救濟。
- 重複利用已有證據，避免再次推薦失敗的途徑，提供可直接使用的信件和聯絡方式。
- 收錄44筆公開案例，包含成功、部分解決及未解決案例，並非44筆已入帳退款。

## 快速開始

下載並解壓縮，將含有 `SKILL.md` 和 `references/` 的資料夾匯入相容 Agent Skills 的工具，或提供給 AI 助理。安裝方法依產品而異。核心指令為英文，Agent 可依使用者語言回答。

> 使用 claude-refund-agent。我的 Claude 帳戶遭停權且退款被拒。依付款方式找出可同步進行的申訴管道，撰寫簡短信件，不要重複已嘗試的步驟。

## 專案檔案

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

## 隱私與貢獻

案例庫只整理公開第三方紀錄，不含私人案件紀錄、原始信件、帳戶識別資料或付款憑證。摘要不複製個人聯絡資料，不附截圖或直接退款圖片連結。保留公開原始來源供查證；外部頁面仍可能識別發文者，因此這是資料最小化，而非保證完全匿名。請勿在公開 Issue 中提交個人資料。歡迎提供有公開來源的案例及更正。

本專案獨立於 Anthropic，未獲其背書，不保證退款。聯絡方式與程序可能變動，尚未完成各平台安裝測試。

原創指令、範本及文件採用 [MIT 授權](LICENSE)，外部來源與商標仍受各自權利約束。
