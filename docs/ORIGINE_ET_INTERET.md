# Origine et intérêt du projet

> Retour à l'accueil du dépôt : [`../README.md`](../README.md)

---

## 1. Origine du projet

> *Section dédiée à personnaliser avec votre propre parcours.*

- **Contexte personnel :** *(À compléter — par exemple : parcours en administration système, SOC, Blue Team ou préparation d'un lab de détection.)*
- **Déclencheur du projet :** *(À compléter — pourquoi avoir décidé de structurer ce cours sous forme de séquence progressive et de le publier en open source.)*
- **Sources d'inspiration :** Retours d'expérience et références pédagogiques mobilisées dans le parcours (notamment Adam Goss, CipherNest, Cyber Studies, BlueTeam Stories, Universidade Virtual do Paraná, SOCDemystified, Picus Security, CyberJess, Security Onion, InfoSec Pandey, Dylan Schleinkofer, Rajneesh Gupta et EC-Council).

---

## 2. Intérêt du projet : pourquoi le *Detection Engineering* ?

Dans de nombreuses organisations, la surveillance de sécurité repose encore sur l'activation de règles génériques fournies par défaut par un éditeur. Cette approche entraîne deux conséquences majeures documentées dans le [Cours 1](../cours-01/cours-01.md) :

1. **La surcharge d'alertes (*alert overload*) :** jusqu'à 10 000 à 20 000 alertes par jour, générant une fatigue d'alerte chez les analystes.
2. **Un temps de présence silencieux élevé (*dwell time*) :** jusqu'à 312 jours sans détection efficace, notamment face aux techniques *Living off the Land* (*LotL* / *LOLbins*) qui détournent des outils légitimes du système.

Ce projet vise à passer d'une logique d'empilement de règles isolées à une démarche d'ingénierie fondée sur :
- une **télémétrie ciblée** (réseau, endpoint, applicatif, cloud ; notamment Sysmon sous Windows) ;
- une **logique comportementale et relationnelle** (chaînes Parent-Enfant, corrélation séquentielle, normalisation face à l'obfuscation) ;
- le **découplage agnostique** entre la description du comportement (**Sigma**) et le langage d'interrogation du SIEM ;
- le **Detection-as-Code** (versioning, tests, *tuning* documenté via `falsepositives:` et interfaces opérationnelles avec les équipes IT).

---

## 3. Pourquoi une approche par séquence cognitive ?

Plutôt qu'un manuel encyclopédique lu passivement, chaque module est structuré **par couches cognitives** pour favoriser la compréhension causale et la rétention à long terme :

1. **Amorçage (*Priming*) :** partir d'un problème opérationnel concret et formuler sa propre hypothèse (*Maybe Mapping*) avant de voir la théorie.
2. **Principes causaux :** poser un nombre restreint de principes à fort pouvoir de déduction, illustrés par une analogie critique.
3. **Manipulation pratique :** trier des journaux bruts (Windows et Linux), tester les limites d'une règle face à des contournements (*Curveball*), puis rédiger sa logique en **Sigma**.
4. **Consolidation active :** expliquer avec ses propres mots (méthode **Feynman**), passer un test progressif à 3 niveaux, puis ancrer les acquis via un plan de **révision espacée** (`< 12h`, `J+3`, `J+7`).

---

## 4. Objectifs et public visé

### Public visé
- Analystes SOC souhaitant sortir du traitement mécanique de la file d'attente pour concevoir et affiner leurs détections.
- Étudiants, profils *Blue Team* / *Purple Team* et administrateurs système ou réseau se formant au *Detection Engineering*.
- Toute personne montant un laboratoire de détection (SIEM, Sysmon, Wazuh, Splunk, Elastic, etc.) et cherchant une méthodologie rigoureuse.

### Progression modulaire
- **Cours 1 (Disponible) :** poser les fondations mentales, lire la chaîne Parent-Enfant, comprendre la télémétrie Sysmon (1, 3, 11) et écrire une première règle Sigma — [`../cours-01/cours-01.md`](../cours-01/cours-01.md).
- **Cours suivants (À venir) :** approfondissement progressif (*Réseau relationnel, langages et logique comportementale*, etc.) selon le même format `cours-XX/cours-XX.md`.

---

> Retour à l'accueil du dépôt : [`../README.md`](../README.md)
