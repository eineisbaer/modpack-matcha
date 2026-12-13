# Winter 2026 Matcha (packwiz)

Minecraft 26.4, Fabric 0.20.1. Um [Matcha Flavoured](https://modrinth.com/mod/matcha-flavoured) herum gebaut, dazu die Mods aus "Modpack Winter 2026", die es schon für 26.4 gibt.

- Server: `-javaagent:packwiz-agent.jar=<Pack-URL>` vor `-jar server.jar` (siehe `tools/packwiz-agent/`)
- Distant Horizons ist optional und standardmäßig aus.

## Ablauf

```sh
~/go/bin/packwiz modrinth add <slug>   # Mod hinzufügen, danach side prüfen
~/go/bin/packwiz refresh               # nach Änderungen an config/
git commit -am "Was geändert wurde"
git push origin HEAD                   # Forgejo
./push-github.sh                       # öffentliche Kopie für Server und Clients
```
