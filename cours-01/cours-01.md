# Cours 1 — Amorçage, Premiers Principes et Télémétrie Fondamentale (2h00)

- **Durée calibrée :** 2 heures (120 minutes)
- **PDF source :** [`sources/Cours-1-Amorcage-Premiers-Principes-et-Telemetrie-Fondamentale.pdf`](sources/Cours-1-Amorcage-Premiers-Principes-et-Telemetrie-Fondamentale.pdf)
- **Feuille d'exercices :** [`exercices/notes-et-reponses.md`](exercices/notes-et-reponses.md)

Ce premier module constitue la **fondation mentale et pratique** d'un parcours complet en *Detection Engineering*. Contrairement à un manuel classique qui empile des chapitres thématiques isolés, ce cours est construit **par couches cognitives** : il pose d'abord le squelette global du métier, puis installe trois principes causaux simples avant de vous faire manipuler des journaux bruts et rédiger votre première logique de détection.

La séance est calibrée pour une durée de **2 heures (120 minutes)**, en alternant théorie ciblée et manipulation technique progressive. Le tableau ci-dessous présente le découpage horaire recommandé pour rythmer votre progression et éviter la lecture passive.

| Étape | Couche cognitive | Objectif principal | Durée |
| :--- | :--- | :--- | :--- |
| Étape 1 | Couche 0 (*Priming*) | Comprendre le problème du bruit SOC, les 4 piliers et formuler son hypothèse | 20 min |
| Étape 2 | Couche 1 (Théorie) | Assimiler les 3 premiers principes causaux et critiquer l'analogie de pont | 30 min |
| Étape 3 | Manipulation A | Trier des journaux bruts Windows/Linux et déjouer un contournement par tube | 30 min |
| Étape 4 | Manipulation B | Maîtriser la télémétrie Sysmon (1, 3, 11) et compléter sa première règle Sigma | 25 min |
| Étape 5 | Consolidation | Valider son encodage (Feynman, test à 3 niveaux) et planifier ses rappels | 15 min |

> **Consigne importante :** Pour tirer un bénéfice réel de cette séance, ne consultez jamais les éléments de correction dans [`corriges/corriges.md`](corriges/corriges.md) avant d'avoir formulé votre propre réponse par écrit (par exemple dans [`exercices/notes-et-reponses.md`](exercices/notes-et-reponses.md)).

---

## 1. Étape 1 (20 min) — Amorçage : Pourquoi le modèle classique du SOC s'effondre

### 1.1 Le problème réel derrière les alertes

Dans de nombreuses organisations, la surveillance de sécurité consiste à installer un outil de centralisation des journaux, à activer les règles fournies par défaut par l'éditeur, puis à demander aux analystes de traiter la file d'attente. Comme le souligne l'analyse d'EC-Council sur les campagnes avancées, cette approche produit une **surcharge d'alertes** (*alert overload*) pouvant atteindre **10 000 à 20 000 alertes par jour**, dont la majorité finit ignorée par épuisement des équipes. Dans le même temps, le temps moyen de présence silencieuse d'un attaquant avancé dans un réseau compromis (*dwell time*) atteint **312 jours**, soit presque une année entière.

La discipline du *Detection Engineering* naît de ce constat d'échec. Comme le résume Adam Goss, écrire des règles isolées ne produit que des alertes ; faire du *Detection Engineering* consiste à concevoir, tester et maintenir un système qui produit une **couverture mesurable** face à des menaces précises, tout en réduisant le bruit opérationnel au strict nécessaire.

### 1.2 Les quatre piliers de la chaîne de détection

Avant d'aborder le moindre outil ou syntaxe, retenez que toute détection fiable repose sur une chaîne causale à quatre maillons indissociables. Comme le montre CipherNest à propos des opérations SOC, la détection ne s'arrête pas à l'écran de l'analyste : sans **interfaces opérationnelles** (des accords clairs de niveau de service entre le SOC qui détecte et les équipes IT qui administrent les serveurs), une alerte critique reste bloquée sans action corrective.

Le tableau suivant synthétise le rôle de chacun de ces quatre piliers et la conséquence directe de leur absence, tels qu'ils émergent des retours d'expérience de CipherNest, Cyber Studies et Adam Goss.

| Pilier | Rôle fondamental (en mots simples) | Terme technique | Conséquence si le maillon manque |
| :--- | :--- | :--- | :--- |
| 1. Les yeux | Enregistrer en continu ce qui se passe sur les machines, le réseau et le cloud | Télémétrie (*Telemetry*) | L'attaque se produit dans un angle mort et n'existe même pas pour le défenseur |
| 2. Le cerveau | Décrire la séquence d'actions anormales qui trahit une intrusion | Logique comportementale | Inondation de fausses alertes ou aveuglement face aux outils légitimes |
| 3. La discipline | Versionner, tester avant déploiement et retirer ce qui ne sert plus | Detection-as-Code | Règles cassées en production, dette technique et perte de confiance du SOC |
| 4. Le cap | Savoir ce qu'on couvre, qui agit sur l'alerte et quels actifs protéger en priorité | Couverture et Interfaces | Alertes bloquées au SOC faute de relais IT, ou angles morts sur les actifs critiques |

### 1.3 Défi d'amorçage (*Maybe Mapping*)

Prenez trois minutes avant de passer à l'étape suivante et notez votre première hypothèse sur papier ou dans [`exercices/notes-et-reponses.md`](exercices/notes-et-reponses.md) :

> **Question d'amorçage :** Imaginez qu'un attaquant pénètre sur un serveur d'entreprise sans télécharger aucun programme malveillant. Il utilise uniquement l'interpréteur de commandes déjà présent sur Windows (`powershell.exe`) pour explorer le réseau. Comment un défenseur peut-il déclencher une alerte fiable sur cet attaquant sans bloquer les administrateurs système légitimes qui utilisent ce même outil cent fois par jour ?

Conservez votre hypothèse sous les yeux : vous allez la confronter aux trois premiers principes dès la section suivante.

---

## 2. Étape 2 (30 min) — Couche 1 : Les trois premiers principes et l'analogie de pont

Pour éviter de saturer la mémoire de travail avec du jargon technique, nous posons ici uniquement les **trois principes à plus fort pouvoir de déduction**. Chaque mécanisme est d'abord expliqué en langage courant, puis nommé par son terme professionnel.

### 2.1 Principe 1 : Observer l'action plutôt que l'objet

Historiquement, la défense informatique reposait sur la recherche d'objets interdits : on calculait l'empreinte numérique (*hash*) ou une suite d'octets propre à un virus connu, et on bloquait tout fichier correspondant. Comme le retrace Adam Goss, ce modèle fonctionne tant que l'attaquant apporte son propre outil malveillant sur la machine. Or, les données sectorielles présentées par EC-Council montrent désormais que **68 % des groupes étatiques (APT)** reposent principalement sur des outils légitimes déjà présents dans le système d'exploitation, sans avoir besoin d'outillage externe sophistiqué.

Cette stratégie consistant à utiliser les ressources natives du système cible porte un nom : le **Living off the Land (LotL)**, et les utilitaires détournés sont appelés des **LOLbins** (*Living off the Land Binaries*). Parce que ces programmes portent une signature numérique officielle valide (Microsoft ou Apple), les antivirus classiques les considèrent comme bénins.

Le premier principe consiste donc à cesser de chercher uniquement *ce que l'attaquant apporte* pour surveiller **ce qu'il fait** (**la détection comportementale**).

### 2.2 Principe 2 : Le contexte relationnel bat l'événement isolé

Sur un poste de travail ou un serveur, un événement pris isolément est presque toujours ambigu. Si vous créez une alerte à chaque exécution de `powershell.exe` ou de `whoami.exe`, vous provoquez immédiatement une fatigue d'alerte chez les analystes. En revanche, un programme ne surgit jamais du néant : il est toujours démarré par un autre programme qui le précède, et il s'accompagne d'options précises ou d'actions immédiates.

Le deuxième principe consiste à lire la **chaîne de causalité** plutôt que l'événement brut. Comme le démontrent les études de cas de BlueTeam Stories et de l'Universidade Virtual do Paraná, deux mécanismes permettent d'éliminer l'essentiel du bruit légitime :

- **La relation Parent-Enfant (*Parent-Child Process Relationship*) :** Un outil d'administration lancé par un utilisateur administrateur lors d'une session planifiée est normal ; ce même outil lancé par un serveur web ou par un document Word est une anomalie critique.
- **La corrélation séquentielle (*Correlation*) :** Une connexion réussie depuis un nouveau navigateur est banale, tout comme une modification de paramètres de sécurité par un utilisateur ; mais une connexion inhabituelle immédiatement suivie de la désactivation de l'authentification multifacteur (MFA) forme une séquence d'attaque claire.

### 2.3 Principe 3 : Séparer le « Quoi » du « Comment »

Chaque plateforme de surveillance possède son propre langage d'interrogation : Splunk utilise le SPL, Microsoft Sentinel utilise le KQL, Google SecOps utilise YARA-L et Elastic utilise l'EQL ou le KQL. Si une équipe rédige toute sa logique de détection directement dans le langage propriétaire de son outil actuel, chaque changement de plateforme ou ajout de nouvelle source oblige à tout réécrire.

Le troisième principe consiste à **découpler la description du comportement suspect de l'outil qui l'exécute**. Comme l'explique la présentation de SOCDemystified, un standard ouvert nommé **Sigma** permet de décrire *quoi* détecter dans un format texte lisible (YAML), indépendamment du fournisseur. Un traducteur automatique convertit ensuite cette description universelle vers le langage exact (*comment*) de votre outil de surveillance. Ce principe place Sigma en complément direct d'un autre standard souvent confondu avec lui : **YARA**, qui inspecte le contenu brut des fichiers et de la mémoire (*trouver l'arme*), là où Sigma inspecte les journaux d'événements (*attraper l'usage de l'arme*).

### 2.4 Analogie de pont et triade de visibilité

Pour ancrer ces principes, prenons une analogie issue de la présentation de CipherNest sur la visibilité SOC :

> **Analogie de la vidéosurveillance urbaine et aéroportuaire :** La **télémétrie** fonctionne comme un réseau de caméras de surveillance filmant en continu les rues et les couloirs d'un aéroport. La majorité des images sont ennuyeuses (des voyageurs qui marchent, des voitures qui circulent). Chercher un objet interdit précis dans une valise correspond aux **signatures** ou à **YARA**. Mais si un intrus entre les mains vides et utilise un chariot à bagages ou un extincteur du hall pour forcer une porte d'accès restreinte, seule l'observation du **comportement et du contexte** (un passager franchissant une porte réservée à la maintenance à 3 h du matin) permet de donner l'alerte.

Cette analogie permet également de dissiper une confusion fréquente chez les débutants entre trois notions proches que CipherNest distingue nettement. Le tableau suivant précise le rôle exact de chacune.

| Notion | Équivalent dans l'analogie | Rôle réel en cybersécurité |
| :--- | :--- | :--- |
| Télémétrie | Le flux vidéo continu de toutes les caméras de la ville | Enregistrer en permanence chaque processus, connexion réseau, ouverture de session ou création de fichier |
| Investigation (*Forensics*) | Les empreintes, photos et prélèvements figés par la police après un cambriolage | Collecter et préserver des preuves techniques intègres une fois qu'un incident est suspecté |
| Alerte | Une sonnerie de capteur qui demande à un agent de regarder l'écran | Une question, jamais une preuve finale : elle déclenche la vérification humaine et la documentation d'un ticket |

**Exercice de critique (5 min) :** Avant de passer à l'étape pratique, répondez à ces deux questions pour tester les limites de l'analogie :

1. Sur quel point précis l'analogie des caméras fonctionne-t-elle parfaitement avec la gestion des journaux informatiques ?
2. Citez **deux limites majeures** où le monde informatique diffère d'un aéroport réel (indice : réfléchissez à la façon dont un attaquant peut masquer son identité ou couper les caméras, et au coût financier du stockage).

---

## 3. Étape 3 (30 min) — Manipulation progressive A : Triage de journaux bruts et chasse au bruit

La théorie du comportement ne prend sens qu'au contact des journaux bruts. Dans cette première manipulation technique, vous allez jouer le rôle d'un analyste confronté à des traces système réelles, afin d'identifier le signal malveillant au milieu du bruit administratif.

### 3.1 Scénario 1 : Distinguer le bruit système d'une intrusion sous Windows et Linux

Les quatre journaux résumés dans les deux tableaux ci-dessous s'inspirent directement des cas pratiques de triage présentés dans le cours de l'Universidade Virtual do Paraná. Examinez attentivement chaque paire avant de lire l'analyse.

Le premier comparatif met en regard deux exécutions de commandes système sous **Windows** : l'une provient d'une tâche de sauvegarde planifiée, l'autre d'une compromission d'application web IIS.

| Champ du journal | Journal W-1 (Activité observée) | Journal W-2 (Activité observée) |
| :--- | :--- | :--- |
| **Processus parent** | `C:\Windows\System32\services.exe` | `C:\Windows\System32\inetsrv\w3wp.exe` |
| **Processus enfant** | `C:\Windows\System32\cmd.exe` | `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` |
| **Utilisateur** | `NT AUTHORITY\SYSTEM` | `IIS APPPOOL\portal` |
| **Ligne de commande** | `cmd.exe /c C:\Scripts\weekly_backup.bat` | `powershell.exe` avec options `-nop`, `-w hidden` et téléchargement de script distant |

Le second comparatif transpose exactement la même problématique dans un environnement **Linux**, en opposant une tâche d'administration courante à une intrusion via un serveur web.

| Champ du journal | Journal L-1 (Activité observée) | Journal L-2 (Activité observée) |
| :--- | :--- | :--- |
| **Utilisateur** | `sysadmin` | `www-data` |
| **Processus parent** | `/usr/sbin/sshd` | `/usr/sbin/nginx` |
| **Processus enfant** | `/bin/bash` | `/usr/bin/python3` |
| **Ligne de commande** | `sudo apt-get update` | `python3` ouvrant un socket réseau vers une machine externe |

**Travail demandé (15 min) :**

1. Pour les journaux W-2 et L-2, relevez **trois anomalies convergentes** (compte utilisateur, processus parent, intention de la ligne de commande).
2. Expliquez pourquoi une règle de détection qui alerterait simplement sur le processus enfant (`powershell.exe` ou `python3`) serait contre-productive en production.
3. Formulez en français clair, sous forme d'une règle `SI ... ET ... ALORS`, la logique commune qui capture à la fois W-2 et L-2 tout en ignorant W-1 et L-1.

> **Corrigé :** Une fois vos réponses rédigées, consultez [`corriges/corriges.md#scenario-1-triage-windows-et-linux`](corriges/corriges.md#scenario-1-triage-windows-et-linux).

### 3.2 Scénario 2 (*Curveball*) : Quand l'attaquant casse la relation Parent-Enfant

Un bon ingénieur teste immédiatement les limites de sa propre règle. L'analyse de Picus Security sur les tendances malveillantes récentes met en évidence un contournement redoutable observé dans des campagnes *ClickFix*. L'attaquant exécute une requête `nslookup` vers un domaine résolveur externe, puis envoie le résultat via un tube (*pipe* `|`) vers l'utilitaire `findstr` pour extraire et lancer du code PowerShell, tout en insérant des accents circonflexes (`^`) entre les lettres des commandes.

**Travail demandé (10 min) :**

1. Pourquoi l'usage du tube (`|`) entre `nslookup` et `findstr` met-il en échec une règle naïve basée uniquement sur la relation **Parent-Enfant** ?
2. Quel piège supplémentaire l'insertion de caractères `^` (*carets*) pose-t-elle à une règle de recherche textuelle classique ?

> **Corrigé :** Une fois vos réponses rédigées, consultez [`corriges/corriges.md#scenario-2-curveball-pipe-et-obfuscation`](corriges/corriges.md#scenario-2-curveball-pipe-et-obfuscation).

---

## 4. Étape 4 (25 min) — Manipulation progressive B : Capturer la télémétrie et rédiger sa première logique

Maintenant que vous savez lire la différence entre un signal et du bruit, voyons comment garantir que ces journaux arrivent bien jusqu'à vous, puis comment formaliser votre première règle.

### 4.1 Les quatre couches de visibilité et le rôle indispensable de Sysmon

Comme le rappelle CipherNest, la visibilité ne se mesure pas à ce que vous voyez, mais à **ce que vous ne voyez pas**. Une infrastructure complète repose sur quatre couches complémentaires : la visibilité **réseau** (flux, ports, DNS), la visibilité **endpoint** (processus, fichiers, registre sur les postes), la visibilité **applicative** (serveurs web, bases de données) et la visibilité **cloud**.

Sous Windows, les journaux de sécurité natifs ne suffisent pas à reconstruire les chaînes Parent-Enfant avec la ligne de commande complète. C'est pourquoi la quasi-totalité des laboratoires de *Detection Engineering* (comme ceux de CyberJess, Dylan Schleinkofer ou Rajneesh Gupta) commencent par installer **Sysmon** (*System Monitor*) et par vérifier dans le SIEM (par exemple dans un index Splunk dédié nommé `sysmon_lab`) que les événements remontent bien par `EventCode`. Pour ce premier cours, retenez uniquement les **trois événements Sysmon fondamentaux** qui couvrent la majorité des scénarios d'entrée.

| Événement Sysmon | Nom technique | Ce qu'il révèle concrètement | Exemple d'usage en détection |
| :--- | :--- | :--- | :--- |
| **Event ID 1** | *Process Create* | Qui a lancé quel programme, avec quels arguments exacts et quel parent | Repérer `w3wp.exe` lançant `powershell.exe` avec des options cachées |
| **Event ID 3** | *Network Connection* | Quel processus local a ouvert une connexion réseau sortante et vers quelle IP/port | Repérer PowerShell contactant directement une adresse IP externe sur le port 80 |
| **Event ID 11** | *File Create* | Quel processus a créé ou déposé un nouveau fichier sur le disque | Confirmer qu'un script téléchargé a écrit une charge utile sur le poste |

### 4.2 Exercice guidé : Traduire un besoin métier en règle agnostique (Sigma)

**Situation :** Dans votre entreprise, tous les comptes utilisateurs doivent être créés uniquement dans l'annuaire central (Active Directory). Comme l'illustre l'atelier de Security Onion, la création d'un compte directement en local sur une machine Windows constitue donc un écart suspect (technique MITRE ATT&CK **`T1136.001` — *Create Account: Local Account***, enregistrée par l'événement Windows Security **Event ID 4720**). En parallèle, l'atelier CyberJess montre comment repérer les options d'exécution PowerShell suspectes (`-nop`, `-w hidden`, `-enc`) à l'aide de Sysmon Event ID 1.

**Manipulation demandée (15 min) :** Complétez mentalement ou dans le fichier [`exercices/powershell_evasion_a_completer.yml`](exercices/powershell_evasion_a_completer.yml) la logique YAML ci-dessous pour détecter une exécution PowerShell suspecte lancée avec les drapeaux d'évasion les plus courants (`-nop` pour ignorer le profil, `-w hidden` pour masquer la fenêtre). Remplacez les trois zones marquées `A_COMPLETER` en vous appuyant sur les noms de champs vus à l'Étape 3 (`Image`, `CommandLine`) et sur le principe de séparation du « Quoi » et du « Comment » :

```yaml
title: Execution PowerShell avec options de dissimulation
status: experimental
logsource:
  category: process_creation
  product: windows
detection:
  selection_programme:
    A_COMPLETER|endswith: '\powershell.exe'
  selection_options:
    A_COMPLETER|contains:
      - '-nop'
      - '-w hidden'
      - '-enc'
  condition: A_COMPLETER
falsepositives:
  - Scripts d'administration IT utilisant -nop légitimement
level: medium
```

Notez également la présence de la section `falsepositives:` dans la structure même de la règle : comme le montre l'exemple de Security Onion pour la création de compte local, si un processus administratif légitime déclenche une règle, l'ingénieur applique un **filtre d'exclusion ciblé (*tuning*)** plutôt que de supprimer la règle. De même, lorsqu'un comportement légitime ne devient suspect que par sa fréquence ou son horaire (comme un accès SMB sur plus de 3 machines en 10 minutes décrit par InfoSec Pandey), la détection s'appuie sur une fenêtre temporelle et un compteur plutôt que sur un simple mot-clé.

> **Vérification et corrigé :** Une fois votre règle complétée, comparez avec [`corriges/corriges.md#exercice-sigma-verification-et-tuning`](corriges/corriges.md#exercice-sigma-verification-et-tuning) et [`corriges/powershell_evasion_solution.yml`](corriges/powershell_evasion_solution.yml).

---

## 5. Étape 5 (15 min) — Consolidation active et Protocole d'évaluation

Conformément aux principes d'encodage en mémoire à long terme, ce cours ne se termine pas par un simple résumé à relire. Répondez **sans consulter le texte ci-dessus** aux exercices suivants dans [`exercices/notes-et-reponses.md`](exercices/notes-et-reponses.md), puis comparez vos réponses aux éléments de correction.

### 5.1 Auto-explication (Méthode Feynman)

Expliquez à voix haute ou par écrit, en **3 à 4 phrases simples compréhensibles par un non-informaticien**, pourquoi un SOC qui se contente d'acheter des listes de virus connus et d'activer toutes les règles par défaut d'un logiciel finit par rater les attaques les plus graves.

### 5.2 Test progressif à 3 niveaux

- **Niveau 1 (Rappel ciblé) :** Quel événement Sysmon enregistre la création d'un processus avec sa ligne de commande complète, et quel événement Sysmon enregistre une connexion réseau sortante initiée par ce processus ?
- **Niveau 2 (Application et comparaison) :** Un collègue propose d'écrire une règle YARA pour alerter dès qu'un utilisateur exécute `powershell.exe -w hidden` dans les journaux Windows. Expliquez en quoi son choix d'outil est inadapté et quel langage/standard vous devez utiliser à la place.
- **Niveau 3 (Transfert et priorisation — *Curveball*) :** Vous arrivez dans une PME qui ne dispose que de 10 heures d'ingénierie par semaine. Actuellement, son SIEM génère 4 500 alertes par jour sur l'exécution de `cmd.exe`, mais aucun journal n'est collecté sur les contrôleurs d'identité ni sur les serveurs Linux exposés sur Internet. En vous appuyant sur les quatre piliers et sur le principe du contexte relationnel, **quelle est votre priorité n° 1 et votre priorité n° 2**, et pourquoi ne devez-vous pas commencer par installer un pack de 500 règles Sigma gratuites ?

> **Corrigé du test :** Consultez [`corriges/corriges.md#evaluation-test-a-3-niveaux`](corriges/corriges.md#evaluation-test-a-3-niveaux) uniquement après avoir rédigé vos propres réponses.

### 5.3 Plan de révision espacée

Pour ancrer durablement ce premier module avant d'ouvrir le **Cours 2 (Réseau relationnel, langages et logique comportementale)**, planifiez trois rappels courts et actifs :

- **Dans moins de 12 heures :** Sur une feuille blanche, redessinez de mémoire la chaîne des quatre piliers et citez de tête les trois Event IDs Sysmon vus aujourd'hui.
- **À J+3 :** Inventez un nouveau scénario simple (par exemple un accès SSH inhabituel ou un téléchargement HTTP par un script) et rédigez sa règle Sigma YAML sans regarder le modèle du Cours 1.
- **À J+7 :** Reprenez les journaux de l'Étape 3 et expliquez comment un attaquant pourrait tenter de contourner votre règle (pipe, obfuscation, changement de parent) et quelle donnée complémentaire vous aiderait à le rattraper.
