# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Un Agent Skill indipendente e open source per rimborsi di Claude, recupero dell’account, tutela dei consumatori e reclami sulla privacy. L’agente svolge le ricerche e prepara i messaggi.

## Funzioni

- Percorsi di rimborso per Apple App Store, Google Play e pagamenti diretti. Per i pagamenti con carta sul sito, dare priorità a un chargeback ammissibile dopo il rifiuto o la mancata soluzione del commerciante.
- Dopo un chargeback respinto, reclamo formale alla banca o al prestatore di servizi di pagamento e ricorso agli organismi finanziari competenti.
- Contatti paralleli con assistenza umana, dirigenti, organismi di conciliazione, BBB, autorità statali statunitensi e media locali e internazionali dedicati a tecnologia e consumatori.
- Richieste di accesso ai dati, riesame delle sospensioni, reclami privacy e rimedi legali appropriati.
- Riutilizza le prove, evita di ripetere tentativi falliti e fornisce messaggi pronti e contatti diretti.
- 44 casi pubblici con esiti positivi, parziali e negativi; non sono 44 rimborsi effettivamente ricevuti.

## Avvio rapido

Scarica ed estrai il progetto. Importa la cartella con `SKILL.md` e `references/` in uno strumento compatibile con Agent Skills oppure forniscila all’assistente AI. L’installazione dipende dal prodotto. Le istruzioni sono in inglese; l’agente risponde nella lingua dell’utente.

> Usa claude-refund-agent. Il mio account Claude è stato sospeso e il rimborso negato. Individua il canale di pagamento, cerca percorsi paralleli e scrivi messaggi brevi senza ripetere i tentativi già fatti.

## File del progetto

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

## Privacy e contributi

La raccolta riassume casi pubblici di terzi senza cronologie private, corrispondenza privata, identificativi di account o dati di pagamento. Non riproduce recapiti personali, screenshot o link diretti a immagini di rimborsi. Le fonti pubbliche restano collegate per verifica e possono identificare gli autori: è minimizzazione dei dati, non anonimizzazione garantita. Non pubblicare dati privati nelle issue. Sono graditi nuovi casi con fonti pubbliche e correzioni.

Progetto indipendente, non affiliato né approvato da Anthropic. Nessuna garanzia di rimborso. Contatti e procedure possono cambiare. Installazione multipiattaforma non testata.

Istruzioni, modelli e documentazione originali: [licenza MIT](LICENSE). Fonti esterne e marchi mantengono i rispettivi diritti.
