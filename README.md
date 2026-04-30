# Todo App — Apprendre le dev web avec Claude Code

Un projet pédagogique construit en conversation avec [Claude Code](https://claude.ai/code) pour apprendre le développement web moderne avec **Vue 3 + Vite**.

---

## Ce que j'ai appris en construisant ce projet

Ce projet a été construit progressivement, fonctionnalité par fonctionnalité, en demandant à Claude Code d'expliquer chaque concept au fur et à mesure.

### Étape 1 — La base
> *"On fait le Todo List"*

- `ref()` — rendre une variable réactive
- `v-model` — lier un `<input>` à une variable
- `v-for` — afficher une liste
- `@click`, `@submit.prevent` — écouter les événements
- `localStorage` — sauvegarder les données dans le navigateur

### Étape 2 — Nouvelles fonctionnalités
> *"On passe à d'autres fonctionnalités"*

- `computed()` — valeur calculée automatiquement (filtres, compteur)
- `v-if / v-else` — afficher/masquer selon une condition
- `:class` avec tableau — combiner plusieurs classes dynamiques
- `nextTick()` — attendre la mise à jour du DOM avant d'agir
- `ref="editInput"` — accéder directement à un élément HTML depuis le script

### Étape 3 — Le design
> *"Changer le design"*

- Glassmorphism : `backdrop-filter: blur()`, fond semi-transparent
- Dégradé sur le texte : `-webkit-background-clip: text`
- Variables CSS pour un thème cohérent
- `box-shadow` coloré pour les boutons

---

## Fonctionnalités

- Ajouter, modifier (double-clic), supprimer une tâche
- Niveaux de priorité : Haute / Moyenne / Basse
- Filtres : Toutes / À faire / Terminées
- Recherche en temps réel
- Sauvegarde automatique dans `localStorage`
- Design glassmorphism sombre

---

## Lancer le projet

```bash
npm install
npm run dev
```

Ouvre [http://localhost:5173](http://localhost:5173)

---

## Stack

- [Vue 3](https://vuejs.org/) — Composition API avec `<script setup>`
- [Vite](https://vite.dev/) — build tool ultra-rapide
- CSS natif — pas de framework UI, tout fait à la main pour apprendre

---

## Comment utiliser Claude Code pour apprendre

Ce projet montre une façon efficace d'apprendre le développement :

1. **Demander de construire** une fonctionnalité simple ("on fait un Todo List")
2. **Lire le code généré** et demander des explications sur ce qu'on ne comprend pas
3. **Ajouter des fonctionnalités** progressivement ("on passe à d'autres fonctionnalités")
4. **Personnaliser** ("changer le design")

Chaque étape enseigne de nouveaux concepts, avec du code réel et fonctionnel.

> Construit par [@SeydinaBANE](https://github.com/SeydinaBANE) avec Claude Code
