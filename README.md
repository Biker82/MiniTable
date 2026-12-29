# MiniTable

Schlanke Tabellenkalkulation auf Deutsch für Smartphone und PC. Die ganze App steckt in einer einzigen Datei, `index.html`, ohne Installation und ohne Build-Schritt.

## Starten

`index.html` herunterladen und im Browser öffnen.

## Funktionen

- Zahlen, Texte und Formeln in deutscher Schreibweise, zum Beispiel `=SUMME(A1:A5)` oder `=WENN(A1>10;"viel";"wenig")`
- 27 Funktionen, in der App unter „Formeln nachschlagen“ aufgelistet
- Formate für Euro, Prozent, Datum und zwei Nachkommastellen
- Mehrere Tabellen, Rückgängig und Wiederholen, Zeilen und Spalten einfügen oder löschen
- Öffnet ODS, XLSX, XLS (ab Excel 97) und CSV
- Speichert als ODS, XLSX und CSV
- Helles und dunkles Farbschema

Eine Tabelle hat höchstens 300 Zeilen und 26 Spalten (A bis Z).

## Wo die Daten liegen

Als eigenständige Datei speichert MiniTable die Tabellen nur im Browser (`localStorage`) auf dem jeweiligen Gerät. Als Claude-Artefakt gleicht die App sie zusätzlich mit dem Claude-Konto ab. Die Schriften Inter und Outfit sind in `index.html` eingebettet, es wird nichts von Google geladen. Sie enthalten lateinische Zeichen, für andere Schriften wie Griechisch oder Kyrillisch erscheint eine Systemschrift.

## Aufbau von `index.html`

| Teil | Aufgabe |
| --- | --- |
| `SocialCalc` | Rechenkern: Formeln zerlegen und auswerten |
| `Calc` | Deutsche Schreibweise, Zahlenformate, Neuberechnung |
| `Files` | ODS, XLSX und XLS lesen, ODS und XLSX schreiben |
| Oberfläche | Raster, Eingabe, Menü, Speicherung |

## Herkunft und Lizenz

© 2026 Biker82 für die eigenen Änderungen und neuen Teile von MiniTable: Oberfläche, deutsche Formelschreibweise, Speicherung und Dateiformate.

Der Rechenkern ist eine geänderte und stark gekürzte Fassung von Teilen aus [SocialCalc](https://github.com/audreyt/socialcalc) 2.3.0, das auch [EtherCalc](https://github.com/audreyt/ethercalc) verwendet. © Socialtext, Inc. und Software Garden, Inc. Die vollständigen Hinweise und die Liste der Änderungen stehen am Anfang von `index.html`.

Lizenz: [Artistic License 2.0](LICENSE), ohne Gewährleistung.

Die eingebetteten Schriften [Inter](https://github.com/rsms/inter) und [Outfit](https://github.com/Outfitio/Outfit-Fonts) stehen unter der [SIL Open Font License 1.1](OFL.txt).
