# Revue manuelle - Semgrep printed-request

## Identification
- Fichier : app/roundcube/program/actions/mail/get.php
- Ligne signalée : 46
- Règle : php.lang.security.injection.printed-request.printed-request
- CWE : CWE-79 (Cross-Site Scripting)
- Sévérité de la règle : ERROR
- Confiance Semgrep : MEDIUM

## Analyse
Le bloc signalé construit une réponse HTML dans le chemin _preload.

- L'URL est construite à partir des paramètres de requête.
- La méthode rcmail::url() encode les noms et valeurs des paramètres avec urlencode().
- L'URL est ensuite passée à rcube::Q().
- rcube::Q() délègue l'échappement au traitement HTML strict de Roundcube.
- Le message affiché provient de gettext('loadingdata'), une traduction interne.

## Décision
Faux positif probable après revue manuelle.

Aucune injection XSS exploitable n'a été démontrée dans ce chemin.

## Réserve
Cette conclusion concerne uniquement le chemin analysé.
Une validation dynamique complémentaire reste nécessaire.
