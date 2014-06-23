Folgendes Macro erzwingt den Datentyp `Text` für Referenznummern.

Excel hat den Bug, dass das Anpassen des Datentyps auf einer Zelle nicht gespeichert wird. Die Zelle muss erst bearbeitet werden, damit sie korrekt gespeichert wird.

Dieses Makro fügt bei Zellen ein `'` vor die Nummer. Dies ist eine Anweisung an Excel, die Zelle als Text zu interpretieren und wird nicht angezeigt.

Das Script startet bei Zelle `7`. Dies ist die erste Position für Referenznummern. Der Endpunkt ist auf `100` gesetzt und muss entsprechend angepasst werden.
```
Sub TextCells()
'
' TextCells Macro
'
Dim i As Integer
Dim j As Integer

For i = 7 To 100
    If Cells(i, 1).Value <> "" Then
        Cells(i, 1).Value = "'" & Cells(i, 1).Value
    End If
Next i
'
End Sub
```