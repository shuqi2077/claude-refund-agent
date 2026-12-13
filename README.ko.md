# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Claude 구독 환불, 계정 복구, 소비자 권익 보호 및 개인정보 민원을 지원하는 독립 오픈소스 Agent Skill입니다. 에이전트가 조사와 문서 작성을 담당합니다.

## 기능

- Apple App Store, Google Play, 웹사이트 직접 결제에 맞는 환불 절차를 안내합니다. 웹사이트 카드 결제에서 판매자가 환불을 거부하거나 해결하지 못한 경우 적용 가능한 차지백을 우선합니다.
- 차지백 거부 후 금융기관에 정식 민원을 제기하고 금융분쟁 조정기관과 관할 기관을 찾습니다.
- 상담원, 경영진, 소비자 조정기관, BBB, 미국 주별 소비자 보호기관 및 국내외 소비자·기술 언론에 병행하여 연락할 방법을 찾습니다.
- 개인정보 열람, 계정 정지 재심사, 개인정보 민원 및 적절한 법적 구제 절차를 지원합니다.
- 기존 증거를 재사용하고 실패한 절차를 반복하지 않으며 바로 사용할 수 있는 메시지와 연락처를 제공합니다.
- 성공, 부분 해결, 미해결을 포함한 50건의 공개 사례를 수록합니다. 모두 실제 입금이 확인된 환불 사례는 아닙니다.

## 빠른 시작

프로젝트를 다운로드하고 압축을 푼 뒤 `SKILL.md`와 `references/`가 들어 있는 폴더를 Agent Skills 호환 도구에 가져오거나 AI 어시스턴트에게 제공하세요. 설치 방법은 제품별로 다릅니다. 지침은 영어로 작성되었으며 사용자의 언어로 답변합니다.

> claude-refund-agent를 사용해 주세요. Claude 계정이 정지되었고 환불이 거부되었습니다. 결제 방식에 맞는 병행 해결 경로를 찾고 짧은 메시지를 작성해 주세요. 이미 시도한 절차는 반복하지 마세요.

## 프로젝트 파일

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

## 개인정보 보호 및 기여

사례 모음은 공개된 제3자 기록을 요약한 것으로 비공개 사건 기록, 이메일, 계정 식별자, 결제 정보는 포함하지 않습니다. 개인 연락처, 스크린샷, 환불 이미지 직접 링크도 복제하지 않습니다. 검증을 위해 공개 원문 링크를 유지하므로 외부 페이지에서 작성자가 식별될 수 있습니다. 데이터 최소화 조치이며 완전한 익명화를 보장하지 않습니다. 공개 이슈에 개인정보를 올리지 마세요. 공개 출처가 있는 사례와 정정 내용을 환영합니다.

Anthropic과 제휴하거나 승인을 받은 프로젝트가 아니며 환불을 보장하지 않습니다. 연락처 및 절차는 변경될 수 있습니다. 플랫폼별 설치 테스트는 아직 수행하지 않았습니다.

자체 지침, 템플릿, 문서에는 [MIT 라이선스](LICENSE)가 적용됩니다. 외부 자료와 상표는 각각의 권리를 따릅니다.
