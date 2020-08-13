# Erklärvideo

[Erklärvideo](/juhu1705/CaRP/releases/download/v1.0.0/Tutorial.CaRP-Assigner.final.mp4)
_Dieses Video ist für die Version 1.0.0 des CaRP - Assigners erstellt worden. Für neuere Versionen benutzen sie bitte das schriftliche Tutorial._

# Bedienungshandbuch des CaRP-Assigners

## Daten importieren

Das importieren von Daten ist über Tabellen in den Formaten ".xls" (Excel 97-2003-Arbeitsmappe), ".xlsx" (Excel-Arbeitsmappe) und ".csv" (Trennzeichen getrennt) möglich.

### Eingabedatei erstellen

Diese Tabellen werden Zeilenweise von dem Programm ausgewehrtet. Dabei gibt entweder die Tabellenbenennung, oder die erste Spalte an, ob die Spalte als Schüler oder als Lehrer zu interpretieren ist.

__Wichtig: Wird die Tabellenbennenung benutzt, so muss direkt in der ersten Spalte mit den Werten nach nachfolgender Reinfolge begonnen werden.__

Schüler:
Wird zunächst die [Schüler Kennzeichnung](https://github.com/juhu1705/CaRP/wiki/Einstellungen) genutzt werden die folgenden Werte als Schüler eingelesen. Dabei gilt folgende Reinfolge:


Zeile 1: Kennzeichnung

Zeile 2: Nachname

Zeile 3: Vorname

für alle folgenden Zeilen gilt folgendes:

Zeile 4: Wunschfach

Zeile 5: Wunschlehrer


__Wichtig: Hier werden immer zwei Zeilen als eine Wunsch-Lehrer-Fachkombination gelesen. Es können beliebig viele Wunsch-Lehrer-Fachkombination angegeben werden. Zur Verteilung werden jedoch nur die hinterlegten Wunsch-Lehrer-Fachkombinationen genutzt, die von der Priorität erlaubt sind. Die Kombinationen werden Prioritätsaufsteigend eingelesen.__

_Die maximal erlaubte Priorität können sie unter den Eingabeeinstellungen als Kursmaximum benannt finden und verändern._

Wird zunächst die [Lehrer Kennzeichnung](https://github.com/juhu1705/CaRP/wiki/Einstellungen) genutzt werden die folgenden Werte als Lehrer eingelesen. Dabei gilt folgende Reinfolge:


Zeile 1: Fach

Zeile 2: Lehrer

Zeile 3: Individuelle maximale Anzahl an Schülern für diesen Kurs.


_Hinweis: Jeder Kurs der beim Einlesen der Schüler als Kurs eines Schülers angegeben wird, wird auch automatisch erstellt. Dabei entspricht die maximale Anzahl an Schülern für diesen Kurs dann der in den Einstellungen angegebenen maximalen Anzahl an Schülern. Es empfielt sich daher nur Kurse mit abweichender gewünschter maximaler Schüleranzahl auf diese weise anzugeben._

__Information: Eine Beispieleingabedatei mit weiteren Erklärungen finden sie hier: [Beispieleingabedatei](https://github.com/juhu1705/CaRP/releases/download/v1.0.1/Beispieleingabedatei.CaRP-Assigner.xlsx)__

### Eingabedatei einlesen

Das einlesen einer Eingabedatei ist sehr einfach. Im Fenster Eingabe finden sie oben einen "Suche" Knopf. Betätigen Sie diesen und wählen Sie in ihrem Explorer die einzulesende Datei einfach aus. Alternativ können Sie diese Datei auch über das weiße Textfelt rechts von dem "Suche" Knopf ziehen. Nach auswählen der einzulesenden Datei wird diese sofort automatisch geladen und ihnen in den nach Schülern und Kursen aufgeteilten Tabellen darunter angezeigt.

Sollten Sie vorher bereits eine Eingabedatei eingelesen haben so können sie diese Daten über den Knopf "Leere Daten" löschen. Bitte beachten Sie hierbei, dass sie dann auch vor dem Start einer Berechnung die vorher berechneten Daten löschen müssen!

## Eine Verteilung berechnen

Um den Verteilungsprozess zu starten sind nur wenige Schritte notwendig. Im Fenster "Verteilung" finden sie unten links einen Knopf mit der Aufschrift "Berechne Verteilung". Drücken sie diesen und warten sie bis die Prozessleiste unten rechts vollständig durchgelaufen ist. Dies kann je nach Einstellungen einen Moment dauern. Nun wird ihnen im gleichen Fenster die beste Verteilung angezeigt. Sie können sich nun noch zwischen den fünf besten Verteilungen über die Knöpfe "Nächste" und "Vorherige" wechseln.

Über den Knopf "Leere Berechnung" können alle Verteilungen aus dem Programm gelöscht werden.

## Das Exportieren der Verteilung

Die Verteilung kann in die oben bereits angegebenen Tabellenformate ".xls", ".xlsx" und ".csv" exportiert werden. Dabei werden die unter [Einstellungen](https://github.com/juhu1705/CaRP/wiki/Einstellungen) erklärten formatierungen bei der Ausgabe beachtet.

Zunächst muss ein Ausgabepfad ausgewählt werden, in den die Datei exportiert wird. Betätigen Sie den Knopf "Suche" im Verteilungsfenster. Wählen sie dann den gewünschten Ausgabepfad aus. Dannach müssen Sie noch das gewünschte Dateiformat auswählen. Dies finden Sie in der gleichen Spalte ganz rechts. Wenn Sie ihren Ordner und ein Ausgabeformat ausgewählt haben, können Sie über den Knopf "Exportiere Verteilung" die Verteilung exportieren lassen.

In dem Ordner finden Sie nun die Datei mit Zeitstempel im gewünschten Format, eine Logdatei und eine ".carp" Datei, die Sie mit dem CaRP - Assigner jederzeit wieder öffnen können.


## Das Bearbeiten von Daten

Es ist auch möglich Daten im Programm selber zu verändern. Gehen sie in die Tabelle in der sie Änderungen vornemen wollen und wählen sie den zu ändernden Eintrag aus. Durch einen rechtsklick werden ihnen die möglichen Funktionen angezeigt. Alternativ finden sie diese im oberen Menu unter Bearbeiten. Füllen sie die Felder in der erscheinenden Oberfläche aus und drücken sie auf "Speichern". Die veränderten Daten werden in der aufgerufenden Liste nun angezeigt.

_Hinweis: Sollten die veränderten Daten nicht richtig angezeigt werden, lassen sie die Liste neu sortieren in dem sie auf eine der Tabellenüberschriften klicken._

__Wichtig: Die Daten werden immer nur in der Tabelle verändert, in der sie die Veränderung vornehmen!__