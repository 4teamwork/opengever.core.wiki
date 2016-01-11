Hier eine kurze Checkliste um einen neuen Release zu erstellen

- Packages aus dem [sources.cfg](https://github.com/4teamwork/opengever.core/blob/master/sources.cfg) releasen, soweit möglich. Einträge für veröffentlichte Packages entfernen. (Im Moment brauchen wir `opengever.maintenance` und `collective.js.timeago` immer von Source.)
- Bei Bedarf Changelog in opengever.core zusammenlegen.
- Bei einem Major-Release sicherstellen, dass alle nötigen Stable-Branches existieren.
- Upgrade-Steps von letztem zu aktuellem Release auf PostgreSQL, Oracle und MySQL testen (insbes. SQL-Schema-Migrationen)
- Neuen Release von [opengever.core](https://github.com/4teamwork/opengever.core) erstellen.
- [Development pinnings](https://github.com/4teamwork/kgs/blob/master/release/opengever/develop) im [KGS](https://github.com/4teamwork/kgs/) für neue Releases anpassen.
- dev.ongeovgever.ch mit [git-deploy](https://github.com/4teamwork/opengever-buildouts#user-content-git-deploy-for-devonegovgeverch-sites) aktualisieren.
- Release neue GEVER Version im KGS (`develop` kopieren, symlink `latest` aktualisieren).
- test.onegovgever.ch mit neuer GEVER-version aktualisieren.
- Test-Konfiguration von [opengever.maintenance](https://github.com/4teamwork/opengever.maintenance) mit neuem Release ergänzen.
- Bei Major-Release neuen Artikel auf [onegov.ch](http://www.onegov.ch/gever/aktuell) erstellen.
- Via Slack informieren.