# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Claude のサブスクリプション返金、アカウント復旧、消費者保護、プライバシーに関する苦情申立てを支援する、独立したオープンソースの Agent Skill です。調査や文面の作成をエージェントが担当します。

## 機能

- Apple App Store、Google Play、公式サイトの決済方法ごとに返金経路を案内。公式サイトでのカード決済では、事業者が返金を拒否した場合や解決しない場合、適用可能なチャージバックを優先します。
- チャージバックが拒否された場合は、金融機関への正式な苦情申立て、金融オンブズマンや管轄機関への相談を支援します。
- 人間のサポート担当者、経営陣、消費者調停機関、BBB、米国各州の消費者保護機関、国内外の消費者・テクノロジーメディアへの連絡を並行して検討します。
- 個人データへのアクセス請求、アカウント停止の再審査、プライバシー苦情、適切な法的救済を支援します。
- 既存の証拠を再利用し、失敗済みの手順を繰り返さず、すぐに使える文面と連絡先を提示します。
- 成功・部分的解決・未解決を含む29件の公開事例を収録。29件すべてが入金確認済みの返金ではありません。

## クイックスタート

ダウンロードして解凍し、`SKILL.md` と `references/` を含むフォルダを対応する Agent Skills ツールにインポートするか、AI アシスタントに提供してください。インストール方法は製品ごとに異なります。指示は英語ですが、エージェントは利用者の言語で回答します。

> claude-refund-agent を使ってください。Claude のアカウントが停止され、返金を拒否されました。決済方法に応じて並行して進められる手段を探し、短い文面を作成してください。試した手順は繰り返さないでください。

## プロジェクトファイル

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

## プライバシーと貢献

事例集は第三者の公開情報を要約したもので、非公開の個人事例、メール、アカウント識別子、決済情報は含みません。個人の連絡先、スクリーンショット、返金画像への直接リンクも転載しません。検証のため公開元のリンクは残しており、外部ページでは投稿者が特定される可能性があります。完全な匿名化を保証するものではありません。公開 Issue に個人情報を投稿しないでください。公開情報に基づく事例や訂正を歓迎します。

Anthropic とは無関係の独立プロジェクトで、返金は保証されません。連絡先や手続きは変更される場合があります。各プラットフォームでのインストールは未検証です。

独自の指示、テンプレート、文書は [MIT ライセンス](LICENSE)。外部情報と商標にはそれぞれの権利が適用されます。
