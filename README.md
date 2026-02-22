# OpenClaw Ultimate Guide

> Guide complet de configuration et bonnes pratiques pour [OpenClaw](https://github.com/open-claw/openclaw) -- l'assistant AI personnel auto-hébergé avec 145K+ stars sur GitHub.

## Contenu

Ce repository contient un guide exhaustif couvrant **toute la documentation** de [learnopenclaw.com](https://learnopenclaw.com/) (hors section "Getting Started"), organisé pour une lecture optimale et un parsing IA efficace.

### Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Architecture & Configuration** | Flow architectural, fichiers système, variables d'environnement, config minimale |
| 2 | **SOUL.md & Identité** | Les 3 fichiers d'identité, les 6 composants du SOUL.md, impératif de spécificité |
| 3 | **Système de Mémoire** | Architecture 3 couches, hooks, recherche hybride 70/30, compaction |
| 4 | **Sécurité** | DM policies, sandboxing, API keys, tool policies, ClawHub vetting, network security, checklist complète, incident response |
| 5 | **Skills & ClawHub** | Types d'extensions, 5 skills recommandées, développement custom, sécurité |
| 6 | **Automatisations** | Cron jobs, webhooks, HEARTBEAT.md, hooks (boot-md, session-memory, command-logger) |
| 7 | **Sous-Agents** | `sessions_spawn`, 4 patterns d'architecture, optimisation tokens |
| 8 | **Gestion des Coûts** | Pricing par modèle, approche tiered (-50 à -75%), failover chains, templates budget |
| 9 | **Déploiement** | Local → Docker → VPS → VPS+Tailscale, backup, sécurité par type |
| 10 | **Cheatsheet** | Commandes CLI, syntaxe cron, sélection modèles, troubleshooting |

## Fichiers

| Fichier | Description |
|---------|-------------|
| **[`openclaw-guide-complet.md`](./openclaw-guide-complet.md)** | Le guide complet (~2500 lignes) avec tous les snippets de code, configs JSON/YAML, tableaux et templates |
| **[`IMPLEMENTATION.md`](./IMPLEMENTATION.md)** | Guide d'implémentation pour Claude Code sur VPS -- analyse des gaps, configs exactes, instructions step-by-step |

### IMPLEMENTATION.md

Instructions completes pour que Claude Code (sur un VPS Docker) applique les best practices du guide a une installation existante. Contient :

- **Analyse des gaps** entre la config actuelle (`openclaw-config`) et les recommandations du guide
- **Configs exactes** a ajouter : hooks (boot-md, session-memory, command-logger), tool policies, sandbox, logging
- **Fichiers a modifier** : IDENTITY.md, HEARTBEAT.md, TOOLS.md, openclaw.json
- **Script de backup** et checklist de verification post-implementation
- **Commandes Docker** pour appliquer et valider

## Pourquoi Ce Guide ?

- **Tout-en-un** : Pas besoin de naviguer entre 15+ pages web
- **Structuré pour l'IA** : Hiérarchie de titres claire, catégories délimitées, format Markdown parsable
- **Fidèle** : Reproduction intégrale du contenu sans résumé ni simplification
- **Offline** : Consultable sans connexion

## Source

Contenu compilé à partir de [learnopenclaw.com](https://learnopenclaw.com/) par Carl Vellotti.
Licence originale : CC BY-NC-ND 4.0. Non affilié à OpenClaw.

---

*Généré avec [Claude Code](https://claude.ai/claude-code)*
