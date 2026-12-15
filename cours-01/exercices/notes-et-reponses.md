# Cours 1 — Feuille de notes et réponses

> Retour au support du cours : [`../cours-01.md`](../cours-01.md)

Rédigez vos réponses ici **avant** de consulter [`../corriges/corriges.md`](../corriges/corriges.md).

---

## 1.3 Défi d'amorçage (*Maybe Mapping* — 3 min)

**Question :** Comment un défenseur peut-il déclencher une alerte fiable sur un attaquant utilisant `powershell.exe` pour explorer le réseau, sans bloquer les administrateurs système légitimes qui l'utilisent cent fois par jour ?

**Ma première hypothèse :**

> *(À compléter)*

---

## 2.4 Critique de l'analogie de pont (5 min)

1. **Sur quel point précis l'analogie des caméras fonctionne-t-elle parfaitement avec la gestion des journaux informatiques ?**
   > *(À compléter)*

2. **Citez deux limites majeures où le monde informatique diffère d'un aéroport réel :**
   > *(À compléter)*

---

## 3.1 Scénario 1 : Triage Windows et Linux (15 min)

1. **Trois anomalies convergentes dans W-2 et L-2 (compte utilisateur, processus parent, intention de la ligne de commande) :**
   - Compte utilisateur :
   - Processus parent :
   - Intention de la ligne de commande :

2. **Pourquoi une règle alertant simplement sur `powershell.exe` ou `python3` serait contre-productive en production ?**
   > *(À compléter)*

3. **Règle en français clair (`SI ... ET ... ALORS`) capturant W-2 et L-2 tout en ignorant W-1 et L-1 :**
   > *(À compléter)*

---

## 3.2 Scénario 2 (*Curveball*) : Tube (`|`) et obfuscation (`^`) (10 min)

1. **Pourquoi l'usage du tube (`|`) entre `nslookup` et `findstr` met-il en échec une règle naïve basée uniquement sur la relation Parent-Enfant ?**
   > *(À compléter)*

2. **Quel piège supplémentaire l'insertion de caractères `^` (*carets*) pose-t-elle à une règle de recherche textuelle classique ?**
   > *(À compléter)*

---

## 4.2 Exercice Sigma

Complétez le fichier [`powershell_evasion_a_completer.yml`](powershell_evasion_a_completer.yml) en remplaçant les trois occurrences de `A_COMPLETER`.

---

## 5.1 Auto-explication — Méthode Feynman

**Expliquez en 3 à 4 phrases simples compréhensibles par un non-informaticien pourquoi un SOC qui se contente d'acheter des listes de virus connus et d'activer toutes les règles par défaut finit par rater les attaques les plus graves :**

> *(À compléter)*

---

## 5.2 Test progressif à 3 niveaux

- **Niveau 1 (Rappel ciblé) :**
  > *(À compléter)*

- **Niveau 2 (Application et comparaison) :**
  > *(À compléter)*

- **Niveau 3 (Transfert et priorisation — *Curveball*) :**
  - Priorité n° 1 :
  - Priorité n° 2 :
  - Pourquoi refuser le pack de 500 règles Sigma gratuites :

---

## 5.3 Suivi du plan de révision espacée

- [ ] **Dans moins de 12 heures :** Redessiner de mémoire la chaîne des quatre piliers et citer de tête les trois Event IDs Sysmon.
- [ ] **À J+3 :** Inventer un nouveau scénario simple et rédiger sa règle Sigma YAML sans regarder le modèle du Cours 1.
- [ ] **À J+7 :** Reprendre les journaux de l'Étape 3 et expliquer comment contourner la règle (pipe, obfuscation, changement de parent) et quelle donnée complémentaire rattraperait l'attaquant.
