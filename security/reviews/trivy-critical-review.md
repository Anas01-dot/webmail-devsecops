# Revue manuelle - Trivy CRITICAL

## Identification
- Image : roundcube/roundcubemail:1.6.22-apache
- Système : Debian GNU/Linux 13 (Trixie)
- Scanner : Trivy 0.77.0
- Sévérité analysée : CRITICAL

## 1. CVE-2026-6653 - libxml2

- Paquet : libxml2
- Version installée : 2.12.7+dfsg+really2.9.14-2.1+deb13u3
- Statut Trivy : affected
- Version corrigée : non indiquée
- Classification : vulnérabilité à traiter
- Observation : le paquet est réellement présent dans l'image.
  Debian Trixie ne propose pas actuellement de version candidate
  plus récente dans les dépôts configurés.

## 2. CVE-2026-139281 - linux-libc-dev

- Version installée : 6.12.118-1
- Statut Trivy : affected
- Classification : vérification complémentaire nécessaire
- Observation : linux-libc-dev contient des en-têtes Linux.
  Le conteneur utilise le noyau WSL2 de l'hôte :
  6.18.58.1-microsoft-standard-WSL2.

## 3. CVE-2026-143060 - linux-libc-dev

- Version installée : 6.12.118-1
- Statut Trivy : affected
- Classification : vérification complémentaire nécessaire
- Observation : même contexte que CVE-2026-139281.
  Le paquet détecté est un paquet d'en-têtes et non le noyau
  exécuté par le conteneur.

## 4. CVE-2026-143150 - linux-libc-dev

- Version installée : 6.12.118-1
- Statut Trivy : affected
- Classification : vérification complémentaire nécessaire
- Observation : même contexte que les autres alertes
  associées à linux-libc-dev.
## 5. Analyse de l'image MariaDB

- Image : mariadb:11
- Scanner : Trivy 0.77.0
- Sévérités analysées : HIGH et CRITICAL
- Nombre de vulnérabilités détectées : 26
- HIGH : 25
- CRITICAL : 1

Les 26 vulnérabilités concernent le binaire :
/usr/local/bin/gosu

- Composant identifié : Go standard library
- Version détectée : 1.24.6
- CVE critique : CVE-2025-68121
- Version corrigée indiquée : 1.24.13 / 1.25.7 / 1.26.0-rc.3

Observation :
Les alertes concernent le composant gosu présent dans
l'image MariaDB et non directement le moteur de base
de données MariaDB.

Une vérification de la disponibilité d'une image corrigée
sera nécessaire avant toute modification.

## 6. Analyse du scan filesystem

- Scanner : Trivy 0.77.0
- Scanners activés : vuln, misconfig, secret
- Résultat : aucun élément dans le tableau Results.

Observation :
Ce résultat ne permet pas de conclure que le dépôt
ne contient aucune vulnérabilité ou mauvaise configuration.

Une vérification de la couverture du scan filesystem
sera nécessaire.

## Conclusion générale

Les analyses Trivy ont identifié des vulnérabilités
dans les images Roundcube et MariaDB.

Les alertes CRITICAL de Roundcube ont été conservées
pour analyse complémentaire.

Les alertes MariaDB concernent le composant gosu.

Le scan filesystem nécessite une amélioration de sa
couverture.

Aucune vulnérabilité n'a été supprimée ou ignorée
automatiquement.
