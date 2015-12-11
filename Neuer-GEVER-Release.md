Hier eine kurze Checkliste um einen neuen Release zu erstellen

- Packages aus dem [sources.cfg](https://github.com/4teamwork/opengever.core/blob/master/sources.cfg) releasen, soweit möglich. Einträge für veröffentlichte Packages entfernen. (Im Moment brauchen wir `opengever.maintenance` und `collective.js.timeago` immer von Source.)
- Bei Bedarf Changelog in opengever.core zusammenlegen.
- Neuen Release von [opengever.core](https://github.com/4teamwork/opengever.core) erstellen.
- [Development pinnings](https://github.com/4teamwork/kgs/blob/master/release/opengever/develop) im [KGS](https://github.com/4teamwork/kgs/) für neue Releases anpassen.
- dev.ongeovgever.ch mit [git-deploy](https://github.com/4teamwork/opengever-buildouts#user-content-git-deploy-for-devonegovgeverch-sites) aktualisieren.