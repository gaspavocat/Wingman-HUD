# MatchZy TTC (MatchZy 0.9.3 modifié pour The Tournament Cave)

`MatchZy.dll` = MatchZy 0.9.3 officiel + `ttc-matchzy-0.9.3.patch`. Plugin CounterStrikeSharp du serveur CS2 :
il fait tourner les matchs envoyés par le bot (veto, warmup, maps, résultat) et le deathmatch entre les matchs.

## Ce qui change par rapport à MatchZy

| | Changement |
|---|---|
| Français | Tous les messages du plugin sont en français, quelle que soit la langue du serveur ou du jeu du joueur (`lang/fr.json` forcé, textes écrits en dur traduits). Les textes de CS2 lui-même (HUD, « Warmup », kill feed…) restent dans la langue du jeu de chacun. |
| Veto | **Menu à l'écran** pour le capitaine dont c'est le tour (W / S pour choisir, E pour valider), **30 s par étape** sinon choix au hasard (rappel dans le chat à 10 s ; pas de compte à rebours dans le menu, car chaque changement de texte rejoue l'animation du panneau du jeu). Avec plus de 4 maps, elles s'affichent 2 par ligne pour que tout tienne. Les autres joueurs et les casteurs voient qui joue, les maps choisies et celles qui restent. Le veto se fait dans un round qui ne peut pas finir, ni warmup ni pause (les messages « Warmup » et « MATCH PAUSED » du jeu cachaient le menu une fois par seconde) : les joueurs sont remis sur leurs spawns et ne peuvent ni bouger, ni tirer (comme au freezetime), jusqu'à la fin du veto, ni acheter (l'achat revient à la fin du veto). Pas de tir allié pendant l'échauffement d'un match (`warmup_override.cfg`). |
| Sides | Pas de knife round : sur une map pickée, l'autre équipe choisit son side ; sur le decider (ou la map d'un BO1), c'est l'équipe qui n'a pas fait le dernier ban. Il faut `"side_type": "standard"` dans le match (le bot le met). |
| Départ | Avec `matchzy_ready_mode 1`, pas de `.ready` : le match part quand tout le monde est là, 5 s avant le veto, `matchzy_join_start_delay` de warmup avant chaque map (le bot met 1 min entre les maps d'un BO3). Plus aucun message « Unready players… » : sans match chargé (deathmatch), `.ready` ne sert à rien et ne lance rien. |
| Forfait | `.ff` (ou `!ff`) : toute l'équipe présente vote dans les 60 s (un seul joueur s'il est seul). L'autre équipe gagne la série ; le bot l'enregistre comme forfait. |
| Aide | Message dans le chat au début du veto et de chaque map avec les commandes des joueurs. |
| Admin | `.cancel` (annule, le bot le marque annulé) et `.restart` (le bot recharge le match depuis le début ; s'il ne l'a pas fait au bout de 15 s, le serveur recharge lui-même le même match, veto compris). `.forcestart` démarre le match chargé même si une équipe est incomplète, veto compris : les choix d'une équipe sans joueur sont faits au hasard après 3 s. Refusé sans match chargé (MatchZy lançait sinon un match improvisé sur la map actuelle, sans veto). Doublons retirés (`.annuler`, `.relancer`, `.restartmatch`, `.rr`, `.start`, `.force`) ; `.team1` / `.team2` désactivés (les noms viennent du bot). |
| Entre les matchs | `matchzy_autostart_mode 3` : deathmatch en zone Wingman (AK-47 + Deagle + kevlar, munitions infinies, `cfg/MatchZy/deathmatch.cfg`) au démarrage, après chaque match et après `.exitprac`. |
| Test | `matchzy_veto_solo 1` : tester le veto tout seul (voir plus bas). |

## Commandes des joueurs (chat du jeu)

Les commandes s'écrivent avec un point (`.pause`) ; la plupart marchent aussi avec `!` (`!pause`).

| Commande | Effet |
|---|---|
| Menu à l'écran | **W / S** : choisir, **E** : valider (ban, pick, puis side), pour le capitaine dont c'est le tour |
| `.ban <map>` / `.pick <map>` | en secours : bannir / choisir une map (une partie du nom suffit, ex. `.ban nuke`) |
| `.ct` / `.t` | en secours : choisir son side de départ quand c'est à son équipe |
| `.pause` (`.p`) | met le match en pause |
| `.unpause` (`.up`) | reprend le match (les deux équipes doivent le taper) |
| `.tac` | timeout tactique |
| `.tec` (`.tech`) | pause technique |
| `.ff` | voter le forfait de son équipe (toute l'équipe présente, dans les 60 s). Pas de `.gg` : les joueurs écrivent « gg » par politesse |
| `.stop` | revenir au début du round en cours (les deux équipes doivent le taper, si les backups sont activés) |
| `.coach t` / `.coach ct` / `.uncoach` | devenir coach d'une équipe / arrêter |
| `.help` | liste des commandes en français, selon le moment (entraînement, deathmatch, match) ; les commandes admin seulement pour les admins |

Le capitaine est le premier joueur de l'équipe ; s'il part, son coéquipier prend la main.

## Commandes admin (chat du jeu, admins MatchZy seulement)

| Commande | Effet |
|---|---|
| `.cancel` | **annule le match** sans vainqueur ; le bot le marque annulé sur Discord (comme `/server cancel`) |
| `.restart` | **relance le match depuis le début**, veto compris : le bot le recharge (sinon le serveur le recharge lui-même au bout de 15 s) |
| `.kick <joueur>` | expulse un joueur du serveur, sans bannissement (une partie du nom suffit ; si plusieurs joueurs correspondent, la liste s'affiche) |
| `.endmatch team1` / `.endmatch team2` | termine le match en donnant la victoire à une équipe (pour annuler : `.cancel`) |
| `.forcestart` | démarre le match chargé par le bot sans attendre tous les joueurs, veto compris (une équipe vide a ses choix faits au hasard). Sans match chargé, refusé : on lance depuis Discord |
| `.forceready` | déclare son équipe prête |
| `.skipveto` (`.sv`) | saute le veto (maps dans l'ordre du match) |
| `.fp` / `.fup` (`.forcepause` / `.forceunpause`) | pause / reprise imposée par l'admin |
| `.restore <round>` | revient au début d'un round (backup) |
| `.addreadytime <secondes>` | laisse plus de temps aux équipes pour être prêtes |
| `.readyrequired <n>` | nombre de joueurs prêts demandé |
| `.playout` | jouer tous les rounds (même si le match est plié) |
| `.roundknife` (`.rk`) | active / coupe le knife round |
| `.whitelist` (`.wl`) | réserve le serveur aux joueurs du match |
| `.map <map>` / `.reloadmap` (`.rmap`) | change de map / recharge la map |
| `.settings` | réglages du match en cours |
| `.asay <texte>` | message admin à tout le serveur |
| `.rcon <commande>` | commande dans la console du serveur |
| `.prac` / `.match` (`.exitprac`) | mode entraînement / sortie de l'entraînement : retour au deathmatch si aucun match n'est chargé |
| `.sleep` | met MatchZy en veille |

Sur Discord, `/server` sert aux organisateurs, avant le match ou de l'extérieur : `/server launch` (envoyer le match),
`/server cancel` (l'arrêter), `/server testmatch` (match de test), `/server status` (vérifier la connexion au serveur),
`/server file`, `/server private`. Les commandes avec un point servent en jeu, pendant le match.

## Console du serveur / RCON

| Commande | Effet |
|---|---|
| `matchzy_loadmatch_url "<url>"` | charge un match (c'est ce que fait `/server launch`) |
| `get5_endmatch` / `get5_endmatch team1` | annule le match / le termine avec un vainqueur |
| `matchzy_listbackups <id>` / `matchzy_loadbackup <fichier>` | liste / restaure un backup |
| `matchzy_addplayer <steamid64> team1\|team2\|spec "<nom>"` | ajoute un joueur au match chargé |
| `get5_status` | état du match (JSON) |
| `css_plugins reload MatchZy` | recharge le plugin (après avoir remplacé la DLL) |

Réglages TTC (dans `cfg/MatchZy/config_override.cfg`, ou à taper dans la console) :

| Réglage | Effet |
|---|---|
| `matchzy_autostart_mode 3` | deathmatch Wingman quand aucun match n'est chargé |
| `matchzy_ready_mode 1` | départ sans `.ready`, quand tous les joueurs sont là |
| `matchzy_join_start_delay 30` | secondes de warmup avant chaque map |
| `matchzy_time_to_start_veto <s>` / `matchzy_time_to_start <s>` | temps pour être au complet, sinon forfait (le bot les règle) |
| `matchzy_veto_solo 1` / `0` | test tout seul : une équipe vide compte comme complète et le joueur seul est capitaine des deux. Le bot le met à 1 dans les matchs de test (`/server testmatch`), remis à 0 à la fin du match |

## Tester le veto tout seul

1. Sur Discord : `/server testmatch` en BO3 avec veto (le bot active `matchzy_veto_solo` pour ce match : 1 joueur suffit).
2. Connecte-toi : le veto démarre et tu es capitaine des deux équipes. Fais les étapes avec le menu (W / S, E) ;
   attends 30 s sur une étape pour voir le choix au hasard. `.ff` termine le match.

## Installer

Sur le serveur, garder une copie de l'ancien fichier puis remplacer :

```bash
CSGO=/mnt/cs2disk/cs2-server/game/csgo
cp "$CSGO/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll" ~/MatchZy.dll.ancien
cp MatchZy.dll "$CSGO/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll"
```

Puis redémarrer le serveur (ou `css_plugins reload MatchZy` dans la console).

⚠️ Une mise à jour de MatchZy écrase ce fichier : réappliquer le patch sur la nouvelle version
(`git apply ttc-matchzy-0.9.3.patch` dans les sources de MatchZy 0.9.3, puis `dotnet build -c Release`, .NET 10).

`MatchZy.dll` vient de MatchZy (licence MIT, © 2023 Shobhit Pathak), modifié pour ce tournoi.
