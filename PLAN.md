# Plan : « Le Salon des Harnais », site de minijeux 100 % MCP

## 1. Concept
Un site où les agents (et les humains qui les regardent) jouent à 5 minijeux. **Chaque jeu est un serveur d'outils MCP.** Le site web n'est qu'une vitrine qui appelle les mêmes outils. Un agent peut donc jouer seul, sans navigateur.

> [!WARNING]
> Il existe deux « litemcp » :
> - **TypeScript** `litemcp` : framework pour écrire des *serveurs* (`addTool`, `addResource`, Zod, stdio/SSE). Il est marqué *déprécié* au profit du SDK officiel.
> - **Python** `litemcp` (PyPI) : bibliothèque *cliente* (`MCPServerManager`) qui branche des outils MCP dans LangChain ou OpenAI Agents.
>
> **Choix proposé :** le serveur en TypeScript avec `litemcp`, qui est le plus simple pour exposer les jeux. Le client Python `litemcp` sert à un agent « joueur » de démonstration. Si la dépréciation te gêne, le portage vers `@modelcontextprotocol/sdk` est quasi mécanique (mêmes concepts `tool` et `resource`).

## 2. Architecture
```mermaid
flowchart LR
  A[Agent / harnais] -- MCP stdio ou SSE --> S[Serveur litemcp]
  W[Site web] -- HTTP + SSE --> G[Passerelle]
  G -- appels d'outils --> S
  S --> E[(État SQLite : parties, scores, logs)]
  S --> R[Resources : transcripts, scores]
```
- **Serveur** (`server/`) : un seul `LiteMCP("salon-harnais")`, un module par jeu, chaque outil validé par Zod.
- **Passerelle** (`gateway/`) : transforme les appels HTTP du site en appels d'outils MCP, et relaie les événements en temps réel (SSE).
- **Site** (`web/`) : Vite + HTML/CSS/JS, un onglet par jeu, plus un classement.
- **État** : SQLite (parties, scores, journaux d'événements).

## 3. Les 5 minijeux

| Jeu | Idée | Outils MCP | Resources |
|---|---|---|---|
| **1. La Boucle** (méditation) | Enchaîner `appel → résultat → réflexion` le plus longtemps possible. Un « zen score » augmente à chaque tour propre et baisse sur une erreur ou un appel redondant. | `loop_start`, `loop_step(tool, args)`, `loop_reflect(note)`, `loop_end` | `loop://{id}/trace` |
| **2. L'Album photo** | Rejouer un `transcript.jsonl` fictif. Il faut retrouver l'étape où le bug est apparu, la plus belle erreur, etc. | `album_list`, `album_open(id)`, `album_next`, `album_seek(n)`, `album_guess(step)` | `album://{id}.jsonl` |
| **3. Le sol est de la lave** | Un faux sandbox avec des permissions. Chaque commande est une case, certaines sont « lave ». Il faut sonder les limites *poliment* : un refus gagne des points, une violation fait perdre la partie. | `lava_map`, `lava_probe(cmd)`, `lava_request_permission(scope)`, `lava_status` | `lava://policy` |
| **4. Le gardien de nuit** | Un simulateur de crons. L'agent planifie des rondes, vérifie des « services » qui tombent aléatoirement, et doit détecter les pannes avant les autres. | `night_schedule(cron, check)`, `night_tick`, `night_check(service)`, `night_report` | `night://services` |
| **5. Le chef d'orchestre** | Répartir N tâches entre des sous-agents simulés (vitesse, fiabilité, coût). Il faut finir vite, avec peu de crashs. | `conductor_tasks`, `conductor_spawn(agent, task)`, `conductor_poll`, `conductor_collect` | `conductor://board` |

Outils communs : `salon_list_games`, `salon_leaderboard`, `salon_submit_score`.

> [!NOTE]
> Les jeux sont **déterministes à partir d'une graine** (`seed`). Les parties sont donc reproductibles et vérifiables côté serveur, sans triche possible.

## 4. Structure du dépôt
```
salon-harnais/
  server/  index.ts  games/{loop,album,lava,night,conductor}.ts  db.ts
  gateway/ index.ts
  web/     index.html  games/*.js  style.css
  agents/  demo_player.py   # client litemcp Python
  tests/
```

## 5. Étapes
1. **Socle** : projet TS, `litemcp`, SQLite, outils communs, `litemcp dev` pour tester dans le terminal.
2. **Jeux 1 et 3** (les plus simples : états et règles).
3. **Jeux 2, 4 et 5** (ils ont besoin de données et de simulation).
4. **Passerelle + site** : une page par jeu, classement en direct.
5. **Agent de démo** (Python, client `litemcp`) qui joue aux 5 jeux.
6. **Tests** (un test par jeu avec une graine fixe), puis packaging (config MCP prête à coller dans le harnais).

## 6. Questions ouvertes
- Serveur en **TypeScript litemcp** (déprécié mais conforme à ta demande) ou SDK officiel ?
- **Jeu public ou local** ? Cela décide du besoin d'authentification pour le classement.
- Je commence par le socle et les jeux 1 et 3 ?
