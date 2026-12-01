# Expositions- und Reaktionsmanagement

Eine kleine Web-App, mit der du Übungen zum Expositions- und Reaktionsmanagement planst und abhakst. Die App besteht aus einer einzigen HTML-Datei und läuft komplett im Browser. Es gibt keine Anmeldung und keinen Server.

## Inhalt

1. [Schnellstart](#schnellstart)
2. [Reiter „Übungen“](#reiter-übungen)
3. [Reiter „Farben“](#reiter-farben)
4. [Reiter „Daten“](#reiter-daten)
5. [Wo die Daten liegen](#wo-die-daten-liegen)
6. [Auf dem iPhone wie eine App nutzen](#auf-dem-iphone-wie-eine-app-nutzen)
7. [Häufige Fragen](#häufige-fragen)

## Schnellstart

1. Öffne die App im Browser.
2. Wähle links neben dem Textfeld die Anspannung von 1 bis 10 aus.
3. Schreibe die Übung in das Textfeld und tippe auf **Übung hinzufügen** (oder drücke die Eingabetaste).
4. Setze das Häkchen vor der Übung, sobald du sie erledigt hast.
5. Speichere im Reiter **Daten** ab und zu eine Sicherung.

## Reiter „Übungen“

Die Seite ist in drei abgegrenzte Bereiche gegliedert: oben die Reiter, darunter der Rahmen **Mantras, Regeln und sonstiges** und darunter der Rahmen **Übungen** mit der Eingabe sowie den Listen „noch offen“ und „erledigt“.

### Mantras, Regeln und sonstiges

Über den Übungen steht der Rahmen **Mantras, Regeln und sonstiges**. Schreibe einen Eintrag in das Feld (bis zu 200 Zeichen), zum Beispiel ein Mantra, eine Regel oder einen Merksatz, und tippe auf **Hinzufügen** oder drücke die Eingabetaste. Jeder Eintrag erscheint einzeln als Karte in Anführungszeichen, der neueste oben. Mit ✕ löschst du einen Eintrag ohne Rückfrage. Die Einträge werden wie die Übungen im Browser gespeichert und in der Sicherung mitgesichert. Solange es keine Einträge gibt, steht dort „Noch keine Einträge vorhanden“.

### Neue Übung eintragen

- **Anspannung (Dropdown links):** Wert von 1 bis 10. Die Auswahl „–“ bedeutet: keine Angabe.
- **Textfeld:** Die Übung darf bis zu 200 Zeichen lang sein.
- **Übung hinzufügen:** Fügt die Übung oben in die Liste der offenen Übungen ein. Das Textfeld wird geleert, damit du gleich die nächste eintragen kannst.

### Eine Übungszeile

Offene Übungen stehen in einem Rahmen mit der Beschriftung „noch offen“, erledigte in einem Rahmen mit der Beschriftung „erledigt“. Jede Übung steht in einer einzeiligen Zeile. Von links nach rechts:

| Element | Bedeutung |
| --- | --- |
| Häkchen | Markiert die Übung als erledigt. Nimmst du das Häkchen wieder weg, ist sie wieder offen. |
| Zahl | Anspannung von 1 bis 10. Ein Strich bedeutet: keine Angabe. Die Zahl wird nur angezeigt und lässt sich in der Liste nicht ändern. |
| Text | Die Übung. Auf dem Handy steht der Text in bis zu zwei Zeilen mit kleinerer Schrift, damit die Zeile nicht höher wird. Ist er noch länger, wird er mit „…“ abgekürzt. Tippe auf die Zeile, um den ganzen Text zu lesen. Am Computer steht er in einer Zeile. Hältst du den Mauszeiger darüber, erscheint der volle Text. |
| Datum und Uhrzeit | Bei offenen Übungen: wann sie erstellt wurde. Bei erledigten Übungen: wann sie erledigt wurde. Mit dem Mauszeiger siehst du Erstellungs- und Erledigungszeitpunkt mit Jahr. |
| ↻ | Nur bei erledigten Übungen: „Nochmal üben“. Legt eine neue, offene Kopie der Übung mit gleicher Anspannung an. Die erledigte Übung bleibt erhalten. |
| ✕ | Löscht die Übung. Es gibt keine Rückfrage. |

Die Anspannungszahlen haben standardmäßig alle dieselbe Farbe. Unter „Farben“ kannst du eine eigene Schriftfarbe wählen.

**Übung vergrößern:** Tippe oder klicke auf eine Übung, aber nicht auf das Häkchen oder einen Button. Dann steht der volle Text in einer eigenen Zeile unter der Übung in größerer Schrift. Tippe oder klicke noch einmal auf die Übung, um sie wieder zu verkleinern.

### Erledigte Übungen

- Im Rahmen **erledigt** stehen alle Übungen, die du in den **letzten 14 Tagen** erledigt hast. Die zuletzt erledigte steht oben.
- Ältere erledigte Übungen werden **pro Monat zusammengefasst**, zum Beispiel „Oktober 2026 (12 Übungen)“. Diese Monatszeilen sind zunächst eingeklappt.
- Tippe auf eine Monatszeile, um sie aufzuklappen (▸ wird zu ▾). Tippe erneut, um sie wieder einzuklappen. Welche Monate aufgeklappt sind, merkt sich die App nur, bis du die Seite neu lädst.

## Reiter „Farben“

Hier stellst du die Farben für die ganze App ein. Die Einstellung gilt für alle Übungen gemeinsam, nicht pro Übung.

- **Farbe der Buttons:** Blau, Grün, Lila, Rot, Orange, Rosa oder Grau. Sie gilt auch für die aktive Registerkarte und die Häkchen.
- **Farbe der Aufgaben:** Blau, Grün, Gelb, Orange, Rot, Lila oder Rosa. Die Übungszeilen werden in einem hellen Ton dieser Farbe eingefärbt.
- **Schriftfarbe der Anspannungszahlen:** Betrifft nur die Schrift, nicht den Hintergrund. Alle Zahlen bekommen dieselbe gewählte Farbe.

Mit **Standard** setzt du die jeweilige Farbe auf den ursprünglichen Wert zurück.

Hell und Dunkel richten sich automatisch nach der Einstellung deines Geräts.

## Reiter „Daten“

### Sicherung speichern

Erstellt eine Datei mit dem Namen `erm-sicherung-JJJJ-MM-TT.json`. Sie enthält alle Übungen, deine Mantras und deine Farbeinstellungen und landet im Download-Ordner deines Geräts. Darunter zeigt die App an, wann du zuletzt gesichert hast.

Bewahre die Datei an einem sicheren Ort auf, zum Beispiel in deiner Cloud oder auf einem USB-Stick. Sie ist nicht verschlüsselt.

### Sicherung laden

Liest eine zuvor gespeicherte Sicherungsdatei wieder ein, etwa nach einem Gerätewechsel oder nachdem Browserdaten gelöscht wurden.

- Vor dem Laden fragt die App nach und nennt die Anzahl der Übungen in der Datei.
- Übungen mit gleicher Kennung werden durch die Version aus der Sicherung ersetzt. Alle anderen Übungen auf dem Gerät bleiben erhalten.
- Die Farbeinstellungen aus der Sicherung werden übernommen.
- Mantras aus der Sicherung werden hinzugefügt, vorhandene Mantras bleiben erhalten.
- Dateien, die nicht aus dieser App stammen, werden abgelehnt.

### Speicher auf diesem Gerät

Die App bittet den Browser, die Daten dauerhaft zu behalten, und zeigt an, ob das geklappt hat. Das schützt vor automatischem Aufräumen bei Speichermangel, aber nicht davor, dass du selbst Browserdaten löschst.

## Wo die Daten liegen

Alles, was du eingibst, wird im `localStorage` deines Browsers gespeichert, also nur auf deinem Gerät. Es wird nichts an einen Server gesendet. Weder der Betreiber der Seite noch GitHub sehen deine Einträge.

Daraus folgt:

- Die Daten gelten **pro Browser und pro Gerät**. Am Handy und am Computer hast du getrennte Einträge.
- Die Daten sind **weg**, wenn du Browserdaten löscht („Cookies und Websitedaten“, „Verlauf löschen“).
- Im **privaten Modus** werden sie beim Schließen gelöscht.
- **Safari** kann Daten von Webseiten löschen, die etwa 7 Tage nicht geöffnet wurden. Eine Installation auf dem Home-Bildschirm verhindert das (siehe nächster Abschnitt).
- Die Daten sind **nicht verschlüsselt**. Wer Zugriff auf dein entsperrtes Gerät hat, kann sie im Browser auslesen.

Der wichtigste Schutz ist deshalb eine regelmäßige Sicherung im Reiter **Daten**.

## Auf dem iPhone wie eine App nutzen

1. Öffne die Seite in **Safari**.
2. Tippe auf **Teilen** (Quadrat mit Pfeil).
3. Wähle **Zum Home-Bildschirm**.
4. Öffne die App künftig über das neue Symbol.

Nach dem Hinzufügen kann es sein, dass die App zunächst leer ist, weil sie getrennte Daten von Safari verwendet. Lade in diesem Fall eine vorher gespeicherte Sicherung. Mache die Sicherung also vor dem Hinzufügen.

## Häufige Fragen

**Meine Übungen sind verschwunden.**
Vermutlich wurden Browserdaten gelöscht, oder du nutzt einen anderen Browser, ein anderes Gerät oder den privaten Modus. Lade deine letzte Sicherung im Reiter **Daten**.

**Die Sicherung lässt sich nicht laden.**
Prüfe, ob die Datei aus dieser App stammt (`erm-sicherung-….json`) und nicht verändert wurde.

**Ich finde die gespeicherte Sicherungsdatei nicht.**
Sieh im Download-Ordner deines Geräts nach. Auf dem iPhone findest du sie in der App **Dateien** unter **Downloads**.

**Ich möchte alles zurücksetzen.**
Lösche die Websitedaten dieser Seite in den Browser-Einstellungen. Speichere vorher eine Sicherung, falls du die Daten behalten willst.
