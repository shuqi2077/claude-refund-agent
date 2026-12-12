# Claude Refund Agent

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

Un Agent Skill indépendant et open source pour les remboursements d’abonnements Claude, la récupération de comptes, la défense des consommateurs et les réclamations relatives aux données personnelles. L’agent se charge des recherches et des brouillons.

## Fonctionnalités

- Parcours adaptés à l’App Store, à Google Play et aux paiements directs. Pour un paiement par carte sur le site, privilégier une contestation bancaire admissible après le refus ou l’absence de résolution par le commerçant.
- Après l’échec de cette contestation, réclamation formelle auprès de la banque ou du prestataire de paiement, puis recours aux médiateurs financiers et autorités compétentes.
- Démarches parallèles auprès du support humain, des dirigeants, des médiateurs de la consommation, du BBB, des services américains de protection des consommateurs et des médias spécialisés locaux et internationaux.
- Accès aux données, réexamen des suspensions, réclamations de confidentialité et voies de recours adaptées.
- Réutilisation des preuves, sans répéter les démarches infructueuses, avec messages prêts à envoyer et contacts directs.
- 29 cas publics, comprenant des succès, des résultats partiels et des échecs, et non 29 remboursements effectivement reçus.

## Démarrage rapide

Téléchargez et décompressez le projet. Importez le dossier contenant `SKILL.md` et `references/` dans un outil compatible Agent Skills ou fournissez-le à votre assistant IA. L’installation dépend du produit. Les instructions sont en anglais et l’agent répond dans la langue de l’utilisateur.

> Utilise claude-refund-agent. Mon compte Claude a été suspendu et mon remboursement refusé. Identifie le mode de paiement, cherche des recours parallèles et rédige des messages courts sans répéter mes démarches précédentes.

## Fichiers du projet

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

## Confidentialité et contributions

La bibliothèque résume des dossiers publics de tiers, sans historique privé, correspondance privée, identifiants de compte ni données de paiement. Les coordonnées personnelles, captures d’écran et liens directs vers des images de remboursement ne sont pas reproduits. Les sources publiques restent accessibles pour vérification et peuvent identifier leurs auteurs : il s’agit de minimisation des données, pas d’une anonymisation garantie. Ne publiez pas de données privées dans les issues. Les corrections et nouveaux cas sourcés sont bienvenus.

Projet indépendant, non affilié à Anthropic et non approuvé par cette société. Aucun remboursement garanti. Les contacts et procédures peuvent changer. Installation multiplateforme non testée.

Instructions, modèles et documentation originaux : [licence MIT](LICENSE). Les sources externes et marques conservent leurs droits respectifs.
