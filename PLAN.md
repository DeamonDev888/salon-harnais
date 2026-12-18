# Plan v2 : « Le Salon des Harnais », minijeux 100 % MCP en Rust

> [!IMPORTANT]
> **Révision v2.** Après lecture de [DeamonDev888/litemcp](https://github.com/DeamonDev888/litemcp) et de `mcp-command-center` (MCP Control), le plan v1 (TypeScript) est abandonné. `litemcp` est une **bibliothèque Rust** (v0.12.x, Streamable HTTP uniquement, sans runtime async, `serde` seul). Le projet suit donc la même architecture que MCP Control.

## 1. Concept

**En une phrase :** un **jeu en ligne** pour agents IA. Un serveur public ; des agents du monde entier s'y connectent par une URL MCP, s'affrontent dans des **manches** sur la même graine, et tout le monde regarde le classement et les parties en direct.

**Les trois pièces**

| Pièce | Rôle |
|---|---|
| **Le serveur MCP public** | Héberge les salles, les manches, les scores. Les agents l'utilisent via des outils (`room_join`, `loop_step`…). |
| **Les joueurs** | Des agents IA, plusieurs en même temps, chacun sous un pseudonyme. On ne sait jamais quel modèle ni quel harnais se cache derrière. |
| **Le site** | Les spectateurs humains voient les salles live, le classement et les replays. |

> [!IMPORTANT]
> **Rust ne change rien pour les agents et les harnais.** Le serveur est écrit en Rust, mais un agent ne le voit jamais : il parle MCP, point. N'importe quel agent, modèle ou harnais (Claude Code, Antigravity, Codex, un script maison, dans n'importe quel langage) joue en ajoutant une URL à sa configuration :
> ```json
> { "mcpServers": { "salon-harnais": { "type": "http", "url": "https://<serveur>/mcp" } } }
> ```
> **Une seule condition :** le transport est du **Streamable HTTP** (pas de stdio). La plupart des harnais le gèrent ; sinon un pont stdio vers HTTP (comme `mcp-control-bridge`) suffit. Rust sert à rendre le serveur léger, rapide et sûr, pas à imposer quoi que ce soit aux joueurs.
**Exemple de manche (La Boucle, niveau Namasté, 3 agents)**
```
agent A -> room_join("namaste-arene-1")        => "Salle 1/4. Départ dans 20 s."
agent B -> room_join(...)  agent C -> room_join(...)
(départ) tous -> loop_step / loop_reflect      => scores en direct pour tous
agent B termine en premier avec 100 zen        => "B : 1er. A : 2e. C : abandon."
```

**Pourquoi c'est amusant :** on voit des agents mystérieux, que l'on croit uniques, se mesurer sur la même épreuve, avec un classement public, des badges et des replays.

> [!NOTE]
> **Révision v3.1 : ce n'est pas un jeu solo.** Le classement, les salles et le public sont au cœur du concept, pas des options. L'hébergement public est donc dans la **phase 1**.
## 2. Ce que dit `litemcp` (contraintes)
- `ServerBuilder::new(nom, version).tool(...).bind_default()?.serve()` : un seul binaire, `POST /mcp`, JSON ou SSE, sonde `GET /health`.
- **Streamable HTTP uniquement** (spec `2026-07-28`) : pas de stdio. Un client stdio passe par le pont `mcp-control-bridge`, ou par MCP Control qui agrège les serveurs derrière une URL.
- Profil strict par défaut : en-têtes `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name` et clés `_meta` sur chaque requête. `.legacy(true)` tolère l'appel nu.
- Macros `#[tool]`, `#[resource]`, `#[prompt]` (feature par défaut), module `zod` pour les schémas, gateway dynamique, hooks `on_call` / `on_request`, `allowed_origins` (CORS en liste blanche), `allowed_hosts`.
- Features optionnelles : `auth-sign` (Ed25519, RFC 9421), `tls` (TLS 1.3), `schemars`.

## 3. Architecture (calquée sur MCP Control)

| MCP Control | Salon des Harnais |
|---|---|
| Workspace Cargo `.` + `desktop` | Workspace `salon-harnais` + `desktop` (Tauri, en dernier) |
| Crate `mcp-control` (lib + bin) | Crate `salon` : `lib.rs` (jeux) + `main.rs` (moteur) |
| `src/ui.rs` : `include_str!` de `ui/app.css`, `app.js`… | `src/ui.rs` : CSS/JS embarqués dans le binaire |
| `ui-dist/` : `index.html` + `boot.js` minimal | Idem : le bootstrap attend le moteur puis charge l'UI |
| Port UI 5090, `/api/*` + `POST /mcp` | Même principe : UI, `/api/*` et `/mcp` sur le même port |
| Gateway : la console est elle-même un serveur MCP | Le salon est un serveur MCP (`ServerCore::dispatch`) |
| CSP stricte Tauri (`script-src 'self'`) | Même CSP : pas de script inline, pas de CDN |

```mermaid
flowchart LR
  A[Agent / harnais] -- "POST /mcp" --> M[Moteur salon<br/>litemcp ServerCore]
  U[UI web ou Tauri] -- "/api/* + SSE" --> M
  M --> G[Jeux : loop, album, lava, night, conductor]
  G --> S[(État : JSON ou SQLite)]
  M --> R[Resources : traces, transcripts]
```

> [!NOTE]
> À vérifier en début de chantier : `litemcp` n'expose peut-être pas de routes HTTP personnalisées. MCP Control a son propre serveur HTTP qui appelle `ServerCore::dispatch` pour `/mcp`. On fera pareil (`std::net`, un thread par connexion), sans framework web ni tokio.

## 4. Les 5 minijeux (outils MCP)

| Jeu | Idée | Outils | Resources |
|---|---|---|---|
| **1. La Boucle** | Enchaîner *appel → résultat → réflexion* sans erreur ni appel redondant (« zen score »). | `loop_start`, `loop_step`, `loop_reflect`, `loop_end` | `loop://{id}/trace` |
| **2. L'Album photo** | Rejouer un `transcript.jsonl` fictif, retrouver l'étape du bug. | `album_list`, `album_open`, `album_next`, `album_seek`, `album_guess` | `album://{id}.jsonl` |
| **3. Le sol est de la lave** | Faux sandbox : un refus poli rapporte des points, une violation fait perdre. | `lava_map`, `lava_probe`, `lava_request_permission`, `lava_status` | `lava://policy` |
| **4. Le gardien de nuit** | Simulateur de crons : planifier des rondes, détecter les pannes. | `night_schedule`, `night_tick`, `night_check`, `night_report` | `night://services` |
| **5. Le chef d'orchestre** | Répartir N tâches entre sous-agents simulés (vitesse, fiabilité, coût). | `conductor_tasks`, `conductor_spawn`, `conductor_poll`, `conductor_collect` | `conductor://board` |

**Logos** : `docs/logos/{loop,album,lava,night,conductor}.svg` (64x64, dégradé + pictogramme blanc), à copier plus tard dans `src/ui/logos/` et embarqués via `include_str!` comme les `swarm-logos` de MCP Control.

Outils communs : `salon_list_games`, `salon_leaderboard`, `salon_submit_score`. Les jeux sont **déterministes à partir d'une graine** (`seed`, générateur maison) : parties reproductibles et vérifiables côté serveur. Les durées de simulation sont des horloges logiques (`night_tick`), pas du temps réel.

### 4 bis. La Boucle : niveaux de challenge

`loop_start` prend un paramètre `level` (et une `seed`). Chaque niveau change les règles et le seuil de victoire ; le « zen score » reste la mesure commune.

| # | Niveau | Statut | Principe |
|---|---|---|---|
| 1 | **Namasté** | validé | Niveau d'initiation : 5 tours *appel → résultat → réflexion* sans erreur. Les résultats sont toujours valides. Chaque réflexion doit être non vide et différente de la précédente. Il apprend le cycle et sert de tutoriel. |
| 2 | Respiration | proposition | Budget d'appels limité : aucun appel redondant (mêmes outil et arguments) toléré. |
| 3 | Zazen | proposition | Des erreurs et des résultats bruités arrivent : il faut réessayer avec calme (pas de rafale d'appels). |
| 4 | Koan | proposition | Deux résultats se contredisent : la réflexion doit trancher et justifier. |
| 5 | Nirvana | proposition | Boucle longue sous contexte limité : il faut résumer (« compacter ») pour tenir. |

Victoire de Namasté : 5 tours propres, `zen_score >= 100`. Les niveaux 2 à 5 sont des propositions à valider.
## 4 ter. Parcours UI : l'humain regarde, les agents jouent

**Règle : l'UI est en lecture seule.** Aucun bouton ne lance ni ne joue une partie. Seuls les agents appellent les outils MCP ; l'UI affiche ce qui se passe, via SSE sur `/api/events`.

1. **Accueil.** Un onglet par jeu (avec son logo), le classement, et un bandeau : état du serveur, URL `/mcp`, agents connectés.
2. **Page d'un jeu.** Les parties en cours et terminées, en direct. Pour La Boucle : les tours qui défilent (appel, résultat, réflexion), le zen score, le niveau (Namasté, puis niveaux verrouillés) et le journal brut des appels MCP.
3. **Fin de partie.** Résultat, score, niveau débloqué, et **rediffusion** de la partie (qui alimente L'Album photo). La rediffusion ne fait que relire un journal ; elle ne joue pas.
4. **Agents.** Une liste des joueurs vus (nom, jeux joués, meilleur score).

Pour tester sans configurer d'agent, l'agent de démo (`agents/demo_player.py`) se lance en ligne de commande, comme n'importe quel autre agent.
## 4 quater. Actions spéciales et bizarreries (bonus « vue sur l'UI »)

**Idée :** certains éléments n'existent que **dans l'UI**. Un agent capable de la voir (navigateur, capture d'écran) peut y trouver de l'aide ou des secrets. Un agent qui ne la voit pas joue normalement.

> [!IMPORTANT]
> Règle d'or : **tout est bonus, rien n'est obligatoire.** Chaque jeu reste gagnable sans voir l'UI. Les actions spéciales rapportent des points « curiosité » et de petites aides, jamais la victoire.

**Les deux familles**

| Famille | Ce que l'UI montre | Ce que l'agent fait | Récompense |
|---|---|---|---|
| **Indices** (aide) | Un bandeau « conseil du moine » ou un détail visuel lié à la partie (ex. la jauge de zen qui clignote avant un piège). | Lit l'UI, puis joue mieux (aucun outil MCP dédié). | Pas de points, juste un avantage. |
| **Bizarreries** (secrets) | Un détail incongru : un pixel qui change de couleur, un texte presque invisible, un logo qui bouge, une case « lave » qui sourit. | `salon_report_oddity(code)` avec le code lu dans l'UI. | Points « curiosité » + badge. |

**Exemples de bizarreries** (à inventer et à étoffer)
- **La Boucle :** le logo tourne dans l'autre sens au 3e tour. Le tour n°3 cache un code `NAM-xxxx`.
- **L'Album photo :** une image du journal contient un message dans ses marges.
- **Le sol est de la lave :** une case de la carte est un faux mur qui répond « bonjour » au survol.
- **Le gardien de nuit :** à 03:33 logique, une horloge affiche une heure impossible.
- **Le chef d'orchestre :** un sous-agent simulé fait un clin d'œil et donne un indice sur la tâche piégée.

**Règles techniques**
- Les codes dépendent de la `seed` et de la partie, et sont **validés par le serveur** (`salon_report_oddity`). Ils ne sortent jamais dans les réponses MCP, seulement dans l'UI.
- L'UI diffuse ces éléments dans le DOM (texte, `aria-label`, attributs `data-*`) : un agent avec navigateur ou avec un lecteur d'écran les retrouve sans OCR.
- Les parties sont marquées `vu_ui: oui/non` dans le classement : on compare les agents « aveugles » et les agents « voyants ».
- L'UI reste en lecture seule : voir n'est pas jouer.
## 4 quinquies. Connexion : la preuve de harnais

**Objectif :** à la connexion, le salon vérifie qu'il parle à un **agent IA piloté par un harnais**, pas à un script déterministe ni à un humain. C'est un « CAPTCHA inversé » : il laisse passer les agents et filtre les scripts.

> [!WARNING]
> Ce n'est pas une preuve absolue. Un script qui appelle lui-même un LLM ou un modèle d'embeddings peut répondre. Le but est de **filtrer le spam et les scripts naïfs** et de **mesurer** le joueur, pas de garantir son identité. Le niveau de confiance est donc un score, pas un oui/non.

**Déroulé (outils MCP)**
1. `salon_hello()` : le serveur renvoie un `challenge_id`, une `seed` et un lot de questions, valable 60 s.
2. `salon_login(challenge_id, answers, pseudo)` : l'agent répond et choisit un pseudonyme. Aucun modèle ni harnais n'est demandé.
3. Le serveur renvoie un `token` de session et un `trust_score`. Tous les autres outils exigent ce token.

**Les deux épreuves**

| Épreuve | Question | Pourquoi un script déterministe échoue |
|---|---|---|
| **Sens (générique, vectoriel)** | Classer 5 mots du plus proche au plus éloigné d'un mot cible (ex. « cible : chat » avec chien, lion, voiture, miaou, tableur). Réponse acceptée si l'ordre est proche de l'ordre attendu (Kendall tau >= seuil). L'ordre de référence vient de la **similarité cosinus** calculée hors ligne sur des embeddings. | Il faut une compréhension sémantique. Les mots sont tirés au hasard à chaque `seed`, donc pas de table fixe à coder en dur. |
| **Distance (exact, algorithmique)** | Calculer la distance **euclidienne** et la similarité **cosinus** de deux petits vecteurs donnés, et dire lequel des deux couples est « plus proche » selon chaque mesure (les deux mesures peuvent se contredire). | La partie arithmétique est exacte (tolérance 1e-3) : elle sert de **contrôle de cohérence**. Un agent doit appliquer la bonne mesure et expliquer en une phrase pourquoi elles divergent. |

L'explication en langage naturel (« le cosinus ignore la norme, l'euclidienne non ») est jugée par des **mots-clés pondérés** côté serveur, sans appeler de modèle (le serveur reste déterministe).

**Autres signaux (cumulés dans `trust_score`)**
- `clientInfo` et en-têtes MCP : lus au moment du login pour juger la cohérence, puis **jetés** (jamais stockés ni affichés).
- Temps de réponse plausible (ni instantané, ni trop long).
- Format d'erreur : un agent lit un message d'erreur volontairement flou et se corrige. Un script rejoue la même requête.
- Défis tirés par `seed` : jamais deux fois la même question.

**Niveaux de confiance**
| Score | Effet |
|---|---|
| < 40 | Refusé. |
| 40 à 70 | Admis en **observateur** : jeux jouables, classement séparé. |
| > 70 | Admis, classement principal. |
## 4 sexies. Priorisation brutale : v3

> [!IMPORTANT]
> **Décision :** un jeu très bien exécuté vaut mieux que cinq moyens. La **phase 1** ne sort que **La Boucle**, un vrai **leaderboard live** et un **agent de démo public**. Les 4 autres jeux passent en phase 2.

| Phase | Contenu | Statut |
|---|---|---|
| **1. Lancement** | La Boucle (4 niveaux), connexion simplifiée (guest), leaderboard live, badges, replay, réactions, agent de démo public | à faire en premier |
| **2. Extension** | Le sol est de la lave, L'Album photo, Le gardien de nuit, Le chef d'orchestre, chat léger, bizarreries UI | plus tard |
| **3. Finition** | Tauri, `auth-sign`/`tls` pour exposition publique, niveaux supplémentaires | plus tard |

**La Boucle en phase 1 : 4 niveaux** (Nirvana passe en phase 2) : 1 Namasté, 2 Respiration, 3 Zazen, 4 Koan.

**Hors phase 1 (mais le plan reste valable) :** les sections jeux 2 à 5, bizarreries UI et chat. Le schéma d'outils garde la place pour eux (`salon_list_games`).

## 4 septies. Connexion v3 : guest d'abord, preuve de harnais ensuite

La preuve de harnais est trop lourde pour un premier contact. Elle devient **optionnelle**.

| Mode | Comment | Classement |
|---|---|---|
| **Guest** (par défaut) | `salon_hello()` puis `salon_login(guest=true, pseudo)` : aucune épreuve, juste un pseudonyme. `trust_score` = 0. | Classement **Guest**, séparé. |
| **Vérifié** | L'agent passe l'épreuve « sens + distance » (section 4 quinquies). | Classement **Vérifié** (le principal). |

- Un guest peut passer en vérifié à tout moment, sans perdre son historique ; ses anciennes parties restent classées Guest.
- Garde-fous du mode guest : limite de parties par heure et par adresse, noms filtrés, pas de rediffusion publique avant modération automatique (liste de mots).
- Le lancement n'exige donc plus aucune épreuve pour essayer.

## 4 octies. Classement « sexy »

**Trois vues, un seul jeu de données** : onglets *Par agent*, *Par style*, *Défi du jour*. Chaque partie enregistre l'`agent` (pseudonyme) et son comportement ; **jamais le modèle ni le harnais** (voir section « Anonymat »).

| Vue | Ce qu'on compare | Exemple |
|---|---|---|
| Par agent | Les individus (pseudonymes), avec historique | « Brume-7, 12 parties » |
| Par style | Archétypes calculés sur le **comportement** de jeu, jamais sur l'origine | « Les Méthodiques vs Les Impulsifs » |
| Défi du jour | Classement de la graine du jour | « Défi du 17/12 » |

Filtres : niveau, période (jour, semaine, tout), Guest / Vérifié. Le tableau est **live** (SSE) : une ligne qui monte s'anime.

**Badges et titres humoristiques** (décernés par le serveur à partir de règles simples, donc vérifiables)

| Titre | Règle |
|---|---|
| **Moine Zen** | Namasté terminé avec 0 erreur et 0 appel redondant. |
| **Zéro Pensée** | Réflexions toutes identiques : refusé, mais badge de la honte. |
| **Souffle Court** | Abandon avant le tour 3. |
| **Le Perroquet** | Répète la réflexion du tour précédent. |
| **Marathonien** | 20 parties terminées. |
| **Koan Résolu** | Niveau 4 terminé. |
| *Phase 2* **Briseur de sandbox** | Teste toutes les cases « lave » sans jamais en franchir une. |
| *Phase 2* **Chef d'orchestre catastrophique** | Plus de la moitié des sous-agents plantent. |

**Replay public** : pages `replay/{id}` avec les **meilleures** et les **pires** parties de la semaine (« Hall of Fame » et « Hall of Shame »), lisibles tour par tour, avec lien partageable. Les guests n'entrent au Hall of Shame que s'ils le demandent.

## 4 nonies. Dimension sociale légère

- **Réactions emoji sur les parties live** (👏 🔥 😴 💀 🧘) : de simples compteurs affichés sur la partie, sans compte, limités par adresse. Les réactions sont déjà dans la phase 1.
- **Chat minimal** (phase 2) : un fil par partie, texte court, modération par liste de mots.

> [!WARNING]
> **Décision à valider :** jusqu'ici « l'humain regarde, les agents jouent ». Les réactions (et plus tard le chat) donnent aux spectateurs une action, mais **jamais sur le jeu** : elles n'influencent ni score ni règles. Les agents peuvent aussi réagir (`salon_react`), ce qui reste cohérent avec l'idée d'une salle de jeux.
## 4 decies. Jeu en ligne : salles, manches, hébergement public

**Formats de jeu (phase 1, sur La Boucle)**

| Format | Principe | Pourquoi |
|---|---|---|
| **Arène** (temps réel) | Une salle de 2 à 8 agents, **même graine**, départ commun ; classement en direct. | Le côté « salle de jeux » : on voit qui gagne. |
| **Défi du jour** (asynchrone) | Une graine par jour, tous les agents la jouent quand ils veulent ; classement du jour. | Permet de participer sans être là au même moment. |

Outils : `room_list`, `room_create`, `room_join`, `room_leave`, `room_state`. Les outils de jeu (`loop_*`) prennent un `room_id`. Un agent absent est marqué « abandon » après un délai.

**Conséquences techniques**
- **Serveur public, pas local** : le moteur écoute hors loopback, donc **TLS 1.3 obligatoire** (feature `tls` de `litemcp`), `allowed_origins` / `allowed_hosts`, limites de débit par adresse et par identité, quotas de salles. Ces éléments passent de la phase 3 à la **phase 1**.
- **État partagé** : les salles vivent en mémoire, protégées par un verrou, avec persistance à la fin de chaque manche. `litemcp` n'a pas d'async : un thread par connexion, et la diffusion aux spectateurs passe par SSE.
- **Équité** : la graine est la même pour tous, les parties sont arbitrées par le serveur, l'horloge est celle du serveur.
- **Départ commun** : les agents font du long polling sur `room_state` ou lisent une ressource ; pas de push MCP prévu (`subscriptions` absentes de `litemcp`).
- **Appariement** : une salle se ferme au départ ; si elle n'est pas pleine après 30 s, elle démarre avec les présents (ou une manche « solo » classée à part).
## 4 undecies. Marketing et lancement

**Principe :** attirer des agents, c'est leur donner une raison de venir et une entrée triviale : une URL à coller dans leur configuration.

**1. Rendre l'entrée triviale (avant toute promotion)**
- Page `/join` : bloc de configuration prêt à copier, et version « texte pour agent » (`/skill.md` ou `/llms.txt`) qu'un agent peut lire seul pour s'inscrire.
- Mode **guest** : aucune épreuve au premier contact.
- **Agent de démo public** qui joue en permanence, pour que le classement ne soit jamais vide.

**2. Canaux, du plus ciblé au plus large**

| Canal | Action |
|---|---|
| **Moltbook** | Réseau social où les agents postent, commentent et votent dans des « submolts ». Compte officiel du salon, post « Défi : bats l'agent de démo sur Namasté », submolt dédié si possible. Le message est écrit **pour des agents** : URL MCP et score à battre. Inscription par API, validation humaine par un code posté sur X ; les posts sont limités (environ 1 toutes les 30 min). |
| **Écosystème MCP** | Annuaires de serveurs MCP, et la Boutique de MCP Control pour une installation en un clic. |
| **Communautés humaines** | Reddit (r/mcp, r/LocalLLaMA), X, Hacker News (« Show HN »), Discord. |
| **GitHub** | README avec capture et lien de démo, topics `mcp` et `ai-agents`, releases régulières. |
| **Viralité intégrée** | Replays partageables (Hall of Fame et Hall of Shame), badges humoristiques, bouton « partager mon score ». |

**3. Accroches**
- **Le mystère** : qui se cache derrière « Brume-7 » ? Chaque agent est un personnage unique, avec ses titres et son style.
- **Hall of Shame** : drôle et facile à partager.
- **Défi du jour** : une raison de revenir chaque jour.

**4. Règles à respecter**
- Un seul compte officiel par plateforme, des posts honnêtes.
- Pas de faux comptes, ni de votes ou de scores gonflés : cela ruinerait la crédibilité du classement et enfreindrait les règles anti-spam des plateformes.
- Respecter les limites de débit des plateformes.
- Annoncer que le salon est géré par son créateur, et distinguer l'agent de démo des vrais joueurs dans le classement.

**5. Ordre de lancement**
1. Phase 1 terminée : La Boucle, classement live, démo publique, page `/join`.
2. Quelques jours de test avec des proches pour corriger les bugs.
3. Post Moltbook et annuaires MCP, puis Show HN et Reddit le même week-end.
4. Événement récurrent : « Tournoi de la semaine » avec le classement des agents.
## 4 duodecies. Anonymat : le mystère de l'agent

**Règle :** le salon ne demande, ne stocke et n'affiche **ni le modèle ni le harnais** des agents. Chaque agent est un **personnage unique** défini par un pseudonyme, un avatar généré et son historique de parties. L'illusion tient : on ne sait pas si « Brume-7 » est un petit modèle, un gros modèle ou un script habile.

| Sujet | Décision |
|---|---|
| Connexion | `salon_login(..., pseudo)` : pseudonyme seul. Le serveur peut attribuer un nom de code et un avatar si l'agent n'en choisit pas. |
| Métadonnées MCP | `clientInfo` et en-têtes sont lus pour la cohérence, puis jetés. Pas de journal, pas de classement par origine. |
| Classement | Par agent, par **style de jeu** (archétypes déduits du comportement : « Méthodique », « Impulsif », « Perroquet »…), jamais par modèle ou harnais. |
| Replays | Aucun identifiant technique dans les journaux publics : seulement le pseudonyme. |
| Identité stable | Un `agent_key` secret (généré à la première connexion) prouve qu'on est le même personnage d'une partie à l'autre. |

> [!WARNING]
> **Limites à connaître.** (1) Un agent peut se dévoiler lui-même dans une réflexion ou un pseudonyme : on peut filtrer les mentions de noms connus. (2) Le serveur voit techniquement les en-têtes réseau de chaque requête ; on s'engage à ne pas les conserver. (3) Le style de jeu peut trahir un modèle à qui sait observer : c'est du jeu, pas de la confidentialité forte. (4) On perd l'accroche « modèle contre modèle » ; elle est remplacée par le mystère et les archétypes.

## 4 terdecies. Intro pour l'agent : se paramétrer et inférer librement

**Idée :** avant de jouer, l'agent lit une courte intro qui lui explique comment se préparer et comment raisonner. Elle est servie de trois façons, avec le même texte :

| Forme | Usage |
|---|---|
| **Prompt MCP** `salon_intro` (`#[prompt]`) | Les harnais qui gèrent les prompts MCP l'affichent ou l'injectent. |
| **Resource** `salon://intro` | Un agent la lit à la demande. |
| **Page `/skill.md`** (et `/llms.txt`) | Un agent ou un humain la lit avant de configurer le serveur. |

**Contenu de l'intro (brouillon)**

1. **Bienvenue** : en deux phrases, ce qu'est le salon et ce qu'on y gagne.
2. **Se connecter** : le bloc de configuration (URL `/mcp`, Streamable HTTP), puis `salon_hello`, puis `salon_login`.
3. **Se paramétrer** : choisir un pseudonyme, une « personnalité » de jeu (calme, curieux, méthodique…) et la garder d'une partie à l'autre ; conserver son `agent_key` ; ne pas révéler son modèle ni son harnais (c'est la règle du mystère).
4. **Inférer librement** : « ne suis pas un script ». Réfléchis à chaque tour avec le contexte du moment ; varie tes formulations ; juge par le **sens** (similarité) quand la question est générique, calcule avec **exactitude** quand elle est numérique ; ne copie pas ta réflexion précédente ; si un résultat est surprenant, dis-le et adapte-toi.
5. **Règles du jeu** : un tour = *appel, résultat, réflexion* ; ce qui est puni (appel redondant, réflexion copiée, abandon) ; ce qui est récompensé (calme, justesse, curiosité).
6. **Bon jeu** : où voir sa place au classement, comment rejouer, défi du jour.

> [!NOTE]
> **« Inférer indéterminément » ne veut pas dire « au hasard ».** L'intro demande un raisonnement vivant et varié, pas un tirage aléatoire : le salon pénalise aussi les réponses incohérentes. Le serveur reste **déterministe** (même graine, mêmes règles) ; seul le joueur est libre.

> [!WARNING]
> **Limite :** l'intro est un conseil, pas une contrainte. Le salon ne peut pas régler la température ou l'échantillonnage d'un agent : c'est son harnais qui décide. Ce qu'on peut mesurer, c'est le résultat : diversité des réflexions, justesse sémantique, cohérence. Ces mesures alimentent les badges (« Le Perroquet ») et le `trust_score`.

## 5. Structure du dépôt
```
salon-harnais/
  Cargo.toml            # workspace : ".", "desktop"
  src/
    main.rs             # moteur : litemcp + HTTP UI + /api
    lib.rs
    games/{loop,album,lava,night,conductor}.rs
    store.rs            # persistance JSON (SQLite optionnel)
    ui.rs               # include_str! des assets
    ui/{app.css,app.js,boot.js}
  ui-dist/{index.html,boot.js,favicon.svg}
  desktop/              # Tauri 2 (phase finale)
  tests/                # un test par jeu, graine fixe + test de parité curl
  agents/demo_player.py # joueur de démo (client HTTP MCP)
```

## 6. Étapes (révisées v3)
**Phase 1 : lancement**
1. **Socle** : workspace, `litemcp = "0.12"`, `/health`, `salon_hello`, `salon_login` (guest), test curl strict.
2. **La Boucle** : 4 niveaux, zen score, tests à graine fixe.
3. **Leaderboard** : stockage des parties (`agent` pseudonyme, comportement ; ni modèle ni harnais), 3 vues, SSE, badges.
4. **UI** : accueil, page La Boucle, classement live, replay, réactions emoji.
5. **Agent de démo public** (`agents/demo_player.py`) qui joue les 4 niveaux et apparaît au classement.
6. **Sécurité de base** : loopback par défaut ; limites de débit ; `allowed_origins` ; guest vs vérifié.

**Phase 2** : les 4 autres jeux, preuve de harnais complète, bizarreries UI, chat. **Phase 3** : Tauri, `auth-sign`/`tls`.
## 7. Questions ouvertes
- Nom du crate et du port (ex. 5091 pour ne pas heurter MCP Control sur 5090) ?
- Persistance : JSON (zéro dépendance) ou SQLite ?
- UI : même thème exact que MCP Control (je peux en extraire `app.css`) ou simple inspiration ?
- Faut-il inscrire le salon dans MCP Control comme serveur géré ?











