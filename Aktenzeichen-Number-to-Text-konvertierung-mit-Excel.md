# Im Excel konvertieren (empfohlen)

## Blattschutz aufheben
Die Option ist nur verfügbar, wenn das Sheet unprotected ist:

`Extras` -> `Schutz` -> `Blattschutz aufheben`

`Tools` -> `Protection` -> `Unprotect Sheet`

## Daten konvertieren
Zellen mit Aktenzeichen selektieren -> `Daten -> Text in Spalten...` -> `Weiter >` -> `Weiter >` -> Datenformat der Spalten: ​*Text*​ -> `Fertigstellen`

Zellen mit Aktenzeichen selektieren -> `Data -> Text to Columns...` -> `Next >` -> `Next >` -> Column data format: ​*Text*​ -> `Finish`


# Mit Makro konvertieren (backup-option)

ACHTUNG: Excel konvertiert gewisse Ordnungspositionen z.T. "heimlich" als Zahlen. Die Ordnungspositionen (Spalte A) müssen jedoch zwingend als Text abgespeichert werden. Siehe hierzu http://stackoverflow.com/questions/8181749/adding-appostrophe-in-every-field-in-particular-column-for-excel : In Excel in den VB-Modus wechseln (Entwicklertools aktivieren!) und im "Direktfenster" (Immediate Window) folgendes eingeben:

```for each v in range("A6:A1000") : v.value = "'" & v.value : next```