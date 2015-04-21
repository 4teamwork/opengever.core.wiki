Mittels [pgloader.io](http://pgloader.io) kann eine MySQL DB nach PostgreSQL migriert werden.

### Installation auf OS X

Grundsätzlich gemäss [`README.md`](https://github.com/dimitri/pgloader/blob/master/INSTALL.md), ausser dass `pgloader` selbst via Homebrew installiert wird anstatt von source zu kompilieren:

```bash
brew update
brew install sbcl
brew install clozure-cl
brew install freetds --universal --build-from-source
brew tap Caskroom/cask
brew install Caskroom/cask/pgloader
```

Installation testen mit `pgloader --help`

### Erstellen eines `.load` files

Parameter für die Migration können `pgloader` auch als Kommandozeilen-Argumente übergeben werden, es ist aber einfacher ein `.load` file zu erstellen, welches auch eingecheckt werden kann:

`og.load`:

```
load database
     from      mysql://opengever:opengever@localhost/opengever
     into postgresql:///opengever

 WITH include drop, create tables, no truncate,
      create indexes, reset sequences, foreign keys

  SET maintenance_work_mem to '512MB', work_mem to '64MB'

 CAST type datetime to timestamptz
                drop default drop not null using zero-dates-to-null,
      type date drop not null drop default using zero-dates-to-null

 BEFORE LOAD DO
 $$ create schema if not exists opengever; $$;
```

Dies ist eine minimale Konfiguration welche bei ersten Tests gut funktioniert hat. Evtl. müssen wir aber den Typ von bestimmten Columns noch explizit casten, da es keine 1:1 Entsprechung der Datentypen zwischen MySQL und PostgreSQL gibt. Wichtig: Keinen `search_path` angeben, da sonst unsere Tabellen nicht in das `public` Schema migriert werden und SQLAlchemy sie nicht findet (ausser wir setzen dort denselben `search_path` pro connection).

### Durchführen der Migration

- Beide Datenbanken starten, ggf. connection strings im `.load` file anpassen.

```bash
pgloader og.load
```

Sollte einen Output vergleichbar zu diesem ergeben:

```
2015-04-20T21:00:15.019000+02:00 LOG Main logs in '/private/tmp/pgloader/pgloader.log'
2015-04-20T21:00:15.022000+02:00 LOG Data errors in '/private/tmp/pgloader/'
2015-04-20T21:00:15.022000+02:00 LOG Parsing commands from file #P"/Users/lukasgraf/Plone/buildouts/opengever/og-core-pgmigration/og.load"
2015-04-20T21:00:15.624000+02:00 WARNING Postgres warning: table "activities" does not exist, skipping
[...]
2015-04-20T21:00:15.625000+02:00 WARNING Postgres warning: table "watchers" does not exist, skipping
                    table name       read   imported     errors            time
------------------------------  ---------  ---------  ---------  --------------
                   before load          1          1          0          0.011s
               fetch meta data         60         60          0          0.093s
                  create, drop          0         46          0          0.270s
------------------------------  ---------  ---------  ---------  --------------
                    activities          2          2          0          0.074s
                   admin_units          1          1          0          0.035s
                   agendaitems          3          3          0          0.014s
                    committees          3          3          0          0.039s
                   dictstorage          2          2          0          0.027s
            generateddocuments          0          0          0          0.010s
                        groups         41         41          0          0.040s
                  groups_users        105        105          0          0.068s
                      meetings          1          1          0          0.022s
          meeting_participants          0          0          0          0.018s
                       members          3          3          0          0.019s
                   memberships          3          3          0          0.053s
                 notifications          2          2          0          0.037s
                     org_units          1          1          0          0.027s
               proposalhistory         11         11          0          0.068s
                     proposals          3          3          0          0.028s
                     resources          2          2          0          0.019s
             resource_watchers          4          4          0          0.034s
            submitteddocuments          5          5          0          0.070s
                         tasks          2          2          0          0.022s
               task_principals          8          8          0          0.028s
                         users         40         40          0          0.036s
                      watchers          2          2          0          0.054s
        Index Build Completion          0          0          0          0.000s
------------------------------  ---------  ---------  ---------  --------------
                Create Indexes         69         69          0          0.885s
               Reset Sequences          0         14          0          0.025s
                  Primary Keys         22         22          0          0.011s
                  Foreign Keys         30         30          0          0.029s
                      Comments          0          0          0          0.000s
------------------------------  ---------  ---------  ---------  --------------
             Total import time        244        244          0          1.281s
```

Die Zeilen mit `WARNING Postgres warning: table "activities" does not exist, skipping` sind harmlos, diese Tabellen werden erstellt.
