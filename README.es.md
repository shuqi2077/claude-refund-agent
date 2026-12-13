# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Un Agent Skill independiente y de código abierto para reembolsos de Claude, recuperación de cuentas, defensa del consumidor y reclamaciones de privacidad. El agente realiza la investigación y prepara los mensajes.

## Funciones

- Vías de reembolso para Apple App Store, Google Play y pagos directos. Para pagos con tarjeta en la web, prioriza un contracargo admisible tras el rechazo o la falta de solución del comerciante.
- Tras el rechazo del contracargo, reclamación formal al banco o proveedor de pagos y recurso ante el defensor financiero u organismo competente.
- Escalamiento paralelo al soporte humano, directivos, mediadores de consumo, BBB, oficinas estatales estadounidenses y medios de tecnología y consumo nacionales e internacionales.
- Solicitudes de acceso a datos, revisión de suspensiones, reclamaciones de privacidad y vías legales apropiadas.
- Reutiliza pruebas, evita repetir pasos fallidos y ofrece mensajes listos para enviar y contactos directos.
- 44 casos públicos con resultados positivos, parciales y negativos; no son 44 reembolsos confirmados.

## Inicio rápido

Descarga y descomprime el proyecto. Importa la carpeta con `SKILL.md` y `references/` en una herramienta compatible con Agent Skills o entrégala a tu asistente de IA. La instalación depende del producto. Las instrucciones están en inglés y el agente responde en el idioma del usuario.

> Usa claude-refund-agent. Suspendieron mi cuenta de Claude y rechazaron mi reembolso. Identifica la vía de pago, busca acciones paralelas y redacta mensajes breves sin repetir lo que ya intenté.

## Archivos del proyecto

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

## Privacidad y contribuciones

La biblioteca resume casos públicos de terceros sin historiales privados, correspondencia privada, identificadores de cuenta ni datos de pago. No reproduce contactos personales, capturas ni enlaces directos a imágenes de reembolsos. Los enlaces a fuentes públicas se conservan para verificar y pueden identificar a sus autores: esto minimiza datos, pero no garantiza anonimato total. No publiques datos privados en issues. Se agradecen correcciones y casos con fuentes públicas.

Proyecto independiente, sin afiliación ni respaldo de Anthropic. No garantiza reembolsos. Los contactos y procedimientos pueden cambiar. Instalación multiplataforma no probada.

Instrucciones, plantillas y documentación originales: [licencia MIT](LICENSE). Las fuentes externas y marcas conservan sus derechos.
