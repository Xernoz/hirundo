# Hirundo

Client mail européen pour Windows : vos mails restent sur votre ordinateur.

Ce dépôt sert seulement à distribuer l'application : installeurs et mises à jour. Le code source n'est pas ici.

## Télécharger

[Télécharger Hirundo pour Windows](https://github.com/Xernoz/hirundo/releases/latest/download/Hirundo-Setup.exe) (Windows 10 et 11, 64 bits).

Windows peut afficher « Windows a protégé votre ordinateur » : l'installeur n'a pas encore de certificat de signature Windows. Cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

## Ce que fait Hirundo

- Lit vos mails chez votre fournisseur actuel (IMAP et SMTP) : rien ne passe par un serveur Hirundo.
- Base des mails chiffrée sur votre PC, avec une clé gardée par Windows.
- Bandeau contre les arnaques (fraude au président, faux expéditeurs, liens trompeurs).
- Agenda : vues jour, semaine, mois ; agendas CalDAV (Nextcloud, iCloud, Fastmail, mailbox.org, Infomaniak…) ; invitations ; créneaux libres à proposer dans un mail.
- Fiches clients : coordonnées, notes, étiquettes, historique des mails et des rendez-vous ; import et export vCard et CSV.
- Tâches : un mail transformé en tâche en un clic, date limite et rappel.
- Envoi programmé, rappels, relances des mails sans réponse, modèles de réponse.

## Mises à jour

Hirundo vérifie les nouvelles versions publiées ici. Une mise à jour ne s'installe que si sa signature Ed25519 correspond à la clé intégrée à l'application, et seulement quand vous cliquez sur « Redémarrer ».

Chaque version publiée contient :

| Fichier | Rôle |
|---|---|
| `Hirundo-Setup-<version>.exe` | installeur de cette version |
| `Hirundo-Setup.exe` | même installeur, nom fixe pour le lien de téléchargement |
| `Hirundo-Setup-<version>.exe.sig` | signature Ed25519 de l'installeur |
| `latest.yml`, `.blockmap` | informations lues par la mise à jour automatique |
