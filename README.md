# (Halb-)Automatischer T-Pak Ausfüller

Dies ist ein Programm zum einfacheren Ausfüllen von T-Pak. Deine Garmin Aktivitäten werden heruntergeladen und automatisch auf T-Pak geladen. Insbesondere Intensitätsbereiche werden direkt aus den bei Garmin gespeicherten Bereichen übertragen.

Lücken im vorherigen T-Pak eintragen können nun mit dem manuellen Eingeben von Start- und Enddatum behoben werden!

## Anforderungen

- Laptop oder PC nötig
- Aktivitäten müssen mit Garmin aufgenommen sein

## Initialisation

Clone das GitHub Repository und lade die notwendigen Bibliotheken herunter.

```bash
pip install -r requirements.txt
```

Benenne die Datei `User_Sensible_Information_TEMPLATE.ini` zu `User_Sensible_Information.ini` um. Öffne sie in einem Text-Editor und gebe deine Daten ein. Ändere nichts an der Struktur der Datei! Speichere die Datei danach.

## Ausführen

```bash
python web_app.py [OPTIONS]
```

| Argument             | Beschreibung                    | Format       | Standardwert                  |
|----------------------|---------------------------------|--------------|-------------------------------|
| `-d`, `--start-date` | Startdatum                      | `YYYY-MM-DD` | Tag des letzten T-Pak Eintrag |
| `-e`, `--end-date`   | Enddatum                        | `YYYY-MM-DD` | Heute                         |
| `-h`, `--help`       | Zeigt die verfügbaren Argumente |              |                               |

Das Start- und Enddatum sind optional. Ansonsten werden Standardwerte verwendet. Die Applikation braucht einige Zeit, und je mehr Aktivitäten, desto länger.

## Eintragen

Das Eintragen von Aktivitäten sollte relativ selbsterklärend sein. Das Programm lädt nur Aktivitäten, die nach dem Datum der letzten im T-Pak eingetragenen Aktivität herunter.

- Mit dem Button `Alle Aktivitäten anzeigen` können alle Aktivitätstypen angezeigt werden, nicht nur vorgeschlagene.
- Mit dem `Streching`-Button werden 5 Minuten Stretching **hinzugefügt**.
- Wird der `M(anuell)`-Button angewählt, wird die Aktivität **nicht** hochgeladen. Die Aktivität kann somit manuell auf T-Pak hochgeladen werden.
- Mit dem `Alle hochladen`-Button werden alle Aktivitäten hochgeladen (ausser solche mit `M`-Button). Konnten nicht alle hochgeladen werden, sollte der Anmeldescreen erneut erscheinen.

Bei allen Aktivitäten, bei denen `OL Wettkampf` ausgewählt wurde, sucht das Programm nach Resultaten auf der `o-l.ch` Website. 

## Bugs/Probleme/FAQ

- Das User-Interface wurde für Laptops/PCs entwickelt und könnte nicht auf kleineren Bildschirmen schlecht sein.
- Es wurde absichtlich kein Kommentarfeld oder weitere Felder hinzugefügt, die manuell übertragen werden müssen. Wenn nötig, bitte den `M`-Button klicken und die Aktivität manuell auf T-Pak hochladen.

Bugs bitte via github Issue melden.

