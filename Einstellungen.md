# Generell

<table>
<tr>
<th style:"width: 20%">Einstellung</th>
<th style:"width: 40%">Funktion</th>
<th style:"width: 20%">Einstellungstyp</th>
<th style:"width: 20%">Standartwert</th>
</tr>
<tr>
<td>Maximiertes Fenster</td>
<td>Entscheidet ob die Anwendung in der kleinen Fensteransicht, oder der maximierten Fensteransicht gestartet wird. </td>
<td>Boolean</td>
<td>Ausgeschaltet</td>
</tr>
<tr>
<td>Log Ausgabeformat</td>
<td>Das Standartausgabeformat des Logs. (Dieser Wert sollten wenn möglich nur über die Logseite verändert werden. Nur im Notfall wird eine Veränderung dieses Wertes in den Einstellungen empfolen!)</td>
<td>String</td>
<td>ALL</td>
</tr>
</table>

# Eingabe

<table>
<tr>
<th style:"width: 20%">Einstellung</th>
<th style:"width: 40%">Funktion</th>
<th style:"width: 20%">Einstellungstyp</th>
<th style:"width: 20%">Standartwert</th>
</tr>
<tr>
<td>Automatischer Import</td>
<td>Sollte diese Einstellung aktiviert sein, wird die zuletzt eingelesende Excel Datei bei Neustart der App automatisch erneut eingelesen.</td>
<td>Boolean</td>
<td>Ausgeschaltet</td>
</tr>
<tr>
<td>Leere die Daten, wenn eine neue Datei importiert wird</td>
<td>Entscheidet ob bei einem Import neuer Daten automatisch die noch geladenen Eingabedaten verworfen werden.</td>
<td>Boolean</td>
<td>Eingeschaltet</td>
</tr>
<tr>
<td>Frage bei Dopplungen nicht nach</td>
<td>Ist diese Einstellung aktiviert, wird sobald ein doppelter Schüler gefunden wird, dieser nach der Einstellung `Erlaube doppelte Schüler beim Importieren` behandelt. Ansonsten wird extra nachgefragt, wie dieser Schüler zu behandeln ist.</td>
<td>Boolean</td>
<td>Ausgeschaltet</td>
</tr>
<tr>
<td>Erlaube doppelte Schüler beim Importieren</td>
<td>Ob es doppelte Schüler beim Importieren von Daten geben darf.</td>
<td>Boolean</td>
<td>Eingeschaltet</td>
</tr>
<tr>
<td>Eingabe Pfad</td>
<td>Der Dateipfad, aus dem die Eingabedatei gelesen werden soll.</td>
<td>String</td>
<td></td>
</tr>
<tr>
<td>Ignorier Kennzeichnung</td>
<td>Diese Kennzeichnung weißt einem Schüler dem Projektkurs zu und sorgt dadurch dafür, dass dieser in der Berechnung zwar aufgeführt aber nicht beachtet wird. Durch ein `|` können hier auch mehrere unterschiedliche Kennzeichnungen verwendet werden. Will man also `@PJK` und `PJK` als Ignorier Kennzeichnung erlauben, muss man hier folgendes Eintragen: `@PJK|PJK`.</td>
<td>String</td>
<td>PJK</td>
</tr>
<tr>
<td>Kurs Kennzeichnung</td>
<td>Die Kennzeichnung die dem Programm signalisiert, dass die Foldende Zeile einen Kurs darstellen soll.</td>
<td>String</td>
<td>Kurs</td>
</tr>
<tr>
<td>Schüler Kennzeichnung</td>
<td>Die Kennzeichnung die dem Programm signalisiert, dass die Foldende Zeile einen Schüler darstellen soll.</td>
<td>String</td>
<td>Schüler</td>
</tr>
<tr>
<td>Kommentar Kennzeichnung</td>
<td>Sollte diese Kennzeichnung zu Beginn einer Zeile stehen, wird die folgende Zeile vom Programm beim Importieren der Daten ignoriert.</td>
<td>String</td>
<td>#</td>
</tr>
<tr>
<td>Kursmaximum</td>
<td>Wie viele Kurse ein Schüler standartmäßig wählen darf.</td>
<td>Integer</td>
<td>3</td>
</tr>
<tr>
<td>Schüler Limit</td>
<td>Wie viele Schüler standartmäßig in einen Kurs dürfen.</td>
<td>Integer</td>
<td>3</td>
</tr>
</table>


__Für weitere Informationen zu den Kennzeichnungen betrachten sie bitte die zur Verfügung gestellte [Beispieleingabedatei](/juhu1705/CaRP/releases/download/v1.0.0/Beispieleingabedatei.CaRP-Assigner.xlsx).__

# Ausgabe

<table>
<tr>
<th style:"width: 20%">Einstellung</th>
<th style:"width: 40%">Funktion</th>
<th style:"width: 20%">Einstellungstyp</th>
<th style:"width: 20%">Standartwert</th>
</tr>
<tr>
<td>Überschriften</td>
<td>Entscheidet ob über den Ausgabetabellen eine Überschrift eingefügt wird. Die Überschriften sind unter `Kurs-Überschrift` und `Schüler-Überschrift` frei wählbar.</td>
<td>Boolean</td>
<td>Eingeschaltet</td>
</tr>
<tr>
<td>Kurze Namen</td>
<td>Entscheidet ob die Vornamen der Schüler in der Kurs-Schüler Tabelle mit dem ersten Buchstaben abgekürzt werden.</td>
<td>Boolean</td>
<td>Ausgeschaltet</td>
</tr>
<tr>
<td>Zunächst der Vorname</td>
<td>Wenn aktiviert werden die Schüler in der Kurs-Schüler Tabelle zunächst mit dem Vornamen und dann mit dem Nachnamen aufgeführt.</td>
<td>Boolean</td>
<td>Ausgeschaltet</td>
</tr>
<tr>
<td>File Typ des Ausgabepfades</td>
<td>Der Dateityp in den Exportiert werden soll. (Dieser Wert sollten wenn möglich nur über die Eingabe/Ausgabe Seite verändert werden. Nur im Notfall wird eine Veränderung dieses Wertes in den Einstellungen empfolen!)</td>
<td>String</td>
<td>.xlsx</td>
</tr>
<tr>
<td>Ausgabeordner</td>
<td>Der Ausgabeordner in den die Daten exportiert werden. (Dieser Wert sollten wenn möglich nur über die Eingabe/Ausgabe Seite verändert werden. Nur im Notfall wird eine Veränderung dieses Wertes in den Einstellungen empfolen!)</td>
<td>String</td>
<td>user_home/.CaRP/</td>
</tr>
<tr>
<td>Kurs-Überschrift</td>
<td>Die Überschrift, die über die Kurs-Schüler Ausgabetabelle gesetzt wird.</td>
<td>String</td>
<td>Lehrerliste</td>
</tr>
<tr>
<td>Schüler-Überschrift</td>
<td>Die Überschrift, die über die Schüler-Kurs Ausgabetabelle gesetzt wird.</td>
<td>String</td>
<td>Schülerliste</td>
</tr>
</table>

# Verteilungsprozess

<table>
<tr>
<th style:"width: 20%">Einstellung</th>
<th style:"width: 40%">Funktion</th>
<th style:"width: 20%">Einstellungstyp</th>
<th style:"width: 20%">Standartwert</th>
</tr>
<tr>
<td>Verwende bessere Güte</td>
<td>Wenn diese Einstellung aktiviert ist, wird die Güte so berechnet, dass jedem Schüler ein Wert entgegengesetzt zu seiner Priorität zugeordnet wird. Dann wird geschaut, wie nah man dem höchsten, erreichbaren Wert kommt. Diese Berechnungsweise ist zwar minimal aufwendiger, stellt die Güte aber sehr anschaulich da. Sollte diese Einstellung deaktiviert sein, wird die Anzahl der Schüler dividiert durch die Summe jeder Priorität hoch dem Ratenindex. (Es ist Empfolen diese Einstellung zu aktivieren)</td>
<td>Boolean</td>
<td>Eingeschaltet</td>
</tr>
<tr>
<td>Anzahl der Berechnungen</td>
<td>Die Anzahl an Berechnungsdürchläufen, zur Verteilung der Schüler.</td>
<td>Integer</td>
<td>100</td>
</tr>
<tr>
<td>Prioritätserhöhung bei nicht zugewiesenden Schülern</td>
<td>Dieser Wert bestimmt, um wie viel die Maximale Priorität erhöht wird, wenn es nichtzugewiesende Schüler gibt. Je höher dieser Wert ist, desto kleiner ist die Güte der Berechnung, wenn es nicht zugewiesende Schüler gibt. Dies hat keinen Einfluss auf die Güte, wenn es keine nicht zugewiesenden Schüler gibt. So lassen sich Kalkulationen mit nicht zugewiesenden Schüler durch Erhöhung dieses Wertes weiter nach hinten sortieren.</td>
<td>Integer</td>
<td>2</td>
</tr>
<tr>
<td>Die Anzahl an neuen Berechnungen pro Berechnungsdurchlauf</td>
<td>Wie oft pro Berechnungsdurchlauf versucht wird mit den Eingabedaten eine neue Verteilung zu erstellen.</td>
<td>Integer</td>
<td>5</td>
</tr>
<tr>
<td>Die Anzahl an Berechnungsverbesserungsversuchen pro Berechnungsdurchlauf</td>
<td>Wie oft pro Berechnungsdurchlauf fertige Berechnungen versucht werden, verbessert zu werden.</td>
<td>Integer</td>
<td>5</td>
</tr>
<tr>
<td>Raten Index</td>
<td>Mit welcher Zahl die Priorität quadriert wird, um die Rate zu erhalten. Diese Einstellung hat nur einen Einfluss auf Kalkulationen, wenn die neue Güteberechnugn deaktiviert ist. (Wird in kommenden Versionen entfernt)</td>
<td>Integer</td>
<td>3</td>
</tr>
</table>