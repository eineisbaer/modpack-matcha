# Winter 2026 Matcha (packwiz)

Minecraft 26.3, Fabric 0.20.1. Um [Matcha Flavoured](https://modrinth.com/mod/matcha-flavoured) herum gebaut, Grundlage ist die Instanz "26.3" von Lars (34 Mods), dazu Extras aus "Modpack Winter 2026".

- Server: `-javaagent:packwiz-agent.jar=<Pack-URL>` vor `-jar server.jar` (siehe `tools/packwiz-agent/`)
- Distant Horizons ist fest dabei (Vorgabe: bei Matcha immer DH).
- Leistung: C2ME (Server und Einzelspieler), Sodium mit Reese's Sodium Options, Iris, Lithium, Dynamic FPS, BadOptimizations, Mod Menu.
- Distant Horizons SeedGen 0.9.1 ist **nicht** drin: gebaut für DH 3.3.x, mit DH 3.4.0 scheitert ein Mixin (`WorldGeneratorInjectorAccessor`, Feld `worldGeneratorByLevelWrapper` fehlt) und die LOD-Erzeugung am Server hängt in einer Fehlerschleife. DH auf 3.3.4 zurück geht nicht, Iris 1.12.3 schließt `distanthorizons <=3.3.4` aus. Wieder prüfen, wenn SeedGen ein Update für DH 3.4 bekommt.
- Wikis (Wunsch von Lars, entgegen dem Rat des Autors): Hey Wiki (H auf Block/Item/Mob, B = Suche, `/wiki <Seite>`, `/wiki matcha:<Seite>` und `[[matcha:<Seite>]]` im Chat für das Matcha-Wiki). Öffnet im Browser (die In-Game-Anzeige bräuchte MCBrowser, das es für 26.3 nicht gibt). Das Matcha-Wiki trägt `resourcepacks/matcha-wiki-heywiki/` ein (https://matchaflavou.red, Stand 1.12.9, wird nicht mehr gepflegt). H auf Matcha-Items führt ins Minecraft Wiki, weil Matcha-Items technisch Vanilla-Items sind. Wikicraft Spotlight (G) zeigt das Minecraft Wiki im Spiel, braucht MCEF Modern (Chromium, lädt beim ersten Start nach). Beide optional, Vorgabe an, mit Vulkan ungetestet. Effect Insights und Enchantment Insights erklären Effekte und Verzauberungen im Tooltip.
- Vom Matcha-Autor empfohlen und drin: Bundle Upgrade, Continents, Cosy Critters, Better Advancements, Better Clouds, Particle Rain.

## Neue Welt (Vorgaben des Matcha-Autors)

Continents ändert die Weltgenerierung. Es wirkt nur in neu erzeugten Chunks, also braucht das Pack eine neue Welt. Der Seed bleibt `1040777366982567189`.

1. Alte Welt wegsichern (umbenennen), nicht löschen.
2. In `server.properties` vor dem ersten Start:
   - `level-seed=1040777366982567189`
   - in `initial-enabled-packs` nach `vanilla,` den Eintrag `minecart_improvements,` einfügen (experimentelle Minecarts, geht nur beim Erzeugen der Welt)
   - `difficulty=easy` oder `normal`. Der Autor rät: nicht auf Hard, bis das Spiel einen dorthin bringt.
3. Nach dem ersten Start in der Konsole: `gamerule max_minecart_speed 200` (in 26.3 heißt die Regel so, nicht mehr `minecartMaxSpeed`).

Einzelspieler: beim Erstellen der Welt unter "Experimente" die Minecart-Verbesserungen einschalten, danach `/gamerule max_minecart_speed 200`.

Getestet am 2026-12-13 mit einem lokalen Fabric-Server: 144 Mods geladen, `minecart_improvements (feature)` aktiv, Gamerule auf 200.

## Bewusst nicht dabei

Nach den Hinweisen des Matcha-Autors ("Things that will make your experience worse"): keine Mods, die Dörfer oder Strukturen nachrüsten (Dungeons and Taverns komplett raus), kein Unlimited Villager Trades, kein Crafting on a Stick. Seit 2026-12-14 auch kein Friends&Foes (Mob-Vote-Mobs, Illager-Ausbau, Items außerhalb von Matchas Progression; der Autor will Illager eher umbauen) und kein Raid Restorer (macht Raid-Farmen wieder möglich, Matcha ist gegen Farmen). JEI bleibt auf Wunsch von Lars drin.

## Ablauf

```sh
~/go/bin/packwiz modrinth add <slug>   # Mod hinzufügen, danach side prüfen
~/go/bin/packwiz refresh               # nach Änderungen an config/
git commit -am "Was geändert wurde"
git push origin HEAD                   # Forgejo
./push-github.sh                       # öffentliche Kopie für Server und Clients
```
