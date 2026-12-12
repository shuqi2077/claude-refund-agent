# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Um Agent Skill independente e de código aberto para reembolsos do Claude, recuperação de contas, defesa do consumidor e reclamações de privacidade. O agente realiza as pesquisas e prepara as mensagens.

## Funcionalidades

- Percursos de reembolso para Apple App Store, Google Play e pagamentos diretos. Em pagamentos com cartão no site, prioriza uma contestação elegível (chargeback) depois de o fornecedor recusar ou não resolver o pedido.
- Após a recusa do chargeback, reclamação formal ao banco ou prestador de pagamentos e recurso às entidades financeiras competentes.
- Contactos paralelos com apoio humano, executivos, mediadores de consumo, BBB, órgãos estaduais dos EUA e meios de comunicação locais e internacionais de tecnologia e defesa do consumidor.
- Pedidos de acesso a dados, revisão de suspensões, reclamações de privacidade e vias legais adequadas.
- Reutiliza provas, evita repetir tentativas infrutíferas e oferece mensagens prontas e contactos diretos.
- 29 casos públicos com resultados positivos, parciais e negativos, não 29 reembolsos recebidos e confirmados.

## Início rápido

Descarregue e extraia o projeto. Importe a pasta com `SKILL.md` e `references/` numa ferramenta compatível com Agent Skills ou forneça-a ao assistente de IA. A instalação depende do produto. As instruções estão em inglês; o agente responde no idioma do utilizador.

> Usa claude-refund-agent. A minha conta Claude foi suspensa e o reembolso recusado. Identifica o meio de pagamento, procura ações paralelas e prepara mensagens breves sem repetir tentativas anteriores.

## Ficheiros do projeto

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

## Privacidade e contribuições

A biblioteca resume casos públicos de terceiros sem históricos privados, correspondência privada, identificadores de contas ou dados de pagamento. Não reproduz contactos pessoais, capturas de ecrã ou links diretos para imagens de reembolsos. As fontes públicas mantêm-se para verificação e podem identificar os autores: isto é minimização de dados, não anonimização garantida. Não publique dados privados em issues. São bem-vindas correções e novos casos com fontes públicas.

Projeto independente, sem afiliação ou aprovação da Anthropic. Não garante reembolsos. Os contactos e procedimentos podem mudar. Instalação multiplataforma não testada.

Instruções, modelos e documentação originais: [licença MIT](LICENSE). Fontes externas e marcas mantêm os respetivos direitos.
