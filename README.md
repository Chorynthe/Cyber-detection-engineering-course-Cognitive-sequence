# Parcours de Detection Engineering

Un parcours progressif d'apprentissage et de mise en pratique en **Detection Engineering**, construit par **couches cognitives** : théorie causale, triage de journaux bruts Windows/Linux, télémétrie Sysmon, formalisation de règles agnostiques (**Sigma**) et consolidation active.

---

## Programme des modules

| Module | Titre | Durée | Statut | Accès |
| :--- | :--- | :--- | :--- | :--- |
| **Cours 1** | *Amorçage, Premiers Principes et Télémétrie Fondamentale* | 2h00 | Disponible | [`cours-01/README.md`](cours-01/README.md) |
| **Cours 2** | *Réseau relationnel, langages et logique comportementale* | — | À venir | — |

---

## Méthode de travail recommandée

Pour tirer un bénéfice réel de chaque séance et éviter la lecture passive :

1. **Lire le module** étape par étape dans `cours-XX/README.md` en respectant le découpage horaire proposé.
2. **Formuler ses réponses par écrit** dans `cours-XX/exercices/` (notamment `notes-et-reponses.md` et les fichiers YAML à compléter) **sans consulter les corrigés au préalable**.
3. **Comparer avec `cours-XX/corriges/`** uniquement après avoir rédigé sa propre analyse.
4. **Suivre le plan de révision espacée** (`< 12h`, `J+3`, `J+7`) avant de passer au module suivant.

---

## Arborescence du dépôt

```text
.
├── .gitignore
├── README.md
└── cours-01/
    ├── README.md
    ├── exercices/
    │   ├── notes-et-reponses.md
    │   └── powershell_evasion_a_completer.yml
    ├── corriges/
    │   ├── corriges.md
    │   └── powershell_evasion_solution.yml
    └── sources/
        └── Cours-1-Amorcage-Premiers-Principes-et-Telemetrie-Fondamentale.pdf
```
