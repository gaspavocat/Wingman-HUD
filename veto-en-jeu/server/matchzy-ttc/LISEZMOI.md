# MatchZy 0.9.3 modifié pour The Tournament Cave

`MatchZy.dll` = MatchZy 0.9.3 officiel + `ttc-matchzy-0.9.3.patch` (8 changements) :

1. **Pas de knife round sur le decider** (et la map d'un BO1) : l'équipe qui n'a **pas** fait le dernier ban
   choisit son side (`.ct` / `.t`). Comme avant, sur une map pickée, c'est l'autre équipe qui choisit.
   Il faut `"side_type": "standard"` dans le fichier du match (le bot le met).
2. **Pas de compte à rebours avant le veto** avec `matchzy_ready_mode 1` : 5 s au lieu de 30 s. Les 30 s de
   warmup (`matchzy_join_start_delay 30`) restent avant chaque map.
3. **Deathmatch quand aucun match n'est chargé** : nouveau `matchzy_autostart_mode 3`. Au démarrage du serveur
   et après chaque fin de match (BO1/BO3, `/server cancel`, forfait), le serveur reste (ou passe) en mode **Wingman**
   (seulement la zone Wingman de la map ; rechargement de la map si le serveur n'était pas en Wingman, `de_inferno`
   si elle n'est pas valide) et exécute `cfg/MatchZy/deathmatch.cfg` : warmup sans fin, chacun pour soi,
   AK-47 + Desert Eagle + kevlar au spawn, achat partout. Quand le bot charge un match, le warmup du match
   remet les réglages normaux. Après un `/server cancel`, un match lancé juste après passe en priorité.
4. **Menu de veto à l'écran** : pendant le veto, le capitaine dont c'est le tour voit un menu au centre de l'écran
   (ban, pick, puis CT / T) : **W / S** pour changer de ligne, **E** pour valider. Les autres joueurs (et les casteurs)
   voient qui doit jouer, les maps déjà choisies et celles qui restent. Les commandes `.ban` / `.pick` / `.ct` / `.t`
   marchent toujours en secours. **Chrono de 30 s par étape** (affiché dans le menu, rouge sous 10 s) : sans choix du
   capitaine, le serveur bannit / choisit la map / choisit le side au hasard et le dit dans le chat. Aperçu : `veto-en-jeu/captures/menu-veto-en-jeu.png`.
5. **Forfait par vote** : `.gg` ou `.ff` (aussi `!gg` / `!ff`) pendant un match chargé (veto, warmup, maps). Les 2 joueurs de
   l'équipe doivent le taper dans les 60 s (un seul suffit s'il est seul dans son équipe). L'autre équipe gagne la série,
   et `series_end` contient `"forfeit": "team1"` ou `"team2"` pour que le bot l'affiche comme un forfait. En entraînement,
   `.ff` garde son rôle d'origine (accélérer le temps).
6. **Message d'aide** dans le chat au début du veto et de chaque map : `.pause` / `.unpause`, `.tac`, `.tec`
   (nouvel alias de `.tech`), `.gg` / `.ff`. Le **veto se fait pendant le warmup** (chrono du warmup arrêté) et non plus
   pendant une pause : le message « MATCH PAUSED » du jeu prenait la place du menu et le faisait clignoter. Le menu
   affiche « W / S : choisir · E : valider » en bas ; plus d'indications du veto dans le chat.
7. **Test du veto en solo** : `matchzy_veto_solo 1` dans la console du serveur (ou par RCON), désactivé par défaut.
   Une équipe vide compte comme complète dès qu'un joueur est là, et ce joueur est capitaine des deux équipes
   (il fait les bans, les picks et les sides des deux). Remettre `matchzy_veto_solo 0` après le test.
8. **Commandes admin pour le match du bot** : `.cancel` (ou `.annuler`) annule le match sans vainqueur (le bot le marque
   annulé sur Discord, comme `.endmatch`). `.relancer` (ou `.restartmatch`) annule le match avec `"restart": true` dans
   `series_end` : le bot le recharge tout seul sur le serveur, veto compris, comme un `/server launch`. Le `.restart` de
   MatchZy, lui, décharge le match sans prévenir le bot : ne pas l'utiliser pour un match du bot.

### Tester le veto tout seul
1. Console du serveur (ou RCON) : `matchzy_veto_solo 1`.
2. Sur Discord : `/server testmatch` en BO3 avec veto, toi seul dans l'équipe 1 (si un joueur est exigé en équipe 2,
   mets quelqu'un qui ne se connecte pas).
3. Connecte-toi : le veto démarre, tu fais toutes les étapes avec le menu (W / S, E). Attends 30 s sur une étape pour
   voir le choix au hasard. `.gg` termine le match.
4. `matchzy_veto_solo 0` à la fin.

## Installer

Sur le serveur, garder une copie de l'ancien fichier puis remplacer :

```bash
CSGO=/mnt/cs2disk/cs2-server/game/csgo
cp "$CSGO/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll" ~/MatchZy.dll.officiel
cp MatchZy.dll "$CSGO/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll"
```

Puis redémarrer le serveur (ou `css_plugins reload MatchZy` dans la console).

⚠️ Une mise à jour de MatchZy écrase ce fichier : il faudra réappliquer le patch sur la nouvelle version
(`git apply ttc-matchzy-0.9.3.patch` dans les sources de MatchZy, puis `dotnet build -c Release`, .NET 10).

## Commandes du veto en secours (chat du jeu, capitaine de l'équipe dont c'est le tour)

Le plus simple : le menu à l'écran (W / S puis E). Sinon :

| Commande | Effet |
|---|---|
| `.ban nuke` | bannit une map (une partie du nom suffit) |
| `.pick inferno` | choisit une map |
| `.ct` / `.t` | choisit le side de départ |

MatchZy prend comme capitaine le premier joueur de l'équipe ; s'il part, son coéquipier prend la main.

`MatchZy.dll` vient de MatchZy (licence MIT, © 2023 Shobhit Pathak), modifié pour ce tournoi.
