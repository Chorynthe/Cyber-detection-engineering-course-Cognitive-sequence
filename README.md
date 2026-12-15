# Cyber Detection Engineering Course — Cognitive Sequence

Un parcours progressif d'apprentissage et de mise en pratique en **Detection Engineering**, construit par **couches cognitives** : théorie causale, triage de journaux bruts Windows/Linux, télémétrie Sysmon, formalisation de règles agnostiques (**Sigma**) et consolidation active.

---

## Origine et intérêt du projet

Ce dépôt est né de la volonté de dépasser la lecture passive et l'approche classique du SOC fondée sur les règles par défaut (source de fatigue d'alerte et d'angles morts), pour enseigner la détection comme une véritable discipline d'ingénierie : télémétrie maîtrisée, raisonnement causal, règles agnostiques et *Detection-as-Code*.

> **Présentation complète et contexte du projet :** consultez [`docs/ORIGINE_ET_INTERET.md`](docs/ORIGINE_ET_INTERET.md) (origine du projet, intérêt du *Detection Engineering*, méthode par séquence cognitive et public visé).

---

## Programme des modules

| Module | Titre | Durée | Statut | Accès |
| :--- | :--- | :--- | :--- | :--- |
| **Cours 1** | *Amorçage, Premiers Principes et Télémétrie Fondamentale* | 2h00 | Disponible | [`cours-01/cours-01.md`](cours-01/cours-01.md) |
| **Cours 2** | *Réseau relationnel, langages et logique comportementale* | — | À venir | — |

---

## Méthode de travail recommandée

Pour tirer un bénéfice réel de chaque séance et éviter la lecture passive :

1. **Lire le module** étape par étape dans `cours-XX/cours-XX.md` en respectant le découpage horaire proposé.
2. **Formuler ses réponses par écrit** dans `cours-XX/exercices/` (notamment `notes-et-reponses.md` et les fichiers YAML à compléter) **sans consulter les corrigés au préalable**.
3. **Comparer avec `cours-XX/corriges/`** uniquement après avoir rédigé sa propre analyse.
4. **Suivre le plan de révision espacée** (`< 12h`, `J+3`, `J+7`) avant de passer au module suivant.

---

## Arborescence du dépôt

```text
.
├── .gitignore
├── README.md
├── docs/
│   └── ORIGINE_ET_INTERET.md
└── cours-01/
    ├── cours-01.md
    ├── exercices/
    │   ├── notes-et-reponses.md
    │   └── powershell_evasion_a_completer.yml
    ├── corriges/
    │   ├── corriges.md
    │   └── powershell_evasion_solution.yml
    └── sources/
        └── Cours-1-Amorcage-Premiers-Principes-et-Telemetrie-Fondamentale.pdf
```
