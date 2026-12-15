# Cyber Detection Engineering Course — Cognitive Sequence

Un parcours progressif d'apprentissage et de mise en pratique en **Detection Engineering**, construit par **couches cognitives** : théorie causale, triage de journaux bruts Windows/Linux, télémétrie Sysmon, formalisation de règles agnostiques (**Sigma**) et consolidation active.

---

## TL;DR

- **Le constat :** Un cours linéaire produit de l'oubli ; un SOC aux règles par défaut produit du bruit.
- **L'approche :** Apprendre le *Detection Engineering* dans l'ordre du cerveau — comprendre avant de mémoriser.
- **L'objectif :** Monter en compétence vite et durablement, sans dette d'apprentissage.

### La séquence cognitive d'un module

```mermaid
flowchart LR
    A["1. Amorçage : Problème & hypothèse"] --> B["2. Principes : Action, contexte, Sigma"]
    B --> C["3. Pratique : Logs Windows/Linux & YAML"]
    C --> D["4. Consolidation : Feynman & rappels J+3/J+7"]
```

### Les 4 piliers de la détection en un coup d'œil

```text
[1. Télémétrie] --> [2. Logique comportementale] --> [3. Detection-as-Code] --> [4. Couverture & Interfaces]
   (Les yeux)                (Le cerveau)                (La discipline)                  (Le cap)
```

### Repères lecture rapide

- **Pour qui ?** Personnes en reconversion, analystes SOC, profils Blue/Purple Team.
- **Format :** Modules de 2h, exercices séparés des corrigés (zéro spoiler).
- **Démarrer maintenant :** [`cours-01/cours-01.md`](cours-01/cours-01.md) · **Comprendre la méthode :** [`docs/ORIGINE_ET_INTERET.md`](docs/ORIGINE_ET_INTERET.md)

---

## Origine et intérêt du projet

Ce projet est né au fil d'une **reconversion professionnelle** et d'un double intérêt pour le **Detection Engineering** et les **sciences cognitives**. Face à la complexité d'un domaine technique exigeant, j'avais besoin de **comprendre par moi-même**, de **faire des ponts** entre les notions pour les retenir durablement et de devenir **efficace rapidement**, sans accumuler de dette d'apprentissage. En structurant ce parcours selon l'ordre cognitif plutôt que comme un manuel linéaire classique, j'ai souhaité **partager** une méthode concrète pour enseigner la détection par la télémétrie, le raisonnement causal et le *Detection-as-Code*.

> **De l'illusion de l'étude à la maîtrise durable :** retrouvez l'origine complète et l'argumentaire cognitif du projet dans [`docs/ORIGINE_ET_INTERET.md`](docs/ORIGINE_ET_INTERET.md).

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
│   ├── ORIGINE_ET_INTERET.md
│   └── sources/
│       └── Pourquoi-structurer-un-cours-selon-lordre-cognitif-change-tout.pdf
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
