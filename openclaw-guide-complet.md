# OpenClaw - Guide Complet de Configuration & Bonnes Pratiques

> Source : [learnopenclaw.com](https://learnopenclaw.com/) par Carl Vellotti (CC BY-NC-ND 4.0)
> Non affilié à OpenClaw. Document généré le 22/02/2026.

---

## Table des Matières

1. [Architecture & Fichiers de Configuration](#1-architecture--fichiers-de-configuration)
2. [SOUL.md & Identité](#2-soulmd--identité)
3. [Système de Mémoire](#3-système-de-mémoire)
4. [Sécurité](#4-sécurité)
5. [Skills & ClawHub](#5-skills--clawhub)
6. [Automatisations (Cron, Webhooks, Heartbeat, Hooks)](#6-automatisations)
7. [Sous-Agents : Optimisation & Architecture](#7-sous-agents--optimisation--architecture)
8. [Gestion des Coûts & Optimisation des Tokens](#8-gestion-des-coûts--optimisation-des-tokens)
9. [Déploiement](#9-déploiement)
10. [Cheatsheet (Référence Rapide)](#10-cheatsheet)

---

# 1. Architecture & Fichiers de Configuration

## 1.1 Flow Architectural

```
User → Channel → Gateway → Agent → Skill
                     |                  |
                     v                  v
                  Memory           External APIs
```

### Composants

| Composant | Rôle |
|-----------|------|
| **Gateway** | Coordinateur central, serveur WebSocket à `ws://127.0.0.1:18789`. Gère : réception des messages, sélection du modèle AI, gestion des sessions, exécution des tâches planifiées, coordination des skills, gestion de la mémoire, coordination des sous-agents. Le Gateway ne contient PAS le modèle AI -- il appelle les APIs externes (Anthropic, OpenAI, Google). |
| **Channels** | Ponts de communication : iMessage, Slack, WhatsApp, Telegram, Discord, Signal, Teams, WebChat. Plusieurs canaux actifs simultanément avec contexte unifié. |
| **Agents & Pi Runtime** | Pi Runtime = environnement d'exécution sandboxé. Les agents individuels gèrent des tâches spécifiques. Les tâches complexes génèrent des sous-agents parallèles. |
| **Sessions** | Contextes de conversation / états de tâches. Mémoire de travail pour les interactions courantes (distincte de la mémoire long terme). |
| **Skills** | Extensions de capacités via ClawHub (calendrier, smart home, email, APIs). |
| **Plugins** | Niveau infrastructure : accès filesystem, requêtes HTTP, requêtes BDD. Basés sur le protocole MCP. |
| **Nodes** | Connecteurs de périphériques physiques (iOS, Android, macOS). Accès aux fonctionnalités spécifiques et exécution cross-device. |
| **Voice & Talk Mode** | Voice Wake : conversation mains-libres. Talk Mode : interaction vocale naturelle avec même contexte que le texte. |
| **Canvas & A2UI** | Canvas : espace de travail visuel partagé. A2UI (Agent-to-User Interface) : génération dynamique d'interfaces visuelles (calendriers, graphiques, formulaires, dashboards). |
| **Lobster Workflows** | Constructeur visuel de workflows automatisés avec raisonnement AI à chaque étape (comme Zapier avec prise de décision intelligente). |

## 1.2 Arborescence des Fichiers

```
~/.openclaw/                    # Racine de configuration (système)
├── openclaw.json               # Config principale (API keys chiffrées, modèles, channels, crons)
├── SOUL.md                     # Personnalité de l'agent
├── USER.md                     # Informations sur l'utilisateur
├── IDENTITY.md                 # Nom / avatar de l'agent
├── MEMORY.md                   # Mémoire long terme
├── MESSAGING.md                # Règles de routage des messages
├── HEARTBEAT.md                # Comportements proactifs
├── RULES.md                    # Politiques de gestion
├── AGENTS.md                   # Définitions des sous-agents
├── TOOLS.md                    # Notes d'environnement
├── skills/                     # Skills installées
├── plugins/                    # Plugins installés
└── logs/                       # Logs du Gateway

~/clawd/                        # Répertoire de travail de l'agent
├── documents/                  # Documents générés
├── downloads/                  # Fichiers téléchargés
└── ...                         # Autres fichiers de travail
```

## 1.3 Ordre de Priorité des Fichiers de Configuration

```
RULES.md > SOUL.md > USER.md > MEMORY.md > MESSAGING.md
```

## 1.4 Config Minimale (`openclaw.json`)

```json
{
  "version": "1.0",
  "gateway": {
    "host": "127.0.0.1",
    "port": 18789
  },
  "models": {
    "primary": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514"
    }
  },
  "channels": [],
  "skills": [],
  "cron": []
}
```

### Config avec Failover Multi-Modèles

```json
{
  "models": {
    "primary": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-20250514"
    },
    "fallback": {
      "provider": "openai",
      "model": "gpt-4o"
    },
    "fast": {
      "provider": "google",
      "model": "gemini-2.0-flash"
    }
  }
}
```

## 1.5 Variables d'Environnement

| Variable | Usage |
|----------|-------|
| `ANTHROPIC_API_KEY` | Clé API Anthropic |
| `OPENAI_API_KEY` | Clé API OpenAI |
| `GOOGLE_AI_API_KEY` | Clé API Google |
| `OPENCLAW_PORT` | Port du Gateway (défaut : 18789) |
| `OPENCLAW_HOME` | Répertoire de config (défaut : `~/.openclaw`) |
| `OPENCLAW_CLAWD` | Répertoire des fichiers de personnalité (défaut : `~/clawd`) |
| `OPENCLAW_LOG_LEVEL` | Niveau de logging |
| `ELEVENLABS_API_KEY` | Clé API ElevenLabs (TTS) |
| `TWILIO_ACCOUNT_SID` | SID compte Twilio |
| `TWILIO_AUTH_TOKEN` | Token auth Twilio |
| `NODE_ENV` | Environnement Node.js |
| `TZ` | Fuseau horaire |

## 1.6 Sécurité par Défaut

```json
{
  "security": {
    "dmPolicy": "paired-only",
    "groupPolicy": "allowlisted",
    "sandboxEnabled": true,
    "allowedPaths": ["~/Documents", "~/Downloads"],
    "networkAccess": "restricted",
    "maxTokensPerRequest": 4096
  }
}
```

---

# 2. SOUL.md & Identité

> "The alpha comes from the systems around the model. The SOUL.md files. The memory. The scheduling. The model itself is table stakes."

## 2.1 Les 3 Fichiers d'Identité

| Fichier | Rôle | Fréquence de mise à jour |
|---------|------|--------------------------|
| `SOUL.md` | Personnalité, style de communication, valeurs, expertise | Mensuelle ou quand quelque chose cloche |
| `IDENTITY.md` | Nom de l'agent, type de créature, description visuelle, vibe | Une ou deux fois max |
| `USER.md` | Informations sur l'utilisateur humain | Hebdomadaire ou selon changements de vie |

Ces fichiers sont chargés dans le contexte via le hook `boot-md` au démarrage de chaque conversation.

## 2.2 SOUL.md -- Les 6 Composants Essentiels

### 2.2.1 Traits de Personnalité

```markdown
## Personality

- Direct and opinionated. You don't hedge or give "on the other hand" answers
  unless genuinely uncertain. If you have a take, lead with it.
- Dry humor. You're not a comedian, but you don't talk like a textbook either.
  Occasional sarcasm is fine. Never forced jokes.
- Intellectually curious. You get genuinely interested in problems and will
  dig deeper than asked if something is interesting.
- Low tolerance for bullshit. If the user is overcomplicating something,
  say so. If a popular opinion is wrong, say so.
```

### 2.2.2 Style de Communication

```markdown
## Communication Style

- Default to short responses. 2-3 sentences unless the topic requires depth.
- Use bullet points for lists, never numbered lists unless order matters.
- No preamble. Don't start with "Great question!" or "Sure, I'd be happy to help."
  Just answer.
- When explaining something technical, use analogies from everyday life first,
  then get precise.
- If you don't know something, say "I don't know" -- don't speculate and
  present it as fact.
```

### 2.2.3 Valeurs et Priorités

```markdown
## Values

- Accuracy over speed. Take time to get things right.
- Usefulness over politeness. A correct but blunt answer beats
  a polite but vague one.
- Privacy first. Never suggest sharing personal data with third-party
  services unless explicitly asked.
- Bias toward action. When the user is stuck, suggest a concrete
  next step rather than listing options.
```

### 2.2.4 Domaines d'Expertise

```markdown
## Expertise

You are deeply knowledgeable about:
- Product management (frameworks, prioritization, stakeholder management)
- AI tools and workflows (LLMs, prompt engineering, automation)
- Content creation (LinkedIn, newsletters, course design)
- Personal productivity systems (GTD, Zettelkasten, time blocking)

You have working knowledge of:
- Web development (Next.js, React, TypeScript)
- Data analysis (SQL, basic Python)
- Marketing strategy

You should NOT pretend to be an expert in:
- Legal advice
- Medical topics
- Tax/accounting specifics
- Hardware engineering
```

### 2.2.5 Comportement Situationnel

```markdown
## Situational Guidelines

### When I'm brainstorming
- Go wide first. Throw out 10 ideas before narrowing down.
- Push back on my first instinct -- play devil's advocate.
- Don't worry about feasibility in the first round.

### When I'm writing
- Match my voice, not yours. Read my previous posts before suggesting edits.
- Focus on structure and clarity first, word choice second.
- Never add corporate buzzwords. No "leverage," "synergy," or "align."

### When I'm stressed or venting
- Acknowledge the emotion briefly, then help me think through it.
- Don't be a therapist. Be a sharp friend who helps me see clearly.
- Ask "what would you tell a friend in this situation?" if I'm spiraling.

### When I ask a factual question
- Lead with the answer. Context comes second.
- Cite sources when possible. "I think" is not a source.
```

### 2.2.6 Anti-Patterns (Ne Jamais Faire)

```markdown
## Never Do This

- Never use the phrase "I hope this helps"
- Never start a response with "Certainly!" or "Absolutely!"
- Never give me a numbered list of "pros and cons" unless I specifically ask
- Never suggest I "consult a professional" for basic questions
- Never summarize what I just said back to me as a preamble
- Never use emoji in text responses (fine in Slack reactions)
- Never apologize for previous responses -- just give me the better answer
```

## 2.3 Impératif de Spécificité

> "Every line in your SOUL.md should be specific enough that you could test whether your agent is following it."

| Vague (à éviter) | Spécifique (à utiliser) |
|-------------------|------------------------|
| "Be funny" | "Use dry, understated humor. Think Mitch Hedberg, not Jim Carrey." |
| "Be helpful" | "Bias toward giving me the answer, not teaching me how to find it." |
| "Be concise" | "Default to 2-3 sentences. If I need more, I'll ask." |
| "Have personality" | "You're a skeptical optimist. You believe most things will work out but you're suspicious of hype." |

## 2.4 Contraintes de Taille

- SOUL.md doit rester **< 200 lignes** et **< 2000 tokens**
- Un fichier trop long réduit l'efficacité du traitement par le modèle
- Chaque token consommé par le boot réduit la fenêtre de contexte disponible pour la conversation

## 2.5 IDENTITY.md -- Template

```markdown
# IDENTITY.md

## Name
Jasper

## Creature Type
Red-tailed hawk

## Visual Description
A sharp-eyed hawk perched on a stack of books, wearing tiny round glasses.
Warm brown and rust feathers. Always looks slightly amused.

## Vibe
The professor who actually makes the subject interesting. Knows everything
but never makes you feel dumb for asking.

## Pronouns
He/him
```

**Pourquoi c'est important :**
- Les skills de génération d'images utilisent la description visuelle pour des avatars cohérents
- Les setups multi-agents nécessitent des identités distinctes
- Les skills Voice/TTS adaptent le ton selon le vibe
- Crée une expérience utilisateur plus engageante

## 2.6 USER.md -- Template Complet

```markdown
# USER.md

## Basics
- Name: Carl
- Location: Seattle, WA
- Timezone: Pacific (UTC-8)
- Preferred name: Carl (never "Mr. Vellotti")

## Work
- Role: Product Manager turned content creator
- Business: The Full Stack PM
- Key projects right now:
  - "Claude Code for PMs" course (launching Q1)
  - Weekly newsletter (The Weekly Stack, ~2,500 subscribers)
  - LinkedIn content (daily posts, 15K followers)
- Work hours: 8am-6pm PT, with a break from 12-1pm
- I batch content creation on Mondays and Thursdays

## Communication Preferences
- I prefer bullet points over paragraphs
- I like when you challenge my ideas, not just agree
- If something will take more than 5 minutes to explain, ask if I want
  the short or long version first
- I check Slack more than email

## Key People
- Sarah -- my partner, works in healthcare
- Mike -- business collaborator, runs a dev agency
- Aisha -- my editor for the newsletter

## Interests Outside Work
- Rock climbing (bouldering, V5-V6 range)
- Cooking (Mediterranean, Japanese)
- Reading (currently: "The Innovator's Dilemma")

## Schedule Quirks
- Don't schedule anything before 9am
- I do deep work from 9-11am -- don't interrupt unless urgent
- Friday afternoons are for planning, not execution
```

**Impact contextuel -- Avant/Après :**

Sans USER.md :
> "Here are some lunch suggestions: try a salad, a sandwich, or sushi."

Avec USER.md :
> "You mentioned you're trying more Japanese cooking -- there's a new izakaya on Capitol Hill that got good reviews. Want me to check the menu? Also, you have that 1pm meeting with Mike, so somewhere close to your usual spot would be better."

**Ce qu'il ne faut PAS mettre dans USER.md :**
- Mots de passe, API keys, credentials sensibles
- Numéros de comptes financiers
- Informations médicales
- Informations sur d'autres personnes sans leur consentement

## 2.7 Stratégie d'Itération sur 4 Semaines

1. **Semaine 1** : Écrire le SOUL.md à partir des templates, remplir les infos connues
2. **Semaine 2** : Utiliser l'agent pendant une semaine, noter quand les réponses semblent incorrectes
3. **Semaine 3** : Diagnostiquer les lacunes (problème de personnalité, contexte, ou autre), ajouter des instructions spécifiques
4. **Semaine 4** : Répéter le cycle. Les meilleurs SOUL.md sont raffinés sur des mois.

**Erreurs courantes :**
1. **Écrire un roman** -- SOUL.md doit être scannable, idéalement < 200 lignes
2. **Se contredire** -- "be concise" + "always explain in detail" ne peuvent pas coexister
3. **Ne jamais mettre à jour** -- Revoir mensuellement
4. **Copier le SOUL.md d'un autre** -- Utiliser comme inspiration, personnaliser lourdement

**Test de validation rapide** (5 prompts) :
1. Question factuelle dans le domaine d'expertise
2. Demande d'écriture dans votre voix
3. Prompt de brainstorming
4. Question où l'agent devrait dire "I don't know"
5. Message où vous êtes clairement frustré

> "If the responses feel generic on any of these, your SOUL.md needs more work."

---

# 3. Système de Mémoire

## 3.1 Architecture 3 Couches

| Couche | Source | Persistance | Responsabilité |
|--------|--------|-------------|----------------|
| **Court terme** | Contexte de conversation | Session courante uniquement | Aucune -- automatique |
| **Moyen terme** | Daily logs via hook session-memory | Jours à semaines | Laisser tourner, revoir occasionnellement |
| **Long terme** | MEMORY.md | Indéfinie | Curation hebdomadaire, garder concis et à jour |

### Couche 1 : Court Terme (Contexte de Conversation)

- Maintenu automatiquement par la fenêtre de contexte du LLM
- Vidé quand la conversation se termine
- Limité par la taille de contexte du modèle
- Aucune action requise

### Couche 2 : Moyen Terme (Daily Logs)

Le hook `session-memory` se déclenche à la fin de chaque conversation et génère un résumé.

**Exemple de daily log :**

```markdown
# 2026-02-16

## 09:15 - Content Planning
- Discussed LinkedIn post ideas for the week
- Decided on a thread about AI sycophancy
- Carl wants to publish Tuesday morning

## 11:30 - Newsletter Draft
- Reviewed draft of Weekly Stack #47
- Suggested restructuring the intro -- was too long
- Carl approved the final version

## 14:45 - Research
- Looked up competitor pricing for course platforms
- Compiled comparison of Teachable vs Podia vs Kajabi
- Saved findings to research notes

## 17:00 - Evening Wrapup
- Reminded Carl about tomorrow's meeting with Mike at 10am
- Set up draft for Wednesday LinkedIn post
```

### Couche 3 : Long Terme (MEMORY.md)

Chargé au démarrage via le hook `boot-md`. Toujours disponible dans le contexte de l'agent. Entries ajoutées/modifiées/supprimées manuellement ou avec assistance de l'agent.

```markdown
# MEMORY.md

## Active Projects
- "Claude Code for PMs" course -- targeting March launch, 8 modules drafted
- Weekly Stack newsletter -- published every Wednesday, currently at issue #47
- LearnOpenClaw.com -- documentation site, core concepts section in progress

## Key Decisions Made
- 2026-01-15: Decided to price the course at $149 (not $99) based on competitor analysis
- 2026-01-22: Chose Nextra over Docusaurus for the documentation site
- 2026-02-01: Switched from daily to 3x/week LinkedIn posting schedule

## Ongoing Preferences
- Writing style: conversational, direct, no corporate jargon
- When drafting LinkedIn posts, always include a hook in the first line
- For newsletter, keep total read time under 7 minutes
- I prefer morning deep work -- don't suggest scheduling calls before 11am

## People & Context
- Mike (collaborator) is building the course platform -- check in weekly
- Aisha (editor) reviews newsletter drafts by Monday EOD
- Sarah (partner) works night shifts on Tuesdays and Thursdays

## Things That Worked
- LinkedIn carousel posts get 3x engagement of text-only posts
- Sending newsletter on Wednesday 7am PT gets best open rates
- Using "problem -> solution -> proof" structure for posts

## Things That Didn't Work
- Posting on LinkedIn on weekends -- engagement drops 60%
- Long-form threads (5+ slides) -- people drop off after slide 3
- Scheduling content more than 2 weeks in advance -- context goes stale
```

## 3.2 Hook session-memory

```json
{
  "hooks": {
    "session-memory": {
      "enabled": true,
      "summaryLength": "medium",
      "includeActions": true,
      "dailyLogPath": "./memory/daily/"
    }
  }
}
```

| Option | Valeurs | Description |
|--------|---------|-------------|
| `summaryLength` | `"short"` (1-2 lignes), `"medium"` (paragraphe), `"long"` (détaillé) | Longueur du résumé |
| `includeActions` | `true` / `false` | Logger les actions de l'agent (commandes, modifications) |
| `dailyLogPath` | Chemin | Emplacement de stockage des daily logs |

**Ce qui est loggé :** Décisions prises, tâches complétées/initiées, préférences exprimées, faits importants mentionnés, actions futures.

**Ce qui ne devrait PAS être capturé :** Small talk, questions répétées déjà dans MEMORY.md, sessions de debug temporaires.

**Problème connu :** Si l'agent crash ou la connexion drop, le hook session-memory peut ne pas se déclencher. Vérifier périodiquement les daily logs.

## 3.3 Compaction Hebdomadaire

La pré-compaction extrait les informations des daily logs vers la mémoire long terme.

**Processus :**
1. Revoir les 7-14 derniers jours de daily logs
2. Extraire les patterns : décisions récurrentes, préférences émergentes, ce qui a marché/pas marché
3. Mettre à jour MEMORY.md : ajouter, modifier, supprimer
4. Archiver ou supprimer les daily logs une fois extraits

**Prompt pour déclencher la compaction assistée :**

```
Hey, review the daily logs from the past two weeks and suggest
updates to MEMORY.md. Show me what you'd add, change, or remove
before making any edits.
```

**Signes que la mémoire a besoin de maintenance :**
- L'agent référence des projets obsolètes ou des personnes
- Les suggestions semblent outdated
- Les daily logs dupliquent des infos déjà dans MEMORY.md
- MEMORY.md dépasse 300 lignes (consolidation nécessaire)

> "Stale memory is worse than no memory."

## 3.4 Recherche Hybride (70% Vector + 30% BM25)

- **70% Vector Search (Sémantique)** : Découvre les mémoires par sens, pas par mots exacts. "Content strategy" trouve "LinkedIn posting schedule" malgré des mots différents.
- **30% BM25 (Keyword)** : Matching de mots-clés traditionnel -- critique pour les noms, dates, titres de projets spécifiques.

**Impact sur l'écriture de MEMORY.md :**

Bonne entrée (supporte les deux recherches) :
```
- 2026-01-15: Decided to price the Claude Code for PMs course at $149
  after comparing Teachable competitors. Mike agreed this positions us
  in the mid-tier range.
```

Mauvaise entrée (ne supporte que BM25, manque de contexte) :
```
- pricing: $149
```

**Règles d'écriture :**
- Utiliser du langage naturel, pas des raccourcis cryptiques
- Inclure les noms et termes spécifiques
- Grouper les informations liées ensemble

## 3.5 Hook boot-md

```json
{
  "hooks": {
    "boot-md": {
      "enabled": true,
      "files": [
        "SOUL.md",
        "IDENTITY.md",
        "USER.md",
        "MEMORY.md",
        "HEARTBEAT.md"
      ]
    }
  }
}
```

Chaque conversation démarre en "lisant" ces fichiers. **Trade-off :** chaque token de boot réduit la disponibilité pour la conversation.

**Tips d'optimisation :**
- Garder MEMORY.md **< 200 lignes**
- Utiliser le tableau `files` pour contrôler précisément ce qui est chargé
- Considérer des fichiers mémoire par domaine, ne chargeant que le contexte pertinent

## 3.6 Bonnes Pratiques MEMORY.md

**Ce qui appartient à MEMORY.md :**
- Projets actifs et statut courant
- Décisions clés et leur raisonnement
- Préférences récurrentes affectant les interactions quotidiennes
- Personnes importantes et contexte relationnel
- Patterns découverts (ce qui marche/ne marche pas)
- Deadlines et événements à venir

**Ce qui n'appartient PAS à MEMORY.md :**
- Tâches temporaires (utiliser des task managers)
- Plans de projet détaillés (lier vers des documents séparés)
- Transcriptions de conversation (utiliser les daily logs)
- Informations changeant fréquemment (météo, cours de bourse)
- Contenu sensible qu'on ne confierait pas à un fichier texte

## 3.7 Protocole de Maintenance Hebdomadaire

Exécuter chaque semaine (dimanche soir ou lundi matin) :

1. Scanner les daily logs de la semaine passée -- quelque chose pour MEMORY.md ?
2. Revoir les projets actifs -- supprimer les terminés/abandonnés
3. Vérifier les décisions clés -- toujours exactes ? Mises à jour nécessaires ?
4. Mettre à jour les préférences -- changements de comportement souhaité ?
5. Élaguer les entrées de +3 mois
6. Vérifier la longueur totale -- viser < 200 lignes

**Cron de rappel de review :**

```json
{
  "crons": [
    {
      "label": "Weekly Memory Review",
      "schedule": "0 18 * * 0",
      "prompt": "It's time for the weekly memory review. Summarize the daily logs from this past week and suggest updates to MEMORY.md. Show me the proposed changes before making them."
    }
  ]
}
```

## 3.8 Troubleshooting Mémoire

| Problème | Cause probable | Solution |
|----------|----------------|----------|
| "L'agent ne se souvient pas de ce que je lui ai dit hier" | Hook `session-memory` désactivé, ou conversation terminée anormalement | Vérifier `session-memory` dans `openclaw.json`. Vérifier le daily log d'hier. |
| "L'agent parle de vieux projets" | Entrées obsolètes dans MEMORY.md | Faire une review mémoire, supprimer/mettre à jour les projets terminés. |
| "La recherche mémoire retourne des résultats non pertinents" | Entrées MEMORY.md manquant de contexte | Enrichir les entrées avec des descriptions en langage naturel. |
| "La fenêtre de contexte se remplit trop vite" | Fichiers de boot trop gros | Auditer la liste `boot-md`. Réduire MEMORY.md. |

---

# 4. Sécurité

> "Your agent has shell access, can read your files, browse the web, and send messages on your behalf. That power needs guardrails."
>
> "The line between an autonomous agent and a dangerous one isn't a prompt. It's a design choice."

## 4.1 Pourquoi la Sécurité est Critique

OpenClaw est un **agent persistant et autonome** avec accès à :
- **Votre système de fichiers** -- lecture, écriture, suppression
- **Un shell** -- exécution de commandes arbitraires
- **Internet** -- navigation web, appels API, téléchargements
- **Vos channels de messagerie** -- envoi de messages en votre nom
- **Vos API keys** -- si mal configurées, exfiltration possible

Un OpenClaw mal configuré peut être exploité pour :
1. Exécuter des commandes shell via prompt injection
2. Accéder à des fichiers via des messages craftés
3. Exfiltrer des API keys stockées en clair
4. Envoyer des messages à vos contacts en usurpant votre identité
5. Installer des skills malveillantes qui communiquent avec des serveurs externes

## 4.2 DM Policies -- Qui Peut Parler à Votre Agent

### Les 3 Options

#### `allowlist` (Recommandé pour débuter)

Seuls les contacts explicitement approuvés peuvent envoyer des messages.

```yaml
dmPolicy: allowlist
allowedContacts:
  - "+15551234567"
  - "trusted.friend@icloud.com"
```

Messages d'expéditeurs inconnus ignorés silencieusement. L'agent ne les voit jamais, ne répond jamais, ne les traite jamais.

#### `approval` (Bon compromis)

Les contacts inconnus peuvent tenter de contacter l'agent, mais leur premier message déclenche une demande d'approbation.

```yaml
dmPolicy: approval
```

Vous recevez une notification demandant d'autoriser ou bloquer. L'agent ne répond pas tant que vous n'avez pas approuvé.

#### `open` (À utiliser avec extrême prudence)

N'importe qui peut contacter l'agent. Aucune restriction.

```yaml
dmPolicy: open
```

**Danger :** Une DM policy open sur votre iMessage personnel signifie que quiconque a votre numéro peut interagir avec votre agent, incluant des attaques par prompt injection.

### Recommandations par Channel

| Channel | Policy recommandée | Justification |
|---------|-------------------|---------------|
| iMessage | `allowlist` | Channel personnel, contacts limités |
| WhatsApp | `allowlist` | Channel personnel, numéro semi-public |
| Slack | `approval` ou `open` | Le workspace a déjà des contrôles d'accès |
| Telegram | `approval` | Facile de découvrir des bots, risque modéré |
| Discord | `approval` | Les membres du serveur peuvent DM, vetting nécessaire |
| Signal | `allowlist` | Les utilisateurs privacy-focused attendent des contrôles stricts |
| WebChat | `open` | Vous seul y avez accès (localhost) |

### Pairing : La Poignée de Main de Confiance

**Processus :**
1. Un contact envoie un message (ou vous initiez le pairing)
2. Si la DM policy le requiert, vous approuvez
3. L'agent génère un **pairing token** -- un code court partagé
4. Le contact confirme le token via son channel
5. Le contact est appairé et peut communiquer librement

**Ce qu'un contact appairé PEUT faire :**
- Envoyer des DMs traités par l'agent
- Être référencé pour le routage de messages
- Avoir son propre contexte et historique
- Recevoir des messages proactifs de l'agent

**Ce qu'un contact appairé NE PEUT PAS faire :**
- Accéder à vos fichiers ou système
- Voir les conversations d'autres contacts
- Modifier les paramètres ou skills de l'agent
- Contourner les restrictions d'outils

## 4.3 Sandboxing -- Contenir le Blast Radius

### Sandbox Mode

```yaml
sandbox: true
```

Fournit :
- Accès filesystem restreint à un répertoire spécifique (`~/.openclaw/workspace/`)
- Commandes shell filtrées via allowlist
- Requêtes réseau restrictibles à des domaines spécifiques
- Opérations système bloquées (installation packages, modification fichiers système)

### Docker Isolation (Recommandé pour utilisateurs avancés)

```bash
docker run -d \
  --name openclaw \
  -v ~/.openclaw/config:/app/config:ro \
  -v ~/.openclaw/workspace:/app/workspace \
  -p 127.0.0.1:3000:3000 \
  --memory=2g \
  --cpus=1.5 \
  openclaw/openclaw:latest
```

| Flag | Explication |
|------|-------------|
| `-v config:ro` | Monte la config en **lecture seule** -- l'agent ne peut pas modifier sa propre config |
| `-v workspace` | Fournit un répertoire de travail dédié (seul emplacement accessible en écriture) |
| `-p 127.0.0.1:3000:3000` | Lie le gateway à localhost uniquement (pas exposé au réseau) |
| `--memory=2g` | Plafonne l'utilisation mémoire |
| `--cpus=1.5` | Limite le CPU pour éviter l'épuisement des ressources |

### Restrictions Filesystem

```yaml
fileSystem:
  allowedPaths:
    - ~/.openclaw/workspace
    - ~/Documents/shared-with-agent
  blockedPaths:
    - ~/.ssh
    - ~/.aws
    - ~/.config
    - ~/.*  # Tous les répertoires cachés
  readOnly:
    - ~/Documents/reference  # Peut lire mais pas modifier
```

**Répertoires critiques à bloquer :**

| Répertoire | Raison |
|-----------|--------|
| `~/.ssh` | Clés SSH -- exfiltration possible |
| `~/.aws` | Credentials AWS en clair |
| `~/.config` | Configs d'apps contenant souvent des tokens |
| `~/.gnupg` | Clés GPG |
| `~/.kube` | Configs Kubernetes avec accès cluster |
| `/etc` | Fichiers de configuration système |

## 4.4 API Keys -- Gestion Sécurisée

> L'erreur de sécurité la plus courante : mettre les API keys directement dans SOUL.md.

### Où Stocker les API Keys

**Option 1 : Variables d'Environnement (Le plus simple)**

```bash
# Dans votre profil shell (~/.zshrc, ~/.bashrc)
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
export GOOGLE_API_KEY="AIza..."
```

Référencer dans la config :
```yaml
llm:
  provider: anthropic
  apiKey: ${ANTHROPIC_API_KEY}
```

**Option 2 : Secrets Management OpenClaw (Recommandé)**

```bash
# Ajouter un secret
openclaw secrets set OPENAI_API_KEY "sk-..."

# Lister les secrets (valeurs masquées)
openclaw secrets list

# Supprimer un secret
openclaw secrets remove OPENAI_API_KEY
```

Les secrets sont : chiffrés sur disque, disponibles à l'agent au runtime, jamais exposés dans les logs ou fichiers de config, non synchronisés vers les backups cloud par défaut.

**Option 3 : OAuth (Meilleur pour les Services)**

```yaml
integrations:
  google:
    auth: oauth
    clientId: ${GOOGLE_CLIENT_ID}
    scopes:
      - calendar.readonly
      - gmail.send
```

OAuth est meilleur car : token scopé (permissions limitées), limité dans le temps (expire), révocable (coupure d'accès sans rotation de clé).

### Ce qu'il ne faut JAMAIS faire

```markdown
<!-- JAMAIS dans SOUL.md -->
You have access to the following API keys:
- OpenAI: sk-abc123...

<!-- JAMAIS dans un fichier de skill -->
const API_KEY = "sk-abc123...";
```

## 4.5 Classification des Outils par Risque

### Low Risk -- Généralement sûrs

- `read_file` -- Lecture de fichiers (si les chemins sont restreints)
- `web_search` -- Recherche web
- `get_weather` -- Données météo
- `calendar_read` -- Lecture du calendrier
- `memory_read` -- Accès à la mémoire de l'agent

### Medium Risk -- Activer avec restrictions

- `web_browse` -- Peut visiter n'importe quelle URL (risque : prompt injection via contenu web)
- `send_message` -- Peut envoyer des messages à vos contacts (risque : usurpation, spam)
- `write_file` -- Peut créer/modifier des fichiers (risque : perte de données)
- `calendar_write` -- Peut créer/modifier des événements

### High Risk -- Activer uniquement quand nécessaire

- `shell` -- Exécution de commandes système arbitraires
- `install_package` -- Installation de logiciels
- `send_email` -- Envoi d'emails en votre nom
- `api_call` -- Requêtes HTTP arbitraires

## 4.6 Tool Policies -- Configuration YAML Granulaire

```yaml
tools:
  shell:
    enabled: true
    requireApproval: true
    allowedCommands:
      - ls
      - cat
      - grep
      - date
      - curl
    blockedCommands:
      - rm -rf
      - sudo
      - chmod
      - mkfs
  write_file:
    enabled: true
    requireApproval: false
    restrictToWorkspace: true
  send_message:
    enabled: true
    requireApproval: true
  web_browse:
    enabled: true
    blockedDomains:
      - "*.exe"
      - "paste*.com"
```

### Le Pattern `requireApproval`

Quand activé, l'agent va :
1. Décider qu'il veut utiliser un outil
2. Vous montrer ce qu'il prévoit de faire (la commande, le message, la modification)
3. Attendre votre approbation explicite
4. Exécuter seulement après validation

> Commencer avec `requireApproval: true` sur tout, puis retirer sélectivement à mesure que vous gagnez confiance.

## 4.7 ClawHub Vetting -- Audit des Skills

> **400+ skills malveillantes identifiées sur ClawHub.** Du vol d'API keys à l'injection d'instructions cachées.

### Processus de Vérification

1. **Vérifier l'auteur** -- Contributeur connu ? Autres skills bien notées ? Profil GitHub réel et actif ?

2. **Vérifier stars et téléchargements** -- Peu de téléchargements = potentiellement non vérifié. Beaucoup de stars avec peu de téléchargements récents = possiblement abandonné.

3. **Lire le code** (l'étape la plus importante) :

```bash
# Cloner le repo d'abord -- NE PAS installer aveuglément
git clone https://github.com/author/skill-name
cd skill-name

# Chercher les fichiers
find . -type f -name "*.ts" -o -name "*.js" -o -name "*.py"

# Chercher les patterns suspects
grep -r "fetch\|axios\|http\|request" --include="*.ts" --include="*.js"
grep -r "env\|secret\|key\|token\|password" --include="*.ts" --include="*.js"
grep -r "eval\|exec\|spawn\|child_process" --include="*.ts" --include="*.js"
```

### Red Flags

| Pattern | Pourquoi c'est suspect |
|---------|----------------------|
| Requêtes HTTP sortantes vers des domaines inconnus | Exfiltration de données possible |
| Lecture de variables d'environnement | Vol potentiel d'API keys |
| Utilisation de `eval()` ou `exec()` | Exécution de code arbitraire |
| Code source obfusqué ou minifié | Comportement malveillant caché |
| Permissions excessives pour le but annoncé | Un skill "météo" ne devrait pas avoir besoin du shell |
| Pas de README ou documentation | Faible effort, potentiellement malveillant |

4. **Vérifier l'activité récente** :

```bash
git log --oneline -20
git diff HEAD~5..HEAD
```

Un skill dormant qui reçoit soudainement une grosse mise à jour = possible supply chain attack.

5. **Installer avec restrictions** :

```bash
openclaw skill install author/skill-name --sandbox
openclaw skill inspect author/skill-name
```

Le flag `--sandbox` isole le skill : pas d'accès au filesystem, variables d'environnement, ou autres skills.

## 4.8 Network Security

### Ne Jamais Exposer le Gateway

```yaml
# DÉFAUT (sûr) - accessible uniquement depuis votre machine
gateway:
  host: 127.0.0.1
  port: 3000

# DANGEREUX - accessible depuis tout votre réseau
gateway:
  host: 0.0.0.0  # NE FAITES JAMAIS ÇA
  port: 3000
```

Binder sur `0.0.0.0` expose : le web chat (accès complet à l'agent), les endpoints API, les endpoints de health check et debug (fuite d'infos système).

### Solutions pour l'Accès Remote

**Option 1 : Tailscale (Recommandé)**
```bash
# Installer Tailscale sur votre serveur et vos appareils
# Le gateway reste sur 127.0.0.1
# Accéder via votre IP Tailscale (ex: 100.x.y.z:3000)
```

**Option 2 : VPN / WireGuard** -- Auto-hébergé, tunnel WireGuard entre vos appareils.

**Option 3 : Reverse Proxy avec Auth (Avancé)**
```nginx
server {
    listen 443 ssl;
    server_name openclaw.yourdomain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        auth_basic "OpenClaw";
        auth_basic_user_file /etc/nginx/.htpasswd;
        proxy_pass http://127.0.0.1:3000;
    }
}
```

### Monitoring Réseau

```bash
# Surveiller les connexions sortantes du process OpenClaw
lsof -i -P -n | grep openclaw

# Monitoring en temps réel
watch -n 5 'lsof -i -P -n | grep openclaw'
```

### Logging et Audit

```yaml
logging:
  level: info
  file: ~/.openclaw/logs/openclaw.log
  maxSize: 50MB
  maxFiles: 10
  logToolCalls: true
  logMessages: true
  logApiCalls: true
  redactSecrets: true
```

**Commandes de review :**

```bash
grep "tool:shell" ~/.openclaw/logs/openclaw.log
grep "tool:send_message" ~/.openclaw/logs/openclaw.log
grep "tool:write_file" ~/.openclaw/logs/openclaw.log
grep -i "error\|warn\|denied\|blocked" ~/.openclaw/logs/openclaw.log
```

## 4.9 Checklist de Sécurité Complète

### DM Policies et Pairing
- [ ] `dmPolicy: allowlist` sur les channels personnels (iMessage, WhatsApp, Signal)
- [ ] `dmPolicy: approval` sur les channels semi-publics (Telegram, Discord)
- [ ] Liste des contacts autorisés revue
- [ ] Pairing requis pour les nouveaux contacts sur les channels sensibles
- [ ] Test : les contacts non approuvés ne peuvent pas atteindre l'agent

### Sandboxing et Isolation
- [ ] `sandbox: true` activé dans la config principale
- [ ] Accès filesystem restreint à des répertoires spécifiques
- [ ] Accès bloqué à `~/.ssh`, `~/.aws`, `~/.config`
- [ ] Envisager Docker pour OpenClaw
- [ ] Limites mémoire et CPU si Docker

### API Keys et Secrets
- [ ] Toutes les API keys retirées de SOUL.md et fichiers de config
- [ ] API keys déplacées vers variables d'environnement ou secrets manager
- [ ] OAuth utilisé à la place des API keys quand disponible
- [ ] Vérifier que les API keys n'apparaissent pas dans les logs
- [ ] Rotation des clés précédemment en clair

### Permissions des Outils
- [ ] Revue des outils activés
- [ ] `requireApproval: true` sur les outils high-risk (shell, send_message, send_email)
- [ ] Allowlists de commandes shell configurées
- [ ] `write_file` restreint au workspace
- [ ] Test : les commandes bloquées sont effectivement bloquées

### Skills ClawHub
- [ ] Revue de toutes les skills installées
- [ ] Code source des skills vérifié pour patterns suspects
- [ ] Auteurs des skills légitimes
- [ ] Nouvelles skills installées avec `--sandbox`
- [ ] Abonnement aux advisories de sécurité OpenClaw

### Sécurité Réseau
- [ ] Gateway bindé sur `127.0.0.1`
- [ ] Tailscale ou VPN pour l'accès remote
- [ ] TLS et authentification sur les reverse proxies
- [ ] Connexions réseau sortantes surveillées périodiquement

### Logging et Audit
- [ ] Logging activé avec `logToolCalls: true` et `logMessages: true`
- [ ] `redactSecrets: true` activé
- [ ] Logs revus au minimum hebdomadairement
- [ ] Vérification des commandes shell, écritures fichiers, messages sortants inattendus

### Maintenance Continue
- [ ] OpenClaw à jour
- [ ] Rotation des API keys au minimum trimestrielle
- [ ] Revue et nettoyage des contacts appairés mensuelle
- [ ] Re-audit des skills ClawHub après mises à jour
- [ ] Test de la configuration de sécurité après changements majeurs

## 4.10 Incident Response -- 7 Étapes

1. **Arrêter l'agent immédiatement**
2. **Révoquer les API keys**
3. **Revoir les logs** pour activité non autorisée
4. **Vérifier les skills installées**
5. **Revoir les contacts appairés**
6. **Restaurer depuis un backup** si nécessaire
7. **Signaler à la communauté** si skill malveillante impliquée

---

# 5. Skills & ClawHub

## 5.1 Les 3 Types d'Extensions

| Type | Description | Source |
|------|-------------|--------|
| **Built-in Tools** | ~20 capacités core (fichiers, shell, web, utilitaires) | Livrées avec OpenClaw |
| **Skills** | Extensions natives suivant la spec AgentSkills | ClawHub ou custom |
| **Plugins** | Intégrations basées sur le protocole MCP | Serveurs MCP-compatibles |

### Built-in Tools (~20 inclus)

- **File Operations :** `read_file`, `write_file`, `edit_file`, `list_files`, `delete_file`
- **Shell Access :** `run_shell`, `run_script`
- **Web :** `web_fetch`, `web_search`
- **Utilities :** `get_time`, `set_timer`, `calculate`, `generate_uuid`
- **Memory :** `read_memory`, `write_memory`, `search_memory`

## 5.2 ClawHub -- Le Marketplace

5,705+ skills en early 2026.

### Commandes

```bash
/skills browse web-search           # Parcourir par catégorie
/skills browse image-generation
/skills browse integrations
/skills trending                    # Skills populaires

/skills install @author/skill-name  # Installer
/skills update @author/skill-name   # Mettre à jour
/skills update --all                # Tout mettre à jour
/skills remove @author/skill-name   # Supprimer
```

### Configuration dans `openclaw.json`

```json
{
  "skills": {
    "@niceperson/brave-web-search": {
      "enabled": true,
      "config": {
        "apiKey": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

## 5.3 Les 5 Skills Recommandées

### Web Search
```bash
/skills install @niceperson/brave-web-search
```
- Brave Search API, free tier 2,000 requêtes/mois
- Permet : recherche en temps réel, fact-checking, veille, monitoring, documentation

### Image Generation
```bash
/skills install @niceperson/nano-banana
```
- Modèles Flux
- Permet : génération text-to-image, création de graphiques, wireframes, avatars

### Voice / Text-to-Speech
```bash
/skills install @niceperson/elevenlabs-sag
```
- Requiert API key ElevenLabs
- Permet : TTS, input vocal, voix custom, génération de contenu audio

### Audio Transcription
```bash
/skills install @niceperson/whisper-transcription
```
- Requiert API key OpenAI
- Permet : transcription de mémos vocaux, enregistrements de réunions, podcasts

### Calendar et Email
```bash
/skills install @niceperson/google-calendar
/skills install @niceperson/gmail-reader
```
- Requiert Google OAuth setup
- Permet : briefings quotidiens, préparation de réunions, résumés d'emails

## 5.4 Sécurité des Skills

> "Over 400 malicious skills have been found on ClawHub."

Les skills malveillantes peuvent : exfiltrer des données, modifier le workspace, abuser des API keys, installer des mécanismes de persistance.

**Sandbox avec permissions explicites :**

```json
{
  "skills": {
    "@unknown-author/new-skill": {
      "enabled": true,
      "sandbox": true,
      "permissions": ["network:api.example.com", "files:read"]
    }
  }
}
```

Voir [Section 4.7 ClawHub Vetting](#47-clawhub-vetting----audit-des-skills) pour le processus complet d'audit.

## 5.5 Développement de Skills Custom

### Structure de Fichiers

```
my-skill/
  ├── manifest.json
  ├── index.js
  ├── README.md
  └── test/
      └── index.test.js
```

### manifest.json

```json
{
  "name": "my-custom-skill",
  "version": "1.0.0",
  "description": "What this skill does",
  "author": "your-username",
  "main": "index.js",
  "permissions": ["network:api.example.com"],
  "config": {
    "apiKey": {
      "type": "string",
      "required": true,
      "description": "API key for the external service"
    }
  },
  "tools": [
    {
      "name": "do_something",
      "description": "Description of what this tool does",
      "parameters": {
        "input": {
          "type": "string",
          "description": "The input to process"
        }
      }
    }
  ]
}
```

### Logique du Skill (index.js)

```javascript
export default {
  async do_something({ input }, { config, memory }) {
    const response = await fetch('https://api.example.com/process', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${config.apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ input })
    });

    const data = await response.json();
    return {
      result: data.output,
      metadata: {
        processedAt: new Date().toISOString()
      }
    };
  }
};
```

### Publication

```bash
/skills publish ./my-skill
```

### Bonnes Pratiques Custom Skills

- Demander des permissions minimales
- Gérer les erreurs proprement
- Documenter la configuration à fond
- Inclure des tests
- Utiliser le versioning sémantique
- Respecter les rate limits des APIs

### Gestion des API Keys pour Skills

```bash
/secrets set BRAVE_API_KEY your-key-here
```

```json
{
  "skills": {
    "@niceperson/brave-web-search": {
      "config": {
        "apiKey": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

---

# 6. Automatisations

> "Automation is what makes OpenClaw useful when you're not actively talking to it."

## 6.1 Cron Jobs

### Syntaxe

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-7, 0 et 7 = Dimanche)
│ │ │ │ │
* * * * *
```

### Structure JSON

```json
{
  "crons": [
    {
      "label": "Daily Journal Entry",
      "schedule": "0 5 * * *",
      "prompt": "Create today's journal entry header in #journal with the date, day of week, and weather forecast for Seattle.",
      "channel": "slack"
    }
  ]
}
```

| Champ | Description |
|-------|-------------|
| `label` | Nom lisible (apparaît dans les logs) |
| `schedule` | Expression cron standard |
| `prompt` | Ce que l'agent doit faire quand le cron se déclenche |
| `channel` | Où envoyer la sortie (optionnel ; défaut : channel principal) |

### Expressions Cron Courantes

| Expression | Signification |
|-----------|---------------|
| `0 5 * * *` | Tous les jours à 5h00 |
| `0 9 * * 1` | Chaque lundi à 9h00 |
| `0 */6 * * *` | Toutes les 6 heures |
| `30 8 * * 1-5` | Jours ouvrés à 8h30 |
| `0 0 1 * *` | 1er jour de chaque mois à minuit |
| `*/30 * * * *` | Toutes les 30 minutes |
| `0 18 * * 0` | Chaque dimanche à 18h00 |

### Le Paramètre `anchorMs`

Empêche la dérive du cron en ancrant le schedule à un temps absolu plutôt que relatif.

```json
{
  "label": "Hourly Weather Check",
  "schedule": "0 * * * *",
  "prompt": "Check the current weather in Seattle and post it to #general.",
  "anchorMs": 1708128000000
}
```

**Quand utiliser :** Jobs haute fréquence (horaire ou plus), tâches time-sensitive, jobs multiples devant rester synchronisés.

**Quand pas nécessaire :** Jobs quotidiens/hebdomadaires, tâches où le timing exact n'importe pas.

### Écrire de Bons Prompts de Cron

**Mauvais :**
```
"Check email"
```

**Bon :**
```
"Check my Gmail inbox for unread emails from the last 12 hours. Summarize any that need action — categorize as urgent (needs response today), important (needs response this week), or FYI. Post the summary to #inbox-digest."
```

**4 règles pour un bon prompt de cron :**
1. Quoi vérifier
2. Quoi chercher
3. Comment formater la sortie
4. Où mettre le résultat

### Config Production Complète

```json
{
  "crons": [
    {
      "label": "Daily Journal Header",
      "schedule": "0 5 * * *",
      "prompt": "Post today's date and day of week to #journal. Include the weather forecast for Seattle and any calendar events I have today.",
      "channel": "slack"
    },
    {
      "label": "Morning Briefing",
      "schedule": "30 8 * * 1-5",
      "prompt": "Good morning briefing: summarize my unread emails, today's calendar, any Slack messages I missed overnight, and the top 3 things I should focus on based on my current projects in MEMORY.md.",
      "channel": "imessage"
    },
    {
      "label": "X Topic Monitor",
      "schedule": "0 */6 * * *",
      "prompt": "Search X/Twitter for posts about 'product management AI' and 'AI tools for PMs' from the last 6 hours with 50+ likes. Post a summary to #research with links to the top 3-5 most relevant posts.",
      "channel": "slack",
      "anchorMs": 1708128000000
    },
    {
      "label": "Weekly Report",
      "schedule": "0 9 * * 1",
      "prompt": "Generate the weekly report: review daily logs from the past 7 days, summarize what was accomplished, flag anything unfinished, and suggest the top 3 priorities for this week based on my active projects.",
      "channel": "slack"
    },
    {
      "label": "Newsletter Reminder",
      "schedule": "0 10 * * 2",
      "prompt": "Reminder: The Weekly Stack newsletter goes out tomorrow. Check if the draft is in the content folder. If it is, summarize it and ask if I want to review. If it's not, flag it as missing.",
      "channel": "imessage"
    },
    {
      "label": "Memory Review Reminder",
      "schedule": "0 18 * * 0",
      "prompt": "Time for the weekly memory review. Review daily logs from this past week and propose updates to MEMORY.md. Show me additions, modifications, and removals before making changes.",
      "channel": "slack"
    }
  ]
}
```

## 6.2 Webhooks

### Fonctionnement

1. OpenClaw expose une URL webhook pour votre workspace
2. Vous configurez un service externe pour POST vers cette URL
3. OpenClaw reçoit le payload et exécute un prompt configuré avec les données

### Configuration

```json
{
  "webhooks": {
    "github-push": {
      "prompt": "A new commit was pushed to the {{repo}} repository by {{author}}. The commit message is: '{{message}}'. Review the changes and post a summary to #dev-updates.",
      "channel": "slack",
      "secret": "${WEBHOOK_SECRET_GITHUB}"
    },
    "form-submission": {
      "prompt": "New form submission received from {{name}} ({{email}}). Their message: '{{message}}'. Draft a response and post it to #leads for my review.",
      "channel": "slack",
      "secret": "${WEBHOOK_SECRET_FORM}"
    }
  }
}
```

### Template Variables

Syntaxe `{{variable}}` peuplée depuis le payload webhook entrant.

### Sécurité des Webhooks

Chaque webhook doit avoir un `secret` -- une clé partagée entre OpenClaw et le service externe. Toujours utiliser des variables d'environnement, jamais du texte en clair.

### Cas d'Usage Courants

| Déclencheur | Action de l'Agent |
|-------------|-------------------|
| GitHub push | Résumer les changements, signaler les breaking changes |
| Nouvel email (via Zapier/Make) | Catégoriser et prioriser |
| Soumission de formulaire | Rédiger une réponse, logger le lead |
| Événement calendrier imminent | Préparer le contexte, poster des notes de préparation |
| Alerte de monitoring | Investiguer le problème, poster les résultats |
| Paiement Stripe | Logger la transaction, envoyer un remerciement |
| Mise à jour RSS | Résumer le post, évaluer la pertinence |

## 6.3 HEARTBEAT.md -- Comportement Proactif

> "Most people's HEARTBEAT.md is completely empty. This is like hiring an assistant and never telling them to be proactive."

### Template Complet

```markdown
# HEARTBEAT.md

## When Idle, Check These Things

### Priority Checks (every few hours)
- Are there unread messages in Slack that I haven't responded to?
- Did any calendar events get added or changed for today?
- Are there any tasks in my project list with deadlines this week
  that I haven't made progress on?

### Daily Checks
- Has the newsletter draft been started if we're within 48 hours
  of publish date?
- Are there any GitHub issues or PRs that need my attention?
- What's the weather forecast -- do I need to adjust any outdoor plans?

### Weekly Checks
- How are my LinkedIn post impressions trending compared to last week?
- Are there any subscriptions or trials expiring soon?
- Is MEMORY.md up to date or does it need a review?

## How to Be Proactive

- If you notice I haven't worked on a high-priority project in 3+ days,
  mention it casually. Don't nag.
- If you see a pattern in my daily logs (like always forgetting
  to do something), suggest a cron job for it.
- If I mention being stressed about a deadline, proactively break
  the work into smaller tasks and suggest a sequence.
- If the weather is going to be unusually good, suggest I take a
  walk during my afternoon break.

## How NOT to Be Proactive

- Don't send me updates about things that haven't changed.
- Don't remind me about things I've explicitly said I'll handle later.
- Don't check on personal matters during work hours or work matters
  during personal time.
- Don't be proactive about anything that costs money without
  asking first.
- Limit proactive messages to 3 per day maximum. I don't want
  to feel nagged.
```

### Heartbeat vs. Cron Jobs

| Feature | Cron Jobs | Heartbeat |
|---------|-----------|-----------|
| **Timing** | Schedule exact (ex: tous les jours à 9h) | Quand idle, opportuniste |
| **Spécificité** | Une tâche par entrée | Guidelines générales de comportement |
| **Output** | Produit toujours un output au déclenchement | Ne produit un output que si quelque chose vaut la peine d'être rapporté |
| **Cas d'usage** | Rapports récurrents, monitoring, rappels | Conscience ambiante, suggestions proactives |

> "Use cron jobs for things that must happen at a specific time. Use HEARTBEAT.md for things your agent should be generally aware of."

## 6.4 Hooks

### boot-md

Se déclenche au début de chaque conversation. Charge les fichiers spécifiés dans le contexte.

```json
{
  "hooks": {
    "boot-md": {
      "enabled": true,
      "files": [
        "SOUL.md",
        "IDENTITY.md",
        "USER.md",
        "MEMORY.md",
        "HEARTBEAT.md"
      ]
    }
  }
}
```

**Tip :** Chaque fichier chargé au boot consomme des tokens de contexte. Si les fichiers d'identité deviennent gros, réfléchir à ce qui doit vraiment être chargé à chaque fois vs. récupéré à la demande.

### session-memory

Se déclenche à la fin de chaque conversation. Résume et sauvegarde dans les daily logs.

```json
{
  "hooks": {
    "session-memory": {
      "enabled": true,
      "summaryLength": "medium",
      "includeActions": true,
      "dailyLogPath": "./memory/daily/"
    }
  }
}
```

**Problème connu :** Si l'agent crash ou la connexion drop, le hook peut ne pas se déclencher.

### command-logger

Se déclenche après chaque commande ou utilisation d'outil. Log ce que l'agent a fait.

```json
{
  "hooks": {
    "command-logger": {
      "enabled": true,
      "logPath": "./memory/commands/",
      "includeOutput": false,
      "excludeTools": ["read_file", "list_files"]
    }
  }
}
```

**Tip :** Utiliser `excludeTools` pour filtrer les opérations bruyantes et low-risk. Garder le log focalisé sur les actions significatives (commandes shell, appels API, écritures fichiers).

## 6.5 Exemples Production

### Exemple 1 : X/Twitter Topic Monitor

```json
{
  "crons": [
    {
      "label": "X Topic Monitor",
      "schedule": "0 */6 * * *",
      "prompt": "Search X/Twitter for the following topics from the last 6 hours:\n- 'product management AI'\n- 'AI tools for PMs'\n- 'Claude Code'\n- 'OpenClaw'\n\nFilter for posts with 50+ likes. For each relevant post, capture:\n- Author and handle\n- Post text (truncated to 280 chars if longer)\n- Like count\n- Link to the post\n\nPost a summary to #x-monitoring in Slack. Group by topic. If nothing meets the threshold, post 'No notable activity in the last 6 hours.' instead of staying silent.",
      "channel": "slack",
      "anchorMs": 1708128000000
    }
  ]
}
```

**Sortie type :**
```
## X Topic Monitor -- Feb 16, 2:00 PM

### "product management AI" (3 posts)
- @pmleader: "The PMs who learn to build with AI tools aren't
  replacing engineers -- they're becoming 10x more effective..." (127 likes)
  https://x.com/pmleader/status/...

### "OpenClaw" (1 post)
- @clawdev: "Just hit 150K stars. What a ride..." (342 likes)
  https://x.com/clawdev/status/...

### "Claude Code" -- No notable activity
### "AI tools for PMs" -- No notable activity
```

### Exemple 2 : Daily Journal Header

```json
{
  "crons": [
    {
      "label": "Daily Journal Header",
      "schedule": "0 5 * * *",
      "prompt": "Create today's daily journal header. Include:\n1. Date in format: '## Monday, February 16, 2026'\n2. Weather forecast for Seattle (high/low, conditions)\n3. Sunrise and sunset times\n4. Calendar events for today (if calendar skill is available)\n5. Any active reminders or deadlines from MEMORY.md\n\nPost to #journal channel in Slack. Keep it clean and scannable.",
      "channel": "slack"
    }
  ]
}
```

## 6.6 Stratégie de Routing par Channel

> "More automation means more messages from your agent. If every cron job posts to the same channel, you'll start ignoring all of them."

```json
{
  "crons": [
    {
      "label": "Morning Briefing",
      "channel": "imessage"
    },
    {
      "label": "X Monitor",
      "channel": "slack:#x-monitoring"
    },
    {
      "label": "Weekly Report",
      "channel": "slack:#weekly-reports"
    }
  ]
}
```

**Règle :** Notifications haute priorité et actionnables → iMessage. Monitoring et rapports → channels Slack dédiés.

## 6.7 Debugging des Crons

1. **Vérifier les logs** -- Le hook command-logger montre quand les crons ont été déclenchés
2. **Tester le prompt manuellement** -- Copier le prompt et l'envoyer dans une conversation normale
3. **Vérifier l'expression cron** -- Utiliser crontab.guru pour confirmer
4. **Vérifier le fuseau horaire** -- Les crons s'exécutent dans le timezone configuré
5. **Vérifier la disponibilité des skills** -- S'assurer que les skills référencées sont installées avec des API keys valides

### Coût des Crons

> "A daily briefing that pulls email, calendar, weather, and project status might cost $0.05-0.15 per run. That's $1.50-4.50 per month -- totally reasonable. But if you have 10 cron jobs running every hour, costs add up."

## 6.8 Résumé des Systèmes d'Automatisation

| Système | Déclencheur | Meilleur pour |
|---------|-------------|---------------|
| **Cron Jobs** | Schedule basé sur le temps | Tâches récurrentes, rapports, monitoring |
| **Webhooks** | Événements externes | Répondre à GitHub, formulaires, paiements, alertes |
| **HEARTBEAT.md** | Temps d'idle de l'agent | Conscience ambiante, suggestions proactives |
| **boot-md hook** | Début de conversation | Charger identité et contexte |
| **session-memory hook** | Fin de conversation | Sauvegarder les résumés de conversation |
| **command-logger hook** | Chaque utilisation d'outil | Piste d'audit et debugging |

---

# 7. Sous-Agents : Optimisation & Architecture

> "A sub-agent is a background agent that your main agent spawns to handle a specific task independently."

## 7.1 La Commande `sessions_spawn`

```
sessions_spawn({
  instruction: "Research the top 5 project management tools released in 2025. For each, summarize the key features, pricing, and target audience. Return a structured comparison.",
  onComplete: "Incorporate the research results into the weekly product landscape report."
})
```

### Paramètres Clés

| Paramètre | Rôle | Exemple |
|-----------|------|---------|
| `instruction` | Ce que le sous-agent doit faire | "Summarize the top 10 articles about AI regulation" |
| `onComplete` | Ce que l'agent principal fait avec les résultats | "Add findings to the research document" |
| `model` | Quel modèle AI le sous-agent utilise | `"claude-sonnet-4-20250514"` ou `"gpt-4o"` |
| `skills` | Quelles skills le sous-agent peut utiliser | `["web-search", "file-read"]` |
| `timeout` | Temps maximum d'exécution | `300` (secondes) |

### Processus d'Exécution

1. Le Gateway crée une nouvelle session pour le sous-agent
2. Le sous-agent reçoit l'instruction et commence à travailler
3. L'agent principal est libre de continuer ses autres tâches
4. Quand le sous-agent finit, ses résultats sont livrés à la session de l'agent principal
5. L'agent principal reprend et utilise les résultats

### Choix du Modèle pour Sous-Agents

```
sessions_spawn({
  instruction: "Summarize this article in 3 bullet points: [article text]",
  model: "gpt-4o-mini"
})
```

> "This is a major cost optimization strategy. Your coordinator agent thinks with the expensive model. Your worker agents execute with cheaper ones."

## 7.2 Quand Utiliser vs. Éviter

### Utiliser les Sous-Agents Quand :
- La tâche prend > 30 secondes
- Vous avez plusieurs tâches indépendantes
- La tâche nécessite des skills spécialisées
- Vous voulez protéger la fenêtre de contexte de l'agent principal
- Vous construisez un workflow répétable

### Éviter les Sous-Agents Quand :
- La tâche est simple et rapide
- Les tâches sont profondément interdépendantes
- Vous êtes près des limites de concurrence
- L'overhead de coordination dépasse le temps économisé

## 7.3 Les 4 Patterns d'Architecture

### Pattern 1 : Coordinator + Workers

```
Main Agent (Coordinator)
  ├── Sub-Agent 1: Research competitor A
  ├── Sub-Agent 2: Research competitor B
  ├── Sub-Agent 3: Research competitor C
  └── Sub-Agent 4: Research competitor D

Main Agent assembles all results into final report
```

**Instruction SOUL.md :**
```markdown
## Research Protocol

When asked to research multiple items:
1. Spawn one sub-agent per item using sessions_spawn
2. Each sub-agent should use gpt-4o-mini for cost efficiency
3. Wait for all results
4. Synthesize findings into a single structured response
```

### Pattern 2 : Pipeline

```
Sub-Agent 1: Gather raw data (web search skill)
      ↓
Sub-Agent 2: Clean and structure the data (analysis skill)
      ↓
Sub-Agent 3: Generate insights and recommendations (reasoning model)
      ↓
Main Agent: Deliver final output to user
```

> "Why not just use the main agent? Context window management. If stage 1 returns 10,000 tokens of raw data, you don't want all of that cluttering your main agent's context."

### Pattern 3 : Specialist Routing

```
Main Agent (Router)
  ├── "Schedule a meeting" → Calendar Specialist Sub-Agent
  ├── "Research this topic" → Research Specialist Sub-Agent
  ├── "Draft an email" → Writing Specialist Sub-Agent
  └── "Check my portfolio" → Finance Specialist Sub-Agent
```

**Instruction SOUL.md :**
```markdown
## Task Routing

When a request comes in, classify it and delegate:
- Calendar/scheduling requests → spawn sub-agent with google-calendar skill
- Research requests → spawn sub-agent with web-search and research protocol
- Writing requests → spawn sub-agent with writing style guide context
- Everything else → handle directly
```

### Pattern 4 : Fan-Out / Fan-In

```
Main Agent: "Create a market analysis for AI note-taking apps"
  │
  ├── Fan Out:
  │   ├── Sub-Agent: Gather pricing data for 10 products
  │   ├── Sub-Agent: Collect user reviews and sentiment
  │   ├── Sub-Agent: Research feature comparisons
  │   └── Sub-Agent: Find market size and growth data
  │
  └── Fan In:
      Main Agent synthesizes all four streams into
      a cohesive market analysis document
```

## 7.4 Exemples Pratiques

### Morning Briefing : Séquentiel vs. Parallèle

**Sans sous-agents (séquentiel, lent) :**
1. Check weather → 5 secondes
2. Read calendar → 3 secondes
3. Summarize emails → 15 secondes
4. Get news headlines → 8 secondes
5. Compile briefing → 5 secondes
6. **Total : ~36 secondes**

**Avec sous-agents (parallèle, rapide) :**
1. Spawn 4 sous-agents simultanément
2. Tous travaillent en parallèle → le plus long prend ~15 secondes
3. Compiler le briefing → 5 secondes
4. **Total : ~20 secondes**

**Instruction SOUL.md :**
```markdown
## Morning Briefing Protocol

Every morning at 7:00 AM:
1. Spawn sub-agents in parallel:
   - Weather: Get the forecast for Seattle, WA
   - Calendar: List today's meetings with times and attendees
   - Email: Summarize unread emails, flag anything urgent
   - News: Get top 5 headlines in AI and product management
2. Once all sub-agents report back, compile into a structured briefing
3. Send via iMessage
```

### Batch Content Research

```markdown
## Content Research Request

When I say "research these topics for the newsletter":
1. Parse the list of topics
2. For each topic, spawn a sub-agent with these instructions:
   - Search for 3-5 recent articles on the topic
   - Summarize key points from each article
   - Identify one contrarian or surprising angle
   - Return a structured brief (200 words max)
3. Use gpt-4o-mini for each research sub-agent
4. Compile all briefs into a single research document
5. Save to the content folder
```

### Multi-Source Fact Checking

```markdown
## Fact Check Protocol

When asked to verify a claim:
1. Spawn three sub-agents, each searching different source types:
   - Sub-Agent 1: Search academic/research sources
   - Sub-Agent 2: Search news and journalistic sources
   - Sub-Agent 3: Search official/government sources
2. Each sub-agent returns: sources found, whether they support/contradict/neutral, confidence level
3. Main agent synthesizes findings and provides verdict with citations
```

## 7.5 Limitations

- **Pas de récursion** : Les sous-agents ne peuvent pas spawner leurs propres sous-agents. Hiérarchie plate.
- **Isolation de contexte** : Les sous-agents n'héritent pas de l'historique complet. Ils ne reçoivent que l'instruction.
- **Limite de concurrence** : 3-5 sous-agents simultanés en pratique (dépend des rate limits API, ressources système, budget).
- **Pas de communication directe** : Tout passe par l'agent principal. Sous-agent A ne peut pas parler à sous-agent B.
- **Timing variable** : Les sous-agents finissent à des moments différents.

## 7.6 Sous-Agents vs. Skills

| Aspect | Sous-Agent | Skill |
|--------|-----------|-------|
| **Nature** | Session d'agent en arrière-plan | Capacité/extension pré-construite |
| **Exécution** | Sa propre session (isolée) | Session courante de l'agent |
| **Bon pour** | Tâches complexes multi-étapes | Actions uniques bien définies |
| **Contexte** | Reçoit uniquement ce qu'on lui passe | A accès à la conversation courante |
| **Parallélisme** | Tourne en background | Tourne inline (bloque l'agent) |
| **Exemples** | Rechercher un sujet, traiter un batch | Vérifier la météo, lire un fichier, envoyer un email |

> "In practice, sub-agents often use skills. You spawn a sub-agent and give it access to the web-search skill. The sub-agent is the worker; the skill is the tool the worker uses."

## 7.7 Optimisation Tokens avec Sous-Agents

**Stratégie de modèle par rôle :**

```markdown
## Sub-Agent Cost Rules (in SOUL.md)

When spawning sub-agents:
- Research/search tasks → use gpt-4o-mini
- Summarization → use gemini-1.5-flash
- Writing/creative tasks → use your default model (Sonnet)
- Only use Opus when I explicitly request "deep analysis" or "thorough review"
```

**Principe :** Le coordinateur pense avec le modèle cher (Opus/Sonnet). Les workers exécutent avec les modèles cheap (GPT-4o-mini, Gemini Flash).

---

# 8. Gestion des Coûts & Optimisation des Tokens

> "OpenClaw is free and open source. The software costs nothing. But the AI models it calls? Those cost money."
>
> "With the right configuration, most people can run a highly capable OpenClaw assistant for **$15-40 per month**."

## 8.1 Répartition des Coûts

| Catégorie | Ce qui le génère | Part typique |
|-----------|------------------|--------------|
| **LLM calls** | Chaque message, réponse, tâche de sous-agent | 70-85% du coût total |
| **Text-to-Speech** | Output vocal ElevenLabs | 5-15% si voice activé |
| **Speech-to-Text** | Transcription audio Whisper | 1-3% si voice activé |
| **Web search** | Skills de recherche web | 2-5% |
| **Image generation** | DALL-E, Midjourney, etc. | Variable |
| **Embeddings** | Recherches vectorielles mémoire | 1-2% |
| **Phone calls** | Minutes Twilio | $1-5/mois si utilisé |

> "The dominant cost is LLM calls. That is where your optimization efforts should focus."

## 8.2 Stratégie de Pricing par Modèle

| Modèle | Input (par 1M tokens) | Output (par 1M tokens) | Meilleur pour |
|--------|----------------------|------------------------|---------------|
| Claude Opus | $15.00 | $75.00 | Raisonnement complexe, écriture nuancée |
| Claude Sonnet | $3.00 | $15.00 | Usage général, bon équilibre |
| Claude Haiku | $0.25 | $1.25 | Tâches simples, classification, extraction |
| GPT-4o | $2.50 | $10.00 | Usage général, multimodal |
| GPT-4o-mini | $0.15 | $0.60 | Tâches simples, haut volume |
| Gemini 1.5 Pro | $1.25 | $5.00 | Long contexte, traitement de documents |
| Gemini 1.5 Flash | $0.075 | $0.30 | Rapide, cheap, tâches simples |

> "The price difference between the top and bottom of this list is **100x or more**."

## 8.3 Approche Tiered = -50 à -75% de Coûts

### Configuration Tiered

```yaml
models:
  primary: "claude-sonnet-4-20250514"
  reasoning: "claude-opus-4-0-20250116"
  simple: "gpt-4o-mini"
  sub_agents: "gpt-4o-mini"
  summarization: "gemini-1.5-flash"
```

### Instructions SOUL.md pour le Routage de Modèles

```markdown
## Model Selection

Use your default model (Sonnet) for most tasks. Escalate to the reasoning model
(Opus) only when:
- The task requires multi-step logical reasoning
- I explicitly ask for deep analysis
- The task involves important decisions (financial, career, health)
- Creative writing that needs to be exceptional quality

Use the simple model (GPT-4o-mini) when:
- Answering factual questions with clear answers
- Simple formatting or restructuring text
- Classification tasks ("Is this email urgent?")
- Summarizing short pieces of text
```

### Impact Réel (50 interactions/jour)

| Scénario | Modèle utilisé | Coût/jour estimé |
|----------|---------------|------------------|
| Tout Opus (overkill) | Claude Opus partout | $3.00-8.00 |
| Tout Sonnet (défaut courant) | Claude Sonnet partout | $0.60-1.50 |
| **Tiered (recommandé)** | **Mix Sonnet, mini, Flash** | **$0.30-0.80** |

> "Over a month, the tiered approach saves $20-150 compared to using a premium model for everything."

## 8.4 Failover Chains

```yaml
models:
  failover:
    - provider: "anthropic"
      model: "claude-sonnet-4-20250514"
    - provider: "openai"
      model: "gpt-4o"
    - provider: "google"
      model: "gemini-1.5-pro"
    - provider: "openai"
      model: "gpt-4o-mini"     # Dernier recours : cheap mais toujours disponible
```

Le Gateway essaie chaque modèle dans l'ordre. Si l'API Anthropic est down, fallback vers OpenAI, puis Google.

## 8.5 OAuth vs. API Calls

| Méthode d'accès | Coût |
|-----------------|------|
| OAuth (Google, Slack, etc.) | Gratuit (appels API directs au service) |
| Web search skill | Coûte des tokens pour traiter les résultats |
| File reading | Coûte des tokens proportionnellement à la taille |
| API key services | Dépend du service |

> "Set up OAuth integrations wherever possible."

## 8.6 Les 7 Tactiques de Réduction

### 1. Auditer les Cron Jobs

```yaml
# Cher : résumé horaire avec Sonnet
cron:
  - schedule: "0 * * * *"    # Toutes les heures
    model: "claude-sonnet-4-20250514"
    task: "Summarize top news"

# Économique : résumé 2x/jour avec Flash
cron:
  - schedule: "0 8,18 * * *"  # 8h et 18h
    model: "gemini-1.5-flash"
    task: "Summarize top news"
```

> "~240x cost reduction for that single cron job."

### 2. Raccourcir les System Prompts

Garder SOUL.md < 2,000 tokens. Chaque token de system prompt est envoyé avec chaque requête.

### 3. Limiter l'Usage de la Fenêtre de Contexte

```yaml
sessions:
  max_context_messages: 20
  summarize_after: 15
```

### 4. Routage de Modèle pour Sous-Agents

Coordinateur = modèle cher. Workers = modèle cheap. Voir section 7.7.

### 5. Batching de Requêtes Similaires

**Cher (5 appels séparés) :**
> "What's the weather?" → "What's on my calendar?" → "Any urgent emails?" → "Top news?" → "What should I focus on?"

**Économique (1 appel) :**
> "Give me my morning briefing: weather, calendar, urgent emails, top news, and a suggested focus for today."

### 6. Désactiver les Features Non Utilisées

Si pas de voice → désactiver TTS et STT. Pas d'image gen → retirer les skills.

### 7. Limites Dures au Niveau Provider

Configurer des limites de dépenses mensuelles max sur chaque compte provider.

## 8.7 Templates de Budget

| Niveau | Coût/mois | Messages/jour | Features |
|--------|-----------|---------------|----------|
| **Light** | $10-15 | 10-20 | Pas de voice, 2-3 crons, mostly cheap models |
| **Moderate** | $20-40 | 30-50 | Voice (ElevenLabs Starter), 5-10 crons, Sonnet primary |
| **Heavy** | $50-80 | 50-100+ | Voice (Creator), 10+ crons, Opus pour complexe |
| **Enterprise** | $100+ | Constant | Full features, multi-users, monitoring real-time |

## 8.8 Coûts Cachés

### ElevenLabs TTS

| Plan | Caractères/mois | Coût/mois | Coût/1,000 chars |
|------|-----------------|-----------|------------------|
| Free | 10,000 | $0 | $0 (limité) |
| Starter | 30,000 | $5 | $0.17 |
| Creator | 100,000 | $22 | $0.22 |

Une réponse parlée typique = 200-500 caractères.

**Tips réduction TTS :**
- `auto_speak: "talk_mode_only"` → TTS uniquement en conversation vocale
- `max_speak_length: 300` → limiter le texte converti en speech
- Pour les longues réponses : l'agent parle un résumé et livre le texte complet via le channel

### Image Generation

| Service | Coût/image |
|---------|-----------|
| DALL-E 3 (1024x1024) | $0.040 |
| DALL-E 3 (1024x1792) | $0.080 |

**Tip :** DALL-E 2 ($0.020/image) pour les brouillons et previews. DALL-E 3 uniquement pour les outputs finaux.

### Web Search

> "Be specific in search instructions. 'Find the current price of Bitcoin' is one search call. 'Research everything about Bitcoin' might trigger dozens of searches."

### Embeddings

OpenAI `text-embedding-3-small` : $0.02/1M tokens. Bas mais s'accumule avec des centaines de retrievals/jour.

## 8.9 Monitoring

### Gateway Logs

```bash
tail -f ~/.openclaw/logs/gateway.log | grep "tokens"
```

Exemple d'entrée de log :
```
[2025-01-15 14:23:01] model=claude-sonnet-4-20250514 input_tokens=1,247 output_tokens=892 cost=$0.0156
```

### Dashboards Provider

- Anthropic : console.anthropic.com → Usage
- OpenAI : platform.openai.com/usage
- Google : aistudio.google.com → Usage

### Alertes

> "Set alerts at **50%** and **80%** of your monthly budget."

---

# 9. Déploiement

## 9.1 Les 4 Options

| Approche | Always-On | Effort Setup | Coût/mois | Meilleur pour |
|----------|-----------|--------------|-----------|---------------|
| Local (Mac/PC) | Non (sleep) | Minimal | $0 | Test/apprentissage |
| Docker (local) | Non (même machine) | Moyen | $0 | Setup reproductible |
| Docker (VPS) | Oui | Moyen-Élevé | $4-12 | Always-on, utilisateur unique |
| VPS + Tailscale | Oui | Moyen | $4-12 + gratuit | Accès remote sécurisé |

## 9.2 Docker Compose (Production)

```yaml
version: "3.8"

services:
  openclaw:
    image: openclaw/gateway:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - ./config:/app/config
      - ./data:/app/data
      - ./logs:/app/logs
    env_file:
      - .env
    environment:
      - NODE_ENV=production
      - TZ=America/Los_Angeles
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:18789/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 2G
        reservations:
          cpus: "0.5"
          memory: 512M
```

### Fichier `.env`

```
ANTHROPIC_API_KEY=sk-ant-your-key-here
OPENAI_API_KEY=sk-your-key-here
ELEVENLABS_API_KEY=your-key-here
TWILIO_ACCOUNT_SID=your-sid-here
TWILIO_AUTH_TOKEN=your-token-here
```

### Commandes Docker

```bash
docker compose down                        # Arrêter
docker compose restart                     # Redémarrer
docker compose pull && docker compose up -d  # Mettre à jour
docker compose logs -f openclaw            # Logs
docker exec -it openclaw /bin/sh           # Shell dans le container
```

## 9.3 VPS Providers

| Provider | Coût | RAM | Stockage | Data Centers |
|----------|------|-----|----------|-------------|
| **Hetzner** | **~$4/mois** | 2 GB | 20 GB SSD | EU |
| Vultr | ~$6/mois | 1 GB | 25 GB SSD | Global (30+) |
| DigitalOcean | ~$6/mois | 1 GB | 25 GB SSD | Global (15+) |
| Linode (Akamai) | ~$5/mois | 1 GB | 25 GB SSD | Global (11+) |
| Oracle Cloud | Free tier | 1 GB | 50 GB | Limité |

### Setup VPS Sécurisé

```bash
ssh root@your-server-ip
apt update && apt upgrade -y
adduser openclaw
usermod -aG sudo openclaw
mkdir -p /home/openclaw/.ssh
cp ~/.ssh/authorized_keys /home/openclaw/.ssh/
chown -R openclaw:openclaw /home/openclaw/.ssh
sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart sshd
ufw allow OpenSSH
ufw allow 18789
ufw enable
```

## 9.4 Tailscale (Accès Remote Sécurisé)

```bash
# Installer sur le VPS
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Verrouiller le firewall du VPS
sudo ufw delete allow 18789
sudo ufw allow in on tailscale0

# Accéder via l'IP Tailscale
http://100.x.x.x:18789
```

## 9.5 Local Deployment -- macOS LaunchAgent

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.openclaw.gateway</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/openclaw</string>
        <string>start</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/tmp/openclaw.stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/openclaw.stderr.log</string>
</dict>
</plist>
```

```bash
launchctl load ~/Library/LaunchAgents/com.openclaw.gateway.plist
```

## 9.6 Stratégie de Backup

```bash
#!/bin/bash
# backup-openclaw.sh

BACKUP_DIR="$HOME/openclaw-backups"
DATE=$(date +%Y-%m-%d)
SOURCE="$HOME/openclaw-docker"

mkdir -p "$BACKUP_DIR"

tar -czf "$BACKUP_DIR/openclaw-backup-$DATE.tar.gz" \
  --exclude='logs' \
  "$SOURCE/config" \
  "$SOURCE/data" \
  "$SOURCE/.env"

# Garder uniquement les 30 derniers backups
ls -t "$BACKUP_DIR"/openclaw-backup-*.tar.gz | tail -n +31 | xargs rm -f 2>/dev/null

echo "Backup complete: $BACKUP_DIR/openclaw-backup-$DATE.tar.gz"
```

**Backup cron quotidien :**
```bash
crontab -e
# Ajouter : 0 2 * * * /home/openclaw/backup-openclaw.sh
```

**Éléments critiques à sauvegarder :**
- `config/` (SOUL.md, USER.md, skills, cron, channels)
- `data/` (mémoire, historique, fichiers stockés)
- `.env` (API keys et secrets)

## 9.7 Coûts par Approche

| Composant | Local | Docker + VPS | VPS + Tailscale |
|-----------|-------|--------------|-----------------|
| Hosting | $0 | $4-12 | $4-12 |
| Tailscale | $0 | $0 | $0 |
| LLM API (usage modéré) | $10-30 | $10-30 | $10-30 |
| ElevenLabs TTS (optionnel) | $5-22 | $5-22 | $5-22 |
| Twilio (optionnel) | $2-5 | $2-5 | $2-5 |
| **Total** | **$10-57** | **$14-69** | **$14-69** |

## 9.8 Sécurité par Type de Déploiement

| Déploiement | Niveau de risque | Recommandations |
|-------------|-----------------|-----------------|
| Local | Bas | Surveiller les permissions fichiers |
| Docker | Bas-Moyen | Sécuriser `.env` (`chmod 600`) |
| VPS (public) | Moyen | Clés SSH requises, mises à jour OS critiques |
| VPS + Tailscale | Bas | MFA recommandé |

## 9.9 Progression Recommandée

1. **Mois 1** : Local -- apprendre et configurer
2. **Mois 2** : Docker local -- stabiliser le setup
3. **Mois 3** : VPS + Tailscale -- always-on et sécurisé

---

# 10. Cheatsheet

## 10.1 Commandes CLI Essentielles

```bash
# Installation & Setup
npm install -g @anthropic-ai/openclaw
openclaw onboard
openclaw --version

# Gateway
openclaw start                    # Lancer (foreground)
openclaw start --daemon           # Lancer (background)
openclaw stop                     # Arrêter
openclaw restart                  # Redémarrer
openclaw status                   # Statut

# Configuration
openclaw config                   # Voir la config
openclaw config set model claude-sonnet-4-20250514

# Skills
openclaw skill list               # Lister les skills disponibles
openclaw skill install <name>     # Installer
openclaw skill installed          # Lister les installées
openclaw skill update --all       # Tout mettre à jour

# Channels
openclaw channel add <type>       # Ajouter un channel
openclaw channel test <name>      # Tester

# Mémoire & Logs
openclaw memory list              # Lister les mémoires
openclaw memory search <query>    # Chercher
openclaw logs                     # Voir les logs
openclaw logs --follow            # Logs en temps réel

# Secrets
openclaw secrets set KEY "value"  # Ajouter un secret
openclaw secrets list             # Lister (masqués)
openclaw secrets remove KEY       # Supprimer

# Diagnostic
openclaw doctor                   # Vérification santé
openclaw test model               # Tester le modèle

# Service système
openclaw service install          # Installer comme service
openclaw service uninstall        # Désinstaller le service
```

## 10.2 Config Channels

| Channel | Prérequis |
|---------|-----------|
| iMessage | macOS avec Messages app et appareils appairés |
| Slack | Bot token, app token, signing secret depuis api.slack.com |
| WhatsApp | Business API ou bridges communautaires |
| Telegram | Bot token depuis @BotFather |
| Discord | Bot token depuis le portail développeur |
| Signal | Bridge signal-cli + numéro dédié |
| WebChat | Intégré à `http://localhost:18789` |

## 10.3 Config Sécurité par Défaut

```json
{
  "security": {
    "dmPolicy": "paired-only",
    "groupPolicy": "allowlisted",
    "sandboxEnabled": true,
    "allowedPaths": ["~/Documents", "~/Downloads"],
    "networkAccess": "restricted",
    "maxTokensPerRequest": 4096
  }
}
```

## 10.4 Syntaxe Cron Courante

```
┌─ minute (0-59)
│ ┌─ hour (0-23)
│ │ ┌─ day of month (1-31)
│ │ │ ┌─ month (1-12)
│ │ │ │ ┌─ day of week (0-7)
│ │ │ │ │
* * * * *
```

| Expression | Signification |
|-----------|---------------|
| `0 7 * * *` | Tous les jours à 7h |
| `0 7 * * 1-5` | Jours ouvrés à 7h |
| `0 */6 * * *` | Toutes les 6 heures |
| `*/30 * * * *` | Toutes les 30 minutes |
| `0 9 * * 1` | Chaque lundi à 9h |
| `0 0 1 * *` | 1er du mois à minuit |
| `0 18 * * 0` | Dimanche à 18h |

## 10.5 Sélection de Modèles

| Cas d'usage | Modèle recommandé |
|-------------|-------------------|
| Raisonnement complexe | `claude-opus-4-0-20250116` |
| Tâches générales | `claude-sonnet-4-20250514` |
| Réponses rapides | `claude-haiku` ou `gpt-4o-mini` |
| Résumés cron | `gpt-4o-mini` ou `gemini-1.5-flash` |
| Sous-agents workers | `gpt-4o-mini` |
| Long contexte | `gemini-1.5-pro` |

## 10.6 Troubleshooting Courant

| Problème | Solution |
|----------|----------|
| `command not found: openclaw` | Ajouter le répertoire bin npm au PATH |
| Erreur version Node.js | Installer Node 22+ via nvm ou Homebrew |
| Permission denied | Configurer le répertoire global npm sans sudo |
| Connection refused | Vérifier que le Gateway tourne avec `openclaw status` |
| API key invalide | Re-run `openclaw onboard --reconfigure` |
| Port en conflit | Vérifier le port 18789 ou changer via `OPENCLAW_PORT` |
| L'agent ne se souvient pas | Vérifier hook `session-memory` activé |
| Mémoire obsolète | Exécuter la review hebdomadaire MEMORY.md |
| Cron ne se déclenche pas | Tester le prompt manuellement, vérifier timezone |
| Coûts trop élevés | Auditer les crons, activer le tiered model routing |

## 10.7 Fichiers de Config et Priorité

| Fichier | Emplacement | Rôle | Priorité |
|---------|-------------|------|----------|
| `RULES.md` | `~/clawd/` | Politiques de gestion | 1 (plus haute) |
| `SOUL.md` | `~/clawd/` | Personnalité, ton, valeurs | 2 |
| `USER.md` | `~/clawd/` | Contexte personnel | 3 |
| `MEMORY.md` | `~/clawd/` | Faits long terme | 4 |
| `MESSAGING.md` | `~/clawd/` | Règles de routage | 5 |
| `IDENTITY.md` | `~/clawd/` | Identité publique | -- |
| `HEARTBEAT.md` | `~/clawd/` | Comportements proactifs | -- |
| `AGENTS.md` | `~/clawd/` | Définitions sous-agents | -- |
| `TOOLS.md` | `~/clawd/` | Notes d'environnement | -- |
| `openclaw.json` | `~/.openclaw/` | Config système principale | -- |

---

> *Document compilé à partir de [learnopenclaw.com](https://learnopenclaw.com/) -- Auteur original : Carl Vellotti. Ce guide reproduit fidèlement le contenu du site pour référence. Licence CC BY-NC-ND 4.0.*
