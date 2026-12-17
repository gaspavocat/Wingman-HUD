# Veto des maps et choix du side en jeu (MatchZy, sans knife round)

Le veto se fait directement dans le chat du serveur CS2, avec MatchZy 0.9.3.

## Règle appliquée

- Une équipe **pick** une map : c'est l'autre équipe qui choisit son side sur cette map.
- La dernière map restante (le *decider*, ou la map du BO1) : c'est l'équipe qui **n'a pas fait
  le dernier ban** qui choisit son side.
- **Aucun knife round.**

MatchZy fait déjà les deux premiers points avec `"side_type": "standard"`, mais il lance un knife
round sur le decider. Le patch `patch/ttc-decider-sans-knife.patch` (un seul fichier, `MapVeto.cs`)
remplace ce knife round par le choix du side.

## Déroulé en jeu

1. Charger le match : `matchzy_loadmatch configs/bo3_wingman.json` (chemin relatif au dossier
   `csgo/` du serveur), ou par RCON depuis le bot.
2. Les 4 joueurs se connectent et tapent `.ready`.
3. MatchZy désigne un capitaine par équipe et affiche à qui c'est le tour.
4. Le capitaine tape `.ban <map>` ou `.pick <map>` (ex. `.ban nuke`), puis `.ct` ou `.t` quand
   c'est à son équipe de choisir le side.
5. À la fin, MatchZy annonce les maps et change de map tout seul.

## Ordre du veto dans les configs

Pool de 5 maps (celles du radar du HUD : Inferno, Nuke, Overpass, Vertigo, Cobblestone).

| Format | Étapes | Choix du side |
|---|---|---|
| BO3 | Éq.1 ban, Éq.2 ban, Éq.1 pick, Éq.2 pick, decider | map 1 : Éq.2 · map 2 : Éq.1 · decider : Éq.1 (Éq.2 a fait le dernier ban) |
| BO1 | Éq.1 ban, Éq.2 ban, Éq.1 ban, Éq.2 ban, map restante | Éq.1 (Éq.2 a fait le dernier ban) |

Pour changer le pool ou l'ordre : modifier `maplist` et `veto_mode` dans le JSON
(`veto_mode` doit avoir une étape de moins que le nombre de maps).
Remplacer les SteamID64 et les noms d'équipe pour chaque match.

## Installer le MatchZy patché

1. Compiler : dans les sources de MatchZy 0.9.3, remplacer `MapVeto.cs` par `patch/MapVeto.cs`
   (ou `git apply patch/ttc-decider-sans-knife.patch`), puis `dotnet build -c Release` (.NET 10).
2. Sur le serveur, remplacer
   `game/csgo/addons/counterstrikesharp/plugins/MatchZy/MatchZy.dll` par la DLL compilée
   (garder une copie de l'ancienne).
3. Redémarrer le serveur ou `css_plugins reload MatchZy`.

Attention : une mise à jour de MatchZy écrase le patch, il faudra le réappliquer.

`patch/MapVeto.cs` vient de MatchZy (licence MIT, © 2023 Shobhit Pathak), modifié pour ce tournoi.
