# Revue de sécurité - OWASP ZAP Active Scan

## 1. Identification

- Application : Roundcube Webmail
- Version : 1.6.22
- Cible : http://webmail-app
- Outil : OWASP ZAP 2.17.1
- Type : Active Scan
- Date : 06/12/2026
- Rapport JSON : zap-full-report.json

## 2. Résultats

Total : 85 objets d'alertes retournés par l'API ZAP.

| Niveau | Nombre |
|---|---:|
| High | 0 |
| Medium | 5 |
| Low | 40 |
| Informational | 40 |

Ces nombres représentent les objets retournés par l'API, pas nécessairement des vulnérabilités distinctes.

## 3. Alertes Medium

### Content Security Policy (CSP) Header Not Set
- Occurrences : 4
- Impact potentiel : protection insuffisante contre certaines attaques XSS et injections de contenu.
- Correction proposée : définir une politique CSP adaptée aux ressources de Roundcube.

### HTTP Only Site
- Occurrences : 1
- Impact potentiel : communications non chiffrées.
- Correction proposée : configurer HTTPS avec un certificat TLS.

## 4. Alertes Low

- Cookie without SameSite Attribute : 1
- In Page Banner Information Leak : 2
- X-Powered-By Disclosure : 2
- Server Version Disclosure : 16
- Timestamp Disclosure : 6
- X-Content-Type-Options Header Missing : 13

Corrections proposées : renforcer les en-têtes HTTP, configurer les attributs des cookies et limiter les informations techniques exposées.

## 5. Alertes Informational

- Authentication Request Identified : 2
- GET for POST : 1
- Suspicious Comments : 10
- Modern Web Application : 2
- Session Management Response Identified : 1
- User Agent Fuzzer : 24

Ces observations nécessitent une interprétation et ne constituent pas automatiquement des vulnérabilités.

## 6. Conclusion

Le scan actif OWASP ZAP a terminé avec succès.

Aucune alerte High n'a été retournée. Cinq objets d'alertes Medium ont été identifiés, principalement liés à l'absence de CSP et à l'utilisation de HTTP.

Les résultats JSON sont conservés pour assurer la traçabilité. Aucune alerte n'a été supprimée et aucune modification du code source Roundcube n'a été effectuée pendant cette analyse.

Les corrections seront planifiées dans les étapes ultérieures du projet.
