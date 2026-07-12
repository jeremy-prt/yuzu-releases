# Yuzu

Gestionnaire de mots de passe macOS, personnel et local-first. Le code est privé,
ce dépôt ne porte que les binaires.

**[Télécharger Yuzu.dmg](https://github.com/jeremy-prt/yuzu-releases/releases/latest/download/Yuzu.dmg)** · [Page de téléchargement](https://jeremy-prt.github.io/yuzu-releases/)

![Yuzu](screenshot.png)

## Sécurité

- Tout vit sur votre Mac, dans un seul fichier chiffré : `vault.yuzu` (AES-256-GCM).
  Ouvert en éditeur hexadécimal, il ne laisse rien lire.
- Le mot de passe maître n'est jamais stocké, nulle part. À chaque déverrouillage,
  il sert à dériver une clé (Argon2id, avec un sel aléatoire propre à votre coffre)
  qui déverrouille la clé de chiffrement des données.
- Un mauvais mot de passe donne une erreur générique : aucun indice ne fuite.
- Sauvegardes automatiques quotidiennes (7 gardées), chiffrées comme le coffre.
- Synchronisation entre Macs par iCloud Drive : seul le fichier chiffré transite.
  Aucun serveur tiers, aucun compte, aucune télémétrie.

## Installation

1. Ouvrir le `.dmg`, glisser **Yuzu** dans **Applications**.
2. Au premier lancement, macOS bloque l'app (signée avec un certificat local,
   inconnue d'Apple) et propose de la mettre à la corbeille. Cliquer « Terminé »,
   puis ouvrir **Réglages Système > Confidentialité et sécurité**, descendre tout
   en bas, cliquer **« Ouvrir quand même »** et confirmer. À faire une seule fois.

macOS 26 (Tahoe) minimum.
