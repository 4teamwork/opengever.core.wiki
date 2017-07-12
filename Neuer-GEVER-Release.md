Hier eine kurze Checkliste um einen neuen Release zu erstellen

- Packages aus dem [sources.cfg](https://github.com/4teamwork/opengever.core/blob/master/sources.cfg) releasen, soweit möglich. Einträge für veröffentlichte Packages entfernen. (Im Moment brauchen wir `opengever.maintenance` und `collective.js.timeago` immer von Source.)
- Bei Bedarf Changelog in opengever.core zusammenlegen.
- Upgrade-Steps von letztem zu aktuellem Release auf PostgreSQL, Oracle und MySQL testen (insbes. SQL-Schema-Migrationen)
- Neuen Release von [opengever.core](https://github.com/4teamwork/opengever.core) erstellen (auch changelog via longtest testen).
- [Development pinnings](https://github.com/4teamwork/kgs/blob/master/release/opengever/develop) im [KGS](https://github.com/4teamwork/kgs/) für neue Releases anpassen.
- dev.ongeovgever.ch aktualisieren.
- Release neue GEVER Version im KGS (`develop` kopieren, symlink `latest` aktualisieren).
- Bei einem Major-Release sicherstellen, dass der Stable-Branche existiert und dort die KGS version im extends statt dem develop KGS verwenden.
- test.onegovgever.ch mit neuer GEVER-version aktualisieren.
- Test-Konfiguration von [opengever.maintenance](https://github.com/4teamwork/opengever.maintenance) mit neuem Release ergänzen.
- Bei Major-Release neuen Artikel auf [onegov.ch](http://www.onegov.ch/gever/aktuell) erstellen.
- Bei einem Bugfix-Release mit backport Changelog im master aktualisieren.
- Via Slack informieren (auch bei Minor, da nun relevant wegen CL-cleanup).