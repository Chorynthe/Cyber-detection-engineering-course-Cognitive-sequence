# Cours 1 — Éléments de correction (*Model Answer*)

> Retour au support du cours : [`../cours-01.md`](../cours-01.md)

> **Rappel :** Ne consultez cette section qu'après avoir rédigé vos propres réponses dans [`../exercices/notes-et-reponses.md`](../exercices/notes-et-reponses.md) et complété [`../exercices/powershell_evasion_a_completer.yml`](../exercices/powershell_evasion_a_completer.yml).

---

<a id="scenario-1-triage-windows-et-linux"></a>

## Scénario 1 : Triage Windows et Linux

**Éléments de correction et enseignement clé :**

Dans les deux environnements, la règle d'or est identique : **un processus de service web (`w3wp.exe` sous IIS Windows, `nginx` sous Linux) ne doit jamais engendrer un interpréteur de commandes ou de script (`cmd.exe`, `powershell.exe`, `/bin/sh`, `python3`)**.

1. **Trois anomalies convergentes dans W-2 et L-2 :**
   - **Compte utilisateur :** exécution sous un compte applicatif web (`IIS APPPOOL\portal`, `www-data`) et non sous un compte système de tâche planifiée ou d'administrateur (`NT AUTHORITY\SYSTEM`, `sysadmin`).
   - **Processus parent :** serveur web (`w3wp.exe`, `/usr/sbin/nginx`) engendrant un interpréteur (`powershell.exe`, `/usr/bin/python3`).
   - **Intention de la ligne de commande :** options d'évasion et téléchargement distant (`-nop`, `-w hidden`, téléchargement de script) ou ouverture d'un socket réseau vers une machine externe, là où W-1 et L-1 effectuent des tâches de maintenance attendues (`weekly_backup.bat`, `sudo apt-get update`).
2. **Pourquoi ne pas alerter uniquement sur le processus enfant :** `powershell.exe` et `python3` sont utilisés légitimement et massivement en administration et par des scripts système ; une alerte isolée génère un volume massif de faux positifs.
3. **Logique commune (`SI ... ET ... ALORS`) :** *SI le processus parent est un service web (`w3wp.exe` ou `nginx`) ET que le processus enfant est un interpréteur de commandes ou de script (`cmd.exe`, `powershell.exe`, `/bin/sh`, `python3`), ALORS déclencher une alerte.*

En passant d'une surveillance centrée sur l'outil isolé à une condition combinant le processus parent web et le processus enfant interpréteur, les équipes réduisent **jusqu'à 99 % du bruit d'alerte** généré par les scripts de maintenance légitimes (W-1) et l'administration SSH courante (L-1).

---

<a id="scenario-2-curveball-pipe-et-obfuscation"></a>

## Scénario 2 (*Curveball*) : Pipe et obfuscation

**Éléments de correction :**

1. **Rôle du tube (`|`) :** L'opérateur *pipe* (`|`) transmet la sortie standard d'un processus vers l'entrée du suivant : les deux programmes (`nslookup` et `findstr`) sont exécutés **côte à côte par le shell parent**, sans que `nslookup` soit le parent direct de `findstr`.
2. **Piège des accents circonflexes (`^`) :** L'interpréteur de commandes Windows ignore silencieusement les accents circonflexes (`^`) lors de l'exécution, mais les journaux bruts peuvent enregistrer la chaîne obfusquée, brisant ainsi les recherches exactes sur le mot `nslookup`.

**Contre-mesure :** Pour contrer cela, la détection doit s'appuyer sur la **normalisation de la ligne de commande** ou sur la surveillance d'autres traces complémentaires (comme les requêtes DNS inhabituelles).

---

<a id="exercice-sigma-verification-et-tuning"></a>

## Exercice Sigma : Vérification et *tuning*

Solution complète disponible dans [`powershell_evasion_solution.yml`](powershell_evasion_solution.yml).

**Vérification immédiate :**

1. La première zone utilise le champ **`Image`** (le chemin du programme exécuté) avec le modificateur `endswith` pour capter `powershell.exe` quel que soit son dossier complet.
2. La deuxième zone utilise le champ **`CommandLine`** avec le modificateur `contains` pour chercher les drapeaux dans les arguments.
3. La troisième zone (`condition`) doit relier les deux sélections par un opérateur logique **`selection_programme and selection_options`**. Si vous aviez écrit `or`, vous auriez déclenché une alerte sur *toute* exécution légitime de PowerShell !

**Tuning et fenêtres temporelles :**

Notez également la présence de la ligne `falsepositives:` dans la structure même de la règle. Comme le montre l'exemple de Security Onion pour la création de compte local, si un logiciel métier légitime ou un processus administratif approuvé déclenche cette règle, l'ingénieur ne supprime pas la règle : il lui applique un **filtre d'exclusion ciblé (*tuning*)** afin de préserver le temps des analystes.

Par ailleurs, lorsqu'un comportement légitime ne devient suspect que par sa fréquence ou son horaire (comme un accès SMB sur plus de 3 machines en 10 minutes décrit par InfoSec Pandey), la détection ajoute une fenêtre temporelle et un compteur plutôt qu'un simple mot-clé.

---

<a id="evaluation-test-a-3-niveaux"></a>

## Évaluation : Test progressif à 3 niveaux

1. **Réponse Niveau 1 :** L'**Event ID 1** enregistre la création de processus (avec le chemin, les arguments de ligne de commande et le processus parent). L'**Event ID 3** enregistre les connexions réseau sortantes initiées par un processus.
2. **Réponse Niveau 2 :** YARA est conçu pour inspecter le contenu binaire ou textuel à l'intérieur des **fichiers et de la mémoire** (« trouver l'arme »), et non pour analyser des **flux de journaux d'événements** (« attraper l'usage de l'arme »). Pour détecter une commande PowerShell dans les journaux Windows, il faut utiliser **Sigma** (ou le langage natif du SIEM cible après traduction).
3. **Réponse Niveau 3 :**
   - **Priorité 1 (Réduire le bruit existant par le contexte) :** Remplacer la règle isolée sur `cmd.exe` par une logique **Parent-Enfant** et des exclusions légitimes afin de stopper l'hémorragie des 4 500 faux positifs quotidiens, sans quoi toute nouvelle alerte sera noyée et ignorée.
   - **Priorité 2 (Combler les angles morts de télémétrie) :** Activer la collecte des journaux sur les serveurs Linux exposés et les journaux d'identité avant d'écrire de nouvelles règles, car on ne peut pas détecter ce que l'on ne voit pas (Pilier 1 avant Pilier 2).
   - **Pourquoi refuser le pack de 500 règles tierces :** Comme le souligne Adam Goss, déployer des packs génériques sans avoir modélisé la normalité de l'entreprise (*baselining*) ni disposer de la télémétrie adéquate ne fait que multiplier la fatigue d'alerte et la dette de maintenance.
