# Entrepôt automatisé

*[English version](https://github.com/samy623/Automated-Warehouse-Showcase)*

Simulation en C++ d'une flotte de robots autonomes qui se déplacent dans un entrepôt dynamique. Projet réalisé dans un cours de l'Université Laval.

> Le code source a été produit dans un cadre académique et reste privé. Ce dépôt présente le problème, l'approche et les notions mises en œuvre.

## Le problème

Plusieurs robots doivent se déplacer dans un entrepôt pour accomplir leurs tâches. Chaque robot doit trouver le trajet le plus court entre sa position et sa destination.

## L'approche

```mermaid
flowchart LR
  P[Plan de l'entrepôt] --> G[Graphe : intersections et allées]
  G --> D[Dijkstra depuis la position du robot]
  D --> T[Trajet le plus court]
```

- L'entrepôt est modélisé comme un **graphe** : les points de passage sont des sommets et les allées des arêtes pondérées.
- Les trajets sont calculés avec l'**algorithme de Dijkstra**.

## Notions de C++ mises en œuvre

- Conteneurs et algorithmes de la **STL**.
- Gestion de la mémoire avec des **pointeurs intelligents**.
- Programmation orientée objet pour séparer l'entrepôt, les robots et la simulation.

## Technologies

C++, STL.

---

**English summary.** C++ simulation of a fleet of autonomous robots in a dynamic warehouse. The warehouse is modelled as a weighted graph and routes are computed with Dijkstra, using the STL and smart pointers. Academic project; source code stays private.

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
