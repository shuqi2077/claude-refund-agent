# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Ein unabhängiger, quelloffener Agent Skill für Claude-Abonnementerstattungen, Kontowiederherstellung, Verbraucherschutz und Datenschutzbeschwerden. Der Agent übernimmt Recherche und Entwürfe.

## Funktionen

- Erstattungswege für Apple App Store, Google Play und Direktzahlungen. Bei Kartenzahlungen auf der Website nach einer erfolglosen Erstattungsanfrage vorrangig ein zulässiges Chargeback prüfen.
- Nach abgelehnten Kartenreklamationen formelle Beschwerden bei Banken oder Zahlungsdienstleistern sowie zuständige Finanzombudsstellen und Behörden finden.
- Menschlichen Support, Unternehmensleitung, Verbraucherschlichtung, BBB, US-Verbraucherschutzstellen und lokale sowie internationale Verbraucher- und Technologiemedien parallel ansprechen.
- Unterstützung bei Datenauskunft, Kontosperren, Datenschutzbeschwerden und geeigneten Rechtswegen.
- Vorhandene Nachweise wiederverwenden, gescheiterte Schritte nicht wiederholen, kurze Nachrichten und direkte Kontaktwege bereitstellen.
- 50 öffentliche Fallberichte, darunter erfolgreiche, teilweise gelöste und erfolglose Fälle; nicht 50 bestätigte Zahlungseingänge.

## Schnellstart

Projekt herunterladen und entpacken. Den Ordner mit `SKILL.md` und `references/` in ein kompatibles Agent-Skills-Tool importieren oder dem KI-Assistenten bereitstellen. Die Installation hängt vom Produkt ab. Die Anweisungen sind auf Englisch; der Agent antwortet in der Sprache des Nutzers.

> Nutze claude-refund-agent. Mein Claude-Konto wurde gesperrt und die Erstattung abgelehnt. Ermittle den Zahlungsweg, suche parallele Handlungsmöglichkeiten und formuliere kurze Nachrichten. Wiederhole keine bereits erfolglosen Schritte.

## Projektdateien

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

## Datenschutz und Mitarbeit

Die Fallbibliothek fasst öffentliche Berichte Dritter zusammen. Private Fallverläufe, Korrespondenz, Kontokennungen und Zahlungsdaten sind nicht enthalten. Persönliche Kontaktdaten, Screenshots und direkte Links zu Erstattungsbildern werden nicht übernommen. Öffentliche Quellen bleiben zur Überprüfung verlinkt und können ihre Verfasser identifizieren: Datenminimierung ist keine vollständige Anonymisierung. Bitte keine privaten Daten in öffentlichen Issues posten. Beiträge mit öffentlichen Quellen und Korrekturen sind willkommen.

Unabhängiges Projekt ohne Verbindung oder Unterstützung durch Anthropic; keine Erstattungsgarantie. Kontakte und Verfahren können sich ändern. Plattformübergreifende Installation noch nicht getestet.

Eigene Anweisungen, Vorlagen und Dokumentation: [MIT-Lizenz](LICENSE). Externe Quellen und Marken unterliegen ihren jeweiligen Rechten.
