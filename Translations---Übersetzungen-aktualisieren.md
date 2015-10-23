# Allgemein
Für die Aktualisierung der GEVER Übersetzungen verwenden wir [ftw.recipe.translations](https://github.com/4teamwork/ftw.recipe.translations).

Die Übersetzungen sind in diesem [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1e2N6aMaR2ZxMsQZuNI5qGRnqxziMv-xXeblZF0OjPkA/edit#gid=0) hinterlegt.

## Aktualisieren
Buildout auschecken (im Branch `translations-buildout` abgelegt) und ausführen
```
git clone git@github.com:4teamwork/opengever.core.git
git checkout translations-buildout
python2.7 bootstrap
bin/buildout
```

*.pot und *.po files aktualisieren
```
bin/masstranslate sync
```
Die Übersetzungsfiles vom `opengever.core` package müssen manuell aktualisiert werden.
```
cd src/opengever.core
git checkout -b 'translation_update'
bin/i18n-build
```

Anschliessend kann der Upload ins Google Spreadsheet durchgeführt werden
```
bin/masstranslate upload de fr
```







