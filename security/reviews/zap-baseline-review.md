# Revue manuelle - OWASP ZAP Baseline

## Identification

- Application : Roundcube Webmail
- URL cible : http://webmail-app
- Scanner : OWASP ZAP
- Type de scan : Baseline (analyse passive)
- URLs explorées : 28
- Rapport : zap-baseline-report.json

## 1. Résultats généraux

- FAIL : 0
- WARN : 15 dans la sortie console
- PASS : 53
- Alertes distinctes dans le rapport JSON : 18

Les alertes WARN ne constituent pas toutes des vulnérabilités exploitables. Elles nécessitent une analyse complémentaire.

## 2. Alerte Medium

### Content Security Policy (CSP) Header Not Set

- Risk : Medium
- Instances : 4
- Classification : à examiner
- Observation : certaines réponses HTTP ne contiennent pas d'en-tête CSP.

La CSP permet de limiter les sources de contenu autorisées par le navigateur et contribue à réduire certains risques XSS.

## 3. Alertes Low

### Cookie without SameSite Attribute
- Instances : 1
- Observation : le cookie de session détecté ne présente pas d'attribut SameSite.

### X-Content-Type-Options Header Missing
- Instances : 5
- Observation : l'en-tête de protection contre le MIME sniffing est absent.

### Server Leaks Version Information
- Instances : 5
- Observation : le serveur divulgue des informations de version dans l'en-tête HTTP Server.

### X-Powered-By Information Disclosure
- Instances : 2
- Observation : l'en-tête X-Powered-By expose des informations sur la technologie serveur.

### Permissions Policy Header Not Set
- Instances : 5
- Observation : aucune politique Permissions Policy n'est définie.

### Cross-Origin Security Headers
- COEP : 1 instance
- COOP : 1 instance
- CORP : 5 instances

Observation : plusieurs en-têtes de sécurité inter-origines sont absents ou invalides.

### Autres alertes Low
- Dangerous JS Functions : 1 instance
- In Page Banner Information Leak : 2 instances
- Timestamp Disclosure - Unix : 3 instances

## 4. Alertes informatives

Les alertes suivantes ont été signalées :

- Authentication Request Identified
- Information Disclosure - Suspicious Comments
- Modern Web Application
- Non-Storable Content
- Session Management Response Identified
- Storable and Cacheable Content

Ces éléments ne constituent pas nécessairement des vulnérabilités.

## 5. Conclusion

Le scan OWASP ZAP Baseline a terminé avec zéro FAIL et 15 catégories WARN dans la sortie console.

Une alerte Medium concerne l'absence de CSP.

Plusieurs alertes Low concernent les en-têtes HTTP, les cookies et la divulgation d'informations techniques.

Les résultats sont conservés pour analyse complémentaire.

Aucune modification du code source Roundcube ni suppression d'alerte n'a été effectuée.
