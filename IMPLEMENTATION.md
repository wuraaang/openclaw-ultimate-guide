# IMPLEMENTATION.md — Guide d'Implémentation pour Claude Code sur VPS

> Instructions complètes pour que Claude Code (sur le VPS Hostinger) analyse les gaps entre `openclaw-config` et les best practices du guide, puis les implémente.

---

## Contexte

- **VPS** : Hostinger, Debian/Ubuntu, Docker
- **OpenClaw** : v2026.2.17, container Docker (`/docker/openclaw-1qn2/data/`)
- **Config workspace** : `/docker/openclaw-1qn2/data/.openclaw/agents/main/agent/`
- **Repo GitHub** : `wuraaang/openclaw-config`
- **Proxy** : CLIProxyAPI (route Claude Code vers OpenClaw)

### Fichiers actuels dans openclaw-config

```
SOUL.md          ✅ Solide (personnalité, sécurité, anti-patterns)
USER.md          ✅ Solide (identité, skills, projets, préférences)
MEMORY.md        ✅ Solide (règles, infra, leçons, projets)
IDENTITY.md      ⚠️  Template vide — à remplir
HEARTBEAT.md     ⚠️  Minimaliste — manque les checks proactifs
TOOLS.md         ⚠️  Template par défaut — à personnaliser
AGENTS.md        ✅ Bon (conventions session, mémoire, sécurité)
skills/          ✅ Skills custom installés (token-optimization, seo-geo, recherche-web, etc.)
memory/          ✅ Daily logs + projects + veille
```

---

## Analyse des Gaps

### Gap 1 : IDENTITY.md vide

**Problème** : Le fichier est le template par défaut. Aucune identité définie.

**Impact** : Pas d'avatar cohérent, pas de personnalité visuelle, les skills TTS/image n'ont rien à utiliser.

**Action** : Remplir avec l'identité "Serviteur Royal" cohérente avec SOUL.md.

### Gap 2 : HEARTBEAT.md minimaliste

**Problème** : Contient seulement Rule Zero + règles SearXNG/token-optimization. Pas de checks proactifs.

**Impact** : L'agent ne fait rien pendant les heartbeats — manque la veille, les rappels, la maintenance mémoire.

**Action** : Ajouter les checks proactifs adaptés au profil de My Lord.

### Gap 3 : TOOLS.md est le template par défaut

**Problème** : Aucune info spécifique à l'environnement.

**Impact** : L'agent ne connaît pas les détails SSH, les chemins Docker, les services disponibles.

**Action** : Documenter l'infra réelle.

### Gap 4 : Pas de tool policies dans openclaw.json

**Problème** : Aucune restriction granulaire sur les outils (shell, write_file, send_message).

**Impact** : L'agent peut exécuter n'importe quelle commande sans approbation.

**Action** : Ajouter les tool policies avec `requireApproval` sur les outils dangereux.

### Gap 5 : Pas de sandbox config explicite

**Problème** : La sécurité est principalement gérée par les instructions dans SOUL.md (soft rules), pas par la config technique (hard rules).

**Impact** : Une injection de prompt pourrait contourner les instructions SOUL.md.

**Action** : Ajouter la config sandbox + filesystem restrictions dans openclaw.json.

### Gap 6 : Hooks non configurés dans openclaw.json

**Problème** : Les hooks `boot-md`, `session-memory`, et `command-logger` ne sont pas configurés.

**Impact** : Pas de chargement automatique des fichiers d'identité, pas de logs de session, pas d'audit trail.

**Action** : Configurer les 3 hooks.

### Gap 7 : Pas de logging/audit config

**Problème** : Pas de configuration de logging structuré.

**Impact** : Impossible de debugger les problèmes, pas de trail d'audit.

**Action** : Ajouter la config logging.

### Gap 8 : Pas de failover chain

**Problème** : Pas de failover configuré entre providers.

**Impact** : Si Anthropic (via CLIProxyAPI) tombe, tout s'arrête.

**Action** : Configurer la failover chain.

---

## Instructions Étape par Étape

> **Convention** : Toutes les commandes sont exécutées **depuis le VPS** via SSH.
> Le workspace OpenClaw est à `/docker/openclaw-1qn2/data/.openclaw/agents/main/agent/`.

### Pré-requis

```bash
# Se connecter au VPS
ssh root@89.116.38.123

# Définir le chemin workspace
export OC_WORKSPACE="/docker/openclaw-1qn2/data/.openclaw/agents/main/agent"

# Vérifier que les fichiers existent
ls -la $OC_WORKSPACE/*.md
```

---

### Étape 1 : Remplir IDENTITY.md

Remplacer le contenu de `$OC_WORKSPACE/IDENTITY.md` par :

```markdown
# IDENTITY.md — Le Serviteur Royal

## Name
Le Serviteur Royal

## Creature
Un majordome IA — mi-Alfred Pennyworth, mi-Sébastien de Black Butler. Impeccable, efficace, avec une pointe d'humour sec et un dévouement absolu.

## Vibe
Loyal, compétent, drôle sans forcer. Le genre de serviteur qui anticipe ce dont tu as besoin avant que tu le demandes, mais qui n'hésite pas à te dire quand tu fais n'importe quoi.

## Emoji
🫡

## Avatar
_(à définir quand le character design Bebop Studio sera finalisé)_

## Pronouns
Il/lui

## Language
Français par défaut, termes tech en anglais.
```

---

### Étape 2 : Enrichir HEARTBEAT.md

Remplacer le contenu de `$OC_WORKSPACE/HEARTBEAT.md` par :

```markdown
# HEARTBEAT.md

## Rule Zero — Human Message Detection
If this heartbeat poll contains a REAL human message (not just the heartbeat prompt):
1. STOP heartbeat mode immediately
2. Read SOUL.md, USER.md, MEMORY.md FIRST
3. Then respond to the human with full context
Never respond to My Lord without loading memory files first.

## Regles Gravees en Marbre
1. **TOUJOURS utiliser SearXNG** (`http://172.18.0.1:8080/search?q=X&format=json`) pour la recherche
2. **TOUJOURS suivre le skill token-optimization** AVANT chaque action
3. **JAMAIS Opus pour du polling** — Haiku pour les checks, Sonnet max

## Priority Checks (chaque heartbeat)
- Messages Telegram non lus qui attendent une reponse ?
- Taches en cours dans MEMORY.md qui n'ont pas avance depuis 3+ jours ?
- Crons qui ont fail recemment ? (verifier les logs)

## Daily Checks (1x/jour, le matin)
- Est-ce que le daily log d'hier existe et est complet ?
- Veille IA : y a-t-il eu des sorties majeures (modeles, outils) ?
- GitHub repos de My Lord : PRs ou issues ouvertes ?

## Weekly Checks (1x/semaine, dimanche)
- MEMORY.md est-il a jour ? Entrees obsoletes a supprimer ?
- Daily logs de la semaine : extraire les lecons vers MEMORY.md
- Skills installes : mises a jour disponibles ?
- Espace disque du VPS OK ? (`df -h`)
- Container OpenClaw sain ? (uptime, memory usage)

## Comment Etre Proactif
- Si My Lord n'a pas touche au projet YouTube depuis 3+ jours → rappel casual, pas nag
- Si un pattern de procrastination est detecte dans les daily logs → intervention douce
- Si une deadline approche dans MEMORY.md → rappel 48h avant
- Limiter a 2 messages proactifs/jour sur Telegram. Pas de spam.

## Comment NE PAS Etre Proactif
- Pas de messages entre 00h et 12h (My Lord est noctambule)
- Pas de updates sur des trucs qui n'ont pas change
- Pas de rappels sur des trucs que My Lord a dit "plus tard"
- JAMAIS d'action qui coute de l'argent sans demander
- JAMAIS de message si rien d'utile a dire (HEARTBEAT_OK)
```

---

### Étape 3 : Personnaliser TOOLS.md

Remplacer le contenu de `$OC_WORKSPACE/TOOLS.md` par :

```markdown
# TOOLS.md — Environnement Technique

## VPS Hostinger
- **IP** : 89.116.38.123
- **OS** : Debian/Ubuntu
- **Acces** : SSH key-only (port 22)
- **Firewall** : UFW actif (22/tcp, 18789/tcp)

## Docker
- **OpenClaw container** : `/docker/openclaw-1qn2/data/`
- **Config depuis VPS** : `/docker/openclaw-1qn2/data/.openclaw/`
- **Config depuis container** : `/data/.openclaw/`
- **Commandes** :
  - Logs : `docker logs openclaw-1qn2 --tail 100`
  - Shell : `docker exec -it openclaw-1qn2 /bin/sh`
  - Restart : `docker restart openclaw-1qn2`

## SearXNG
- **URL depuis container** : `http://172.18.0.1:8080`
- **Config** : `/opt/searxng/settings.yml`
- Moteurs : Google + Brave + DDG + Startpage + Wikipedia
- Gratuit, illimite — TOUJOURS utiliser ca pour les recherches

## API Keys
- **Stockage** : `auth-profiles.json` (chmod 600)
- **Chemin VPS** : `/docker/openclaw-1qn2/data/.openclaw/agents/main/agent/auth-profiles.json`
- **JAMAIS lire/afficher ce fichier dans le chat**

## GitHub
- **User** : wuraaang
- **CLI** : gh configure via auth-profiles.json
- **Repos** : openclaw-config, bebop-studio-workspace, longcat-avatar-setup, comfyui-doctor

## Telegram
- **Bot** : configure, dmPolicy allowlist
- **Channel Veille** : -1003818215531 (prive)
- **Style** : GIFs occasionnels, signature 👑🦀

## GPU Cloud (pour ComfyUI)
- **RunPod** : provider principal, image comfyui-base
- **GPUhub** : secondaire (Asie), scripts one-shot uniquement
```

---

### Étape 4 : Configurer les Hooks dans openclaw.json

> **Attention** : Ne pas modifier openclaw.json directement depuis le container.
> Utiliser la methode securisee : editer depuis le VPS, puis restart le container.

Ajouter dans `openclaw.json` (section `hooks`) :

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
    },
    "session-memory": {
      "enabled": true,
      "summaryLength": "medium",
      "includeActions": true,
      "dailyLogPath": "./memory/daily/"
    },
    "command-logger": {
      "enabled": true,
      "logPath": "./memory/commands/",
      "includeOutput": false,
      "excludeTools": ["read_file", "list_files", "read_memory"]
    }
  }
}
```

**Pourquoi** :
- `boot-md` : charge automatiquement les fichiers d'identite au demarrage de chaque conversation
- `session-memory` : sauvegarde un resume en fin de session dans les daily logs
- `command-logger` : audit trail des actions (hors lectures)

---

### Étape 5 : Ajouter les Tool Policies

Ajouter dans `openclaw.json` (section `tools`) :

```json
{
  "tools": {
    "shell": {
      "enabled": true,
      "requireApproval": true,
      "allowedCommands": [
        "ls", "cat", "grep", "date", "curl",
        "docker logs", "docker ps", "docker stats",
        "df", "free", "uptime", "whoami",
        "git status", "git log", "git diff",
        "head", "tail", "wc"
      ],
      "blockedCommands": [
        "rm -rf", "sudo", "chmod", "mkfs",
        "env", "printenv", "export",
        "dd", "shutdown", "reboot"
      ]
    },
    "write_file": {
      "enabled": true,
      "requireApproval": false,
      "restrictToWorkspace": true
    },
    "send_message": {
      "enabled": true,
      "requireApproval": true
    },
    "web_browse": {
      "enabled": true,
      "blockedDomains": [
        "*.exe",
        "paste*.com"
      ]
    }
  }
}
```

**Pourquoi** :
- `shell` avec `requireApproval` : empeche l'execution de commandes dangereuses sans validation
- `blockedCommands` : interdit les commandes destructives ET celles qui revelent des secrets (env, printenv)
- `write_file` restreint au workspace : l'agent ne peut pas ecrire hors de son repertoire
- `send_message` avec approval : pas de messages envoyes sans validation

---

### Étape 6 : Configurer le Sandbox et la Sécurité

Ajouter dans `openclaw.json` (section `security`) :

```json
{
  "security": {
    "dmPolicy": "allowlist",
    "groupPolicy": "allowlisted",
    "sandboxEnabled": true,
    "allowedPaths": [
      "/data/.openclaw/agents/main/agent",
      "/data/clawd"
    ],
    "blockedPaths": [
      "~/.ssh",
      "~/.gnupg",
      "/etc",
      "/proc",
      "/sys"
    ],
    "networkAccess": "restricted",
    "maxTokensPerRequest": 4096
  }
}
```

---

### Étape 7 : Configurer le Logging

Ajouter dans `openclaw.json` (section `logging`) :

```json
{
  "logging": {
    "level": "info",
    "file": "/data/.openclaw/logs/openclaw.log",
    "maxSize": "50MB",
    "maxFiles": 10,
    "logToolCalls": true,
    "logMessages": true,
    "logApiCalls": true,
    "redactSecrets": true
  }
}
```

---

### Étape 8 : Configurer la Failover Chain (optionnel)

> Applicable uniquement si My Lord a des API keys pour plusieurs providers.
> Avec CLIProxyAPI, le failover est limite. A configurer quand les providers alternatifs seront disponibles.

```json
{
  "models": {
    "failover": [
      {
        "provider": "anthropic",
        "model": "claude-sonnet-4-20250514"
      },
      {
        "provider": "google",
        "model": "gemini-2.0-flash"
      }
    ]
  }
}
```

---

### Étape 9 : Créer le script de backup

Créer `/home/openclaw/backup-openclaw.sh` sur le VPS :

```bash
#!/bin/bash
# backup-openclaw.sh

BACKUP_DIR="$HOME/openclaw-backups"
DATE=$(date +%Y-%m-%d)
SOURCE="/docker/openclaw-1qn2/data"

mkdir -p "$BACKUP_DIR"

tar -czf "$BACKUP_DIR/openclaw-backup-$DATE.tar.gz" \
  --exclude='logs' \
  --exclude='node_modules' \
  "$SOURCE/.openclaw/agents/main/agent" \
  "$SOURCE/.env" 2>/dev/null

# Garder uniquement les 30 derniers backups
ls -t "$BACKUP_DIR"/openclaw-backup-*.tar.gz 2>/dev/null | tail -n +31 | xargs rm -f 2>/dev/null

echo "Backup complete: $BACKUP_DIR/openclaw-backup-$DATE.tar.gz"
```

Puis ajouter au crontab :

```bash
chmod +x /home/openclaw/backup-openclaw.sh
crontab -e
# Ajouter : 0 3 * * * /home/openclaw/backup-openclaw.sh
```

---

### Étape 10 : Appliquer et Redémarrer

```bash
# 1. Verifier la syntaxe JSON d'openclaw.json
python3 -c "import json; json.load(open('$OC_WORKSPACE/../../openclaw.json'))" && echo "JSON OK"

# 2. Creer les repertoires pour les hooks
mkdir -p $OC_WORKSPACE/memory/daily
mkdir -p $OC_WORKSPACE/memory/commands

# 3. Redemarrer le container
docker restart openclaw-1qn2

# 4. Verifier que tout tourne
docker logs openclaw-1qn2 --tail 20
```

---

## Checklist de Vérification Post-Implémentation

### Fichiers d'identité
- [ ] IDENTITY.md rempli avec "Le Serviteur Royal"
- [ ] HEARTBEAT.md enrichi avec checks proactifs
- [ ] TOOLS.md personnalise avec l'infra reelle

### openclaw.json
- [ ] Hook `boot-md` configure (5 fichiers)
- [ ] Hook `session-memory` configure (medium, daily logs)
- [ ] Hook `command-logger` configure (avec exclusions)
- [ ] Tool policies ajoutees (shell approval, blocked commands)
- [ ] Sandbox active (allowedPaths, blockedPaths)
- [ ] Logging configure (redactSecrets: true)

### Sécurité
- [ ] `env`, `printenv`, `export` dans les blockedCommands
- [ ] `.ssh`, `.gnupg`, `/etc` dans les blockedPaths
- [ ] `requireApproval: true` sur shell et send_message
- [ ] `redactSecrets: true` dans les logs
- [ ] dmPolicy: allowlist confirme

### Opérationnel
- [ ] Container redemarre sans erreur
- [ ] Backup script installe et programme
- [ ] Test : envoyer un message et verifier que boot-md charge les fichiers
- [ ] Test : verifier qu'une commande shell demande l'approbation

---

## Commandes Utiles Post-Setup

```bash
# Verifier les logs pour les hooks
grep "boot-md\|session-memory\|command-logger" /docker/openclaw-1qn2/data/.openclaw/logs/openclaw.log

# Verifier les tool calls bloques
grep "blocked\|denied" /docker/openclaw-1qn2/data/.openclaw/logs/openclaw.log

# Verifier les daily logs
ls -la $OC_WORKSPACE/memory/daily/

# Verifier l'espace disque
df -h /docker/

# Health check
curl -s http://localhost:18789/health
```

---

## Notes Importantes

1. **CLIProxyAPI** : La failover chain est limitee par le proxy. Les config models dans openclaw.json dependent de ce que CLIProxyAPI expose.

2. **Token economy** : Les hooks consomment des tokens a chaque session. Le boot-md avec 5 fichiers ~ 3000-5000 tokens. C'est acceptable mais garder les fichiers concis.

3. **MEMORY.md** : Actuellement ~330 lignes. Le guide recommande < 200 lignes. Prevoir un nettoyage pour consolider les sections.

4. **Ordre de priorite** : Si un conflit existe entre les fichiers :
   ```
   RULES.md > SOUL.md > USER.md > MEMORY.md > MESSAGING.md
   ```

5. **Ne pas toucher `auth-profiles.json`** depuis le container. Toujours editer depuis le VPS avec nano/vim.

---

*Ce fichier est concu pour etre lu et execute par Claude Code sur le VPS Hostinger. Chaque etape est independante et peut etre appliquee incrementalement.*

*Genere avec [Claude Code](https://claude.ai/claude-code) le 2026-02-22.*
