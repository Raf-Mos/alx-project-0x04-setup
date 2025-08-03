# StateCraft: Mastering State Management with Redux & Context API

Ce projet démontre trois approches différentes de gestion d'état dans les applications React en construisant une application de compteur interactive.

## Structure du Projet

### alx-project-0x04 - useState Hook
Application de compteur utilisant le hook useState de React pour la gestion d'état locale.

**Caractéristiques :**
- Gestion d'état locale avec useState
- État confiné au composant CounterApp
- Simple et direct pour les cas d'usage basiques

### alx-project-0x05 - Context API
Application de compteur utilisant l'API Context de React pour la gestion d'état globale.

**Caractéristiques :**
- État global partagé entre les composants
- Provider/Consumer pattern avec Context API
- Hook personnalisé useCount pour la consommation du contexte
- Affichage du compteur dans le Header et CounterApp

### alx-project-0x06 - Redux
Application de compteur utilisant Redux avec Redux Toolkit pour la gestion d'état complexe.

**Caractéristiques :**
- Store Redux centralisé
- Actions et reducers typés avec TypeScript
- Redux Toolkit pour une configuration simplifiée
- Hooks typés pour dispatch et selection

## Installation et Démarrage

Pour chaque projet :

```bash
cd [nom-du-projet]
npm install
npm run dev -- -p 3000
```

Puis visitez `http://localhost:3000` dans votre navigateur.

## Objectifs d'Apprentissage

- Comprendre les différentes approches de gestion d'état en React
- Comparer useState, Context API et Redux
- Apprendre quand utiliser chaque solution
- Maîtriser TypeScript avec la gestion d'état
- Comprendre le concept de source unique de vérité

## Technologies Utilisées

- React 18
- Next.js 14
- TypeScript
- Tailwind CSS
- Redux Toolkit (pour 0x06)
- React-Redux (pour 0x06)

## Comparaison des Approches

| Critère | useState | Context API | Redux |
|---------|----------|-------------|--------|
| Complexité | Simple | Moyenne | Complexe |
| Scope | Local | Global | Global |
| Boilerplate | Minimal | Moyen | Important |
| DevTools | Non | Non | Oui |
| Middleware | Non | Non | Oui |
| Type Safety | Basique | Bon | Excellent |

## Recommandations d'Usage

- **useState** : État local simple, composants isolés
- **Context API** : État global simple à moyen, éviter le prop drilling
- **Redux** : Applications complexes, état global complexe, besoins de débogage avancés
