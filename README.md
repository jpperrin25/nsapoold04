# Piscine SysAdmin — Day 04 : infrastructure applicative

Prolongement du Day 03 : déployer le backend, protéger l'administration et organiser les sauvegardes du serveur existant.

## Travail réalisé

- Déploiement du **backend Symfony** dans `/var/www/backend`, configuration de sa connexion MariaDB et intégration de l'API avec le frontend.
- Protection du panneau `/admin` avec **Apache Basic Auth**, sans modifier le code de l'application d'administration.
- Configuration de **nftables** pour limiter les flux aux services nécessaires ; correction des règles après retour de l'autograder.
- Création d'un script de sauvegarde de la base, avec archives compressées dans `/backup`.
- Planification des sauvegardes **toutes les heures avec Cron** sous root.
- Activation de **HTTPS pour l'administration**, avec un certificat autosigné.
- Conservation de points de restauration VirtualBox après validation.

## Vérifications et résultat

Tests de l'API, des accès anonymes et authentifiés, de HTTPS, des sauvegardes et du filtrage réseau. La persistance du pare-feu a été contrôlée après redémarrage. L'autograder Epitech a validé **6/6 achievements**.

**Outils :** Debian · Apache2 · Symfony · PHP · MariaDB · nftables · Bash · Cron · TLS · VirtualBox.

## À propos de ce dépôt

Ce dépôt résume un laboratoire pédagogique. Les VM, sauvegardes SQL, fichiers d'authentification et clés privées TLS ne sont pas versionnés.

**Auteur :** Jean-Philippe Perrin.
