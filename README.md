# Winter 2026 Matcha (packwiz)

Minecraft 26.3, Fabric 0.20.1. Um [Matcha Flavoured](https://modrinth.com/mod/matcha-flavoured) herum gebaut, Grundlage ist die Instanz "26.3" von Lars (34 Mods), dazu Extras aus "Modpack Winter 2026".

- Server: `-javaagent:packwiz-agent.jar=<Pack-URL>` vor `-jar server.jar` (siehe `tools/packwiz-agent/`)
- Distant Horizons ist fest dabei (Vorgabe: bei Matcha immer DH).

## Ablauf

```sh
~/go/bin/packwiz modrinth add <slug>   # Mod hinzufügen, danach side prüfen
~/go/bin/packwiz refresh               # nach Änderungen an config/
git commit -am "Was geändert wurde"
git push origin HEAD                   # Forgejo
./push-github.sh                       # öffentliche Kopie für Server und Clients
```
