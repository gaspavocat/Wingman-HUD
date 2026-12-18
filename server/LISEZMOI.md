# Serveur CS2 du tournoi : MatchZy + le bot Discord

Ce dossier explique comment préparer le **serveur CS2 sous Ubuntu** pour que le **bot Discord** (sur le
Raspberry Pi) lance les matchs tout seul et récupère les résultats.

Comment ça marche, en bref :

1. Un organisateur tape **`/server launch`** et choisit le match (rien à faire avant : le veto se fait en jeu).
2. Le bot envoie le match au serveur CS2 (équipes avec leurs SteamID, pool de maps, ordre du veto, mode Wingman).
   Seuls les 4 joueurs du match (et les casteurs) peuvent entrer. Les joueurs reçoivent la commande
   `connect` dans leur salle de match.
3. Quand les 4 joueurs sont là, **le veto se fait dans le jeu** (joueurs bloqués au spawn) : le capitaine dont c'est
   le tour tape `.ban nuke` / `.pick inferno` dans le chat. Pas de couteau : sur une map pickée, l'autre équipe
   choisit son side (`.ct` / `.t`) ; sur le decider (ou la map d'un BO1), c'est l'équipe qui n'a **pas** fait le
   dernier ban. La salle du match sur Discord suit le veto en direct.
4. Après le veto : **warmup de 30 s** (invulnérable 3 s à chaque respawn) puis la map démarre toute seule, **sans
   `.ready`**. En BO3, tout le veto est fait au début, puis les maps s'enchaînent avec 30 s de warmup entre chaque.
   Overtime infini (MR3 jusqu'à ce qu'une équipe gagne).
5. À la fin de chaque map, le bot poste les stats dans le salon du tournoi (K, D, A, ADR, HS %, KAST, MVP).
   À la fin du match (BO1 ou BO3), le résultat est enregistré dans l'arbre tout seul, et pour un BO3
   le bot poste aussi les totaux de la série. Plus besoin de cliquer sur « X a gagné ».
6. Le bot envoie aussi l'état du match au **HUD** (via Supabase, section 7) : noms des équipes, maps gagnées,
   côtés et stats de toute la série arrivent tout seuls chez le casteur, où qu'il soit.

**Match joué sur un serveur perso** (pas celui du tournoi) : un admin tape **`/server private`** dans le fil du
match. Le veto et le choix du vainqueur repassent alors sur Discord (boutons de la salle du match, comme avant).
`/server private on:False` remet le match sur le serveur du tournoi.

> Tout se règle **à un seul endroit** : le fichier `.env` du bot sur le Raspberry Pi. Le serveur CS2 n'a besoin
> que du mot de passe RCON. Le bot envoie lui-même au serveur son adresse et son code secret à chaque match.

---

## 1. Ce qu'il faut installer sur le serveur CS2

Trois choses, dans cet ordre :

| Quoi | À quoi ça sert | Où le trouver |
|---|---|---|
| **Metamod:Source 2.0** | permet de charger des plugins dans CS2 | https://www.sourcemm.net/downloads.php?branch=dev (version Linux) |
| **CounterStrikeSharp** (avec runtime) | fait tourner les plugins écrits en C# | https://github.com/roflmuffin/CounterStrikeSharp/releases |
| **MatchZy** | le plugin de match (ready, pauses, démos, stats) | https://github.com/shobhit-pathak/MatchZy/releases |

Dans les commandes ci-dessous, remplace le chemin par celui de ton serveur. Avec le générateur de commande
du dépôt (`outils/cs2-Launcher.html`), c'est par défaut `/mnt/cs2disk/cs2-server`.

```bash
# Le dossier "csgo" du serveur (adapter le début si besoin)
CSGO=/mnt/cs2disk/cs2-server/game/csgo
cd ~
```

### 1.1 Arrêter le serveur CS2

Ferme le serveur avant d'installer (Ctrl+C dans sa fenêtre, ou `screen -r` puis Ctrl+C).

### 1.2 Metamod:Source

```bash
# Nom de la dernière version Linux, puis téléchargement et extraction dans csgo/
MMS=$(curl -s https://mms.alliedmods.net/mmsdrop/2.0/mmsource-latest-linux)
wget "https://mms.alliedmods.net/mmsdrop/2.0/$MMS"
tar -xzf "$MMS" -C "$CSGO"
```

Ensuite il faut dire à CS2 de charger Metamod : ouvrir le fichier `gameinfo.gi`.

```bash
nano "$CSGO/gameinfo.gi"
```

Chercher la partie `SearchPaths`, et **juste après** la ligne `Game_LowViolence	csgo_lv` ajouter :

```
			Game	csgo/addons/metamod
```

Ça doit ressembler à :

```
		SearchPaths
		{
			Game_LowViolence	csgo_lv // Perfect World content override
			Game	csgo/addons/metamod
			Game	csgo
			...
```

Enregistrer : Ctrl+O, Entrée, puis Ctrl+X.

> ⚠️ **Chaque mise à jour de CS2 remet `gameinfo.gi` à zéro.** Si un jour les plugins ne marchent plus après une
> mise à jour de CS2, c'est presque toujours ça : refaire cette étape.

### 1.3 CounterStrikeSharp et MatchZy

Le plus simple : la version de MatchZy **qui contient déjà CounterStrikeSharp** pour Linux
(fichier `MatchZy-<version>-with-cssharp-linux.zip` sur la page des releases). La dernière version au 12/12/2026
était la **0.9.3** :

```bash
VERSION=0.9.3
wget "https://github.com/shobhit-pathak/MatchZy/releases/download/$VERSION/MatchZy-$VERSION-with-cssharp-linux.zip"
sudo apt install -y unzip
unzip -o "MatchZy-$VERSION-with-cssharp-linux.zip" -d "$CSGO"
```

Si la page des releases a une version plus récente, change juste `VERSION=`.

Si à l'étape 1.6 CounterStrikeSharp ne répond pas : télécharger `counterstrikesharp-with-runtime-linux-....zip`
sur https://github.com/roflmuffin/CounterStrikeSharp/releases (dernière version ; MatchZy demande au moins la v369)
et l'extraire de la même façon dans `$CSGO`, puis remettre MatchZy par-dessus.

### 1.4 Nos réglages MatchZy et server.cfg

Depuis ce dépôt, copier sur le serveur :

| Fichier du dépôt | Où le mettre sur le serveur |
|---|---|
| `server/cfg/MatchZy/config_override.cfg` | `$CSGO/cfg/MatchZy/config_override.cfg` |
| `server/cfg/MatchZy/warmup_override.cfg` | `$CSGO/cfg/MatchZy/warmup_override.cfg` (invulnérabilité au respawn) |
| `server/cfg/MatchZy/live_override.cfg` | `$CSGO/cfg/MatchZy/live_override.cfg` (overtime infini) |
| `server/cfg/MatchZy/live_wingman_override.cfg` | `$CSGO/cfg/MatchZy/live_wingman_override.cfg` (pareil en Wingman) |
| `server/cfg/MatchZy/deathmatch.cfg` | `$CSGO/cfg/MatchZy/deathmatch.cfg` (deathmatch AK + Deagle + kevlar en zone Wingman quand il n'y a pas de match) |
| `server/matchzy-ttc/MatchZy.dll` | `$CSGO/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll` (MatchZy modifié, voir `server/matchzy-ttc/LISEZMOI.md`) |
| `server/cfg/server.cfg.exemple` | `$CSGO/cfg/server.cfg` (s'il existe déjà : ajouter juste les lignes qui manquent) |
| `server/cfg/MatchZy/admins.json.exemple` | `$CSGO/cfg/MatchZy/admins.json` (mettre **ton** SteamID64 à la place du 7656…000) |

Puis ouvrir `$CSGO/cfg/server.cfg` et remplacer `CHANGE_MOI...` par un **mot de passe RCON long** (lettres et
chiffres, pas d'espace ni de guillemet). Ce mot de passe ne va **jamais** sur GitHub.

Être admin MatchZy (fichier `admins.json`) permet de taper dans le chat `.forceready`, `.pause`, `.restore`,
`.endmatch`, etc.

### 1.5 Lancer le serveur avec `-usercon`

Sans l'option **`-usercon`**, le RCON de CS2 ne répond pas et le bot ne peut rien faire.
Le générateur `outils/cs2-Launcher.html` l'ajoute maintenant tout seul ; si tu tapes la commande à la main,
ajoute `-usercon` après `-dedicated`.

Le mode de jeu au démarrage n'a pas d'importance : MatchZy passe le serveur en Wingman tout seul pour chaque
match du bot (`"wingman": true`).

Quand aucun match n'est chargé, le serveur tourne en **deathmatch** dans la zone Wingman de la map (AK-47 + Desert
Eagle + kevlar au spawn, achat partout, chacun pour soi) : réglé par `matchzy_autostart_mode 3` dans
`config_override.cfg` et par `cfg/MatchZy/deathmatch.cfg` (il faut le MatchZy modifié, voir
`server/matchzy-ttc/LISEZMOI.md`). Lancer le serveur en Wingman (`+game_type 0 +game_mode 2` dans la commande),
sinon la map est rechargée une fois au démarrage. Pour couper le deathmatch : `matchzy_autostart_mode 1`
(attente d'un match en warmup, comme avant).

### 1.6 Vérifier

Dans la console du serveur :

```
meta list            → doit afficher CounterStrikeSharp
css_plugins list     → doit afficher MatchZy
```

---

## 2. Réseau

- Le **bot** (Raspberry Pi) parle au serveur en **TCP 27015** (RCON) sur le réseau de la maison.
- Le **serveur** parle au bot sur le **port 3100** du Pi (adresse `MATCHZY_BOT_URL`).
- Les **joueurs** jouent en **UDP 27015** (redirection de port sur la box, sûrement déjà faite).

⚠️ N'ouvre **pas** le TCP 27015 sur la box vers Internet : c'est le RCON, il doit rester dans la maison.

Si le pare-feu `ufw` est actif sur le serveur Ubuntu, autoriser le Pi :

```bash
sudo ufw allow from 192.168.0.47 to any port 27015 proto tcp
```

Test depuis le serveur Ubuntu (le bot doit être démarré avec la nouvelle version) :

```bash
curl http://192.168.0.47:3100/matchzy/health
```

Ça doit répondre `ok`.

---

## 3. Le `.env` du bot (sur le Raspberry Pi)

Ajouter ces lignes dans `/home/mpo/cs2-tournament-manager/.env` (exemples ; mettre tes vraies valeurs) :

```
CS2_SERVER_HOST=192.168.0.XX        # IP du serveur Ubuntu dans la maison
CS2_SERVER_PORT=27015
CS2_RCON_PASSWORD=le_meme_que_rcon_password_du_server_cfg
CS2_CONNECT_ADDRESS=TON_IP_PUBLIQUE:27015   # ce que les joueurs tapent après "connect"
# CS2_SERVER_PASSWORD=               # seulement si server.cfg a un sv_password
MATCHZY_BOT_URL=http://192.168.0.47:3100
```

Le code secret entre le serveur et le bot est créé tout seul par le bot (fichier `data/matchzy/secret.txt`).

Les **casteurs** : toute personne avec un rôle Discord dont le nom contient « cast » (Caster, Casteur…) et un
Steam lié est ajoutée comme spectateur de chaque match. Pour ajouter un SteamID en plus : `MATCHZY_SPECTATORS=7656…`.

Redémarrer le bot (bouton Restart de `#contrôle-du-bot`), puis sur Discord : **`/server test`**.
Il dit si le RCON marche, si MatchZy est chargé et si les maps Wingman du bot existent sur le serveur.

### Si une map est « introuvable »

Le bot traduit les noms de maps de ses pools en noms de fichiers CS2 (`Overpass (Wingman)` → `de_overpass`…).
Les noms de **Poseidon, Cobblestone, Debris, El Dorado** sont une supposition (`de_poseidon`, `de_cbble`,
`de_debris`, `de_eldorado`). Si `/server test` en signale une, taper `maps *` dans la console du serveur pour
voir le vrai nom, puis l'écrire dans le `.env` du bot, par exemple :

```
MATCHZY_MAPS=Cobblestone=de_cobblestone;Debris=de_debris_wm
```

(Une map du Workshop marche aussi avec son numéro : `MATCHZY_MAPS=Poseidon=3070000000`, non testé.)

---

## 4. Les commandes Discord

| Commande | Qui | Ce qu'elle fait |
|---|---|---|
| `/server launch match:` | organisateurs | envoie le match sur le serveur ; le veto se fait ensuite en jeu |
| `/server private` | organisateurs | dans le fil du match : match sur un serveur perso, veto et vainqueur sur Discord (`on:False` pour annuler) |
| `/server cancel` | organisateurs | arrête le match en cours sur le serveur, sans vainqueur |
| `/server test` | organisateurs | vérifie RCON, MatchZy, les maps et l'adresse du bot |
| `/server file match:` | organisateurs | montre le fichier MatchZy du match (pour vérifier) |
| `/steamid see / fix / remove` | staff | voir ou corriger le SteamID d'un joueur |

Si le veto avait été fini sur Discord avant `/server launch`, le bot garde ces maps et ces côtés (pas de veto en jeu).
Pendant un match sur le serveur, les capitaines ne peuvent plus cliquer sur « X a gagné » (c'est le serveur qui
envoie le résultat) ; un admin peut toujours trancher à la main (forfait).

Les joueurs lient leur Steam comme avant : bouton **🎮 Lier mon Steam**. Sans Steam lié, `/server launch`
refuse et dit qui doit le lier (le serveur ne laisse entrer que les SteamID du match).

Si le résultat est déjà donné par les capitaines ou un organisateur, le serveur ne l'écrase jamais : s'il dit
autre chose, un message part dans `#bot-logs`.

---

## 5. Test à la main avec 4 joueurs (sans le bot)

1. Ouvrir `server/exemple-match-test.json`, remplacer les 4 SteamID64 par ceux des 4 joueurs du test
   (pour trouver un SteamID64 : https://steamid.io).
2. Le copier sur le serveur dans `$CSGO/exemple-match-test.json`.
3. Dans la console du serveur : `matchzy_loadmatch exemple-match-test.json`
4. Les 4 joueurs se connectent ; ce fichier de test n'a pas de veto : ça démarre 30 s après la connexion des 4.
5. Arrêter le test : `css_endmatch` dans la console.

Ce match de test (n° 999001) n'est pas connu du bot : il ne poste rien sur Discord, c'est normal.

---

## 6. En cas de problème

| Symptôme | Cause probable |
|---|---|
| `/server test` : « mauvais mot de passe RCON » | `CS2_RCON_PASSWORD` ≠ `rcon_password` du server.cfg |
| `/server test` : « le serveur ne répond pas » | serveur éteint, mauvaise IP, ou lancé sans `-usercon` |
| « CounterStrikeSharp ne répond pas » | `gameinfo.gi` remis à zéro par une mise à jour de CS2 (étape 1.2) |
| « n'a pas téléchargé le fichier du match » | le serveur n'arrive pas à joindre le Pi : tester `curl .../matchzy/health` |
| Rien n'arrive sur Discord à la fin d'une map | même chose : le serveur doit pouvoir joindre `MATCHZY_BOT_URL` |
| Un joueur est expulsé en entrant | son Steam lié n'est pas le compte avec lequel il joue : `/steamid corriger` puis relancer le match |

---

## 🎯 Quêtes du tournoi (premier kill au Zeus, au couteau…)

Les organisateurs ajoutent des quêtes dans **Gérer un tournoi → 🎯 Quêtes** (ex. « premier kill au Zeus » → un skin Zeus).
Pour voir les kills, le bot demande au serveur CS2 d'envoyer **son log** à chaque `/server launch` :

```
log on; logaddress_delall_http; logaddress_add_http "<MATCHZY_BOT_URL>/cs2/log/<code secret>"
```

Rien à installer : c'est une commande de base de CS2. Seuls les kills **pendant une map en live** comptent
(pas le warmup, pas le round au couteau, jamais sur un coéquipier), et seulement ceux des joueurs du match
qui ont lié leur Steam. Les quêtes « Autre » (ace, clutch…) sont données à la main par un organisateur.

---

## 7. HUD du casteur relié au match (Supabase)

Le PC du casteur n'est pas dans la maison : le bot dépose l'état du match dans une petite base **Supabase** (projet
« MyHUD »), et le HUD la lit toutes les 5 s par Internet. Rien à ouvrir sur la box.

1. **Une seule fois** : dans Supabase → SQL Editor, coller et lancer `server/supabase_hud.sql` (crée la table
   `hud_matches`, lisible par tout le monde, modifiable seulement par le bot).
2. Dans le `.env` du bot sur le Pi :
   ```
   SUPABASE_URL=https://rwgxasebtzuzqsvlfnfq.supabase.co
   SUPABASE_SERVICE_KEY=la_cle_service_role    # Supabase → Project Settings → API keys → service_role (secret)
   ```
   La clé `service_role` ne va **jamais** sur GitHub ni dans le HUD.
3. Dans la config du HUD, onglet Match : la carte **« Match du serveur (automatique) »** est cochée par défaut.
   Les noms, les maps gagnées, le format et le côté de chaque équipe se remplissent tout seuls.
   Onglet Scoreboard & résumé : « Stats de toute la série » montre les stats additionnées de toutes les maps
   (fait tout seul à la fin d'un BO3).

Sans ces deux lignes dans le `.env`, tout marche comme avant, le HUD se règle juste à la main.

### Bouton « 🎮 Se connecter »

Le message « Le serveur est prêt » a un bouton **Se connecter** : il lance CS2 et rejoint le serveur en un clic, comme sur
FACEIT (la commande `connect` reste affichée en secours). Discord n'accepte que des liens https, donc le bouton passe par
la fonction Supabase **`connect`** (code dans `server/supabase-connect/index.ts`, déjà en ligne sur le projet MyHUD) qui
renvoie tout de suite vers `steam://connect/IP:port`. Elle n'accepte qu'une adresse « IP:port » (et un mot de passe simple),
ne lit ni n'écrit rien. Le bouton apparaît dès que `SUPABASE_URL` est dans le `.env` ; `CS2_CONNECT_URL=off` le retire.
La première fois, le navigateur demande « Ouvrir Steam ? » : cocher « toujours autoriser ».
