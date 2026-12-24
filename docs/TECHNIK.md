# Technik

## Aufbau

Ein Node.js-Prozess (Express) liefert Oberfläche und Schnittstelle aus und hört nur auf 127.0.0.1. Daten liegen in SQLite über das in Node.js eingebaute Modul.

| Datei | Aufgabe |
|---|---|
| `server/index.mjs` | Start, Umgebungsvariablen |
| `server/app.mjs` | Schnittstelle, Rollen, Schutz vor fremden Webseiten |
| `server/auth.mjs` | Benutzer, Passwörter, Sitzungen |
| `server/scan.mjs` | Verzeichnislauf, Office-Metadaten, Abgleich mit dem Bestand |
| `server/classify.mjs` | Einstufung und Risikowert |
| `server/windows.mjs` | Windows-Rechte und Anmeldung an Freigaben |
| `server/reports.mjs` | HTML, PDF, CSV |
| `web/src` | Oberfläche (React) |

## Einstufung

1. Vertraulichkeitslabel der Office-Datei, zuerst über die eigene Zuordnung, dann über den Labelnamen
2. Begriffe im Dateinamen
3. Begriffe im nächstliegenden Ordner unterhalb der gescannten Quelle

Verglichen werden ganze Wörter samt Beugung. „Internet“ ist deshalb nicht „intern“. „Nicht öffentlich“ ergibt „Intern“, andere Verneinungen wie „nicht vertraulich“ ergeben keine Einstufung. Manuelle Einstufungen haben immer Vorrang.

## Risikowert

| Stufe | Grundwert |
|---|---|
| Streng vertraulich | 75 |
| Vertraulich | 55 |
| Nicht klassifiziert | 35 |
| Intern | 25 |
| Öffentlich | 5 |

Breite Rechte erhöhen den Wert: Schreibrecht für große Gruppen wie „Jeder“ um 30, für „Benutzer“ um 15, Leserecht um 20 oder 5. Ab 70 gilt das Risiko als hoch.
Ausgewertet werden die eingetragenen Rechte der Datei, nicht die Freigaberechte im Netz und keine verschachtelten Gruppen.

## Sicherheit

- Passwörter mit scrypt, Sitzung als HttpOnly-Cookie mit SameSite=Strict, Ende nach 10 Stunden
- Sperre für fünf Minuten nach fünf Fehlversuchen je Name. Wer den Namen kennt, kann diese Sperre auch absichtlich auslösen.
- Prüfung von Adresse, Herkunft und CSRF-Wert bei jeder Anfrage, strenge Content-Security-Policy
- Verknüpfungen werden beim Scannen nicht verfolgt, Office-Teile nur bis zu festen Größen gelesen
- Kennwörter für Freigaben gehen über die Standardeingabe an Windows und werden nicht gespeichert

Administratoren dürfen jeden Ordner scannen, den das Konto des Dienstes lesen kann. Mit `FILECLASS_ROOTS` lässt sich das eingrenzen. Der Dienst sollte unter einem Konto mit reinen Leserechten laufen.

## Zugriff im Netz

Der Dienst selbst spricht nur HTTP auf dem eigenen Rechner. Für andere Rechner einen Reverse Proxy mit HTTPS davorsetzen und `FILECLASS_PUBLIC_URL` auf dessen Adresse setzen. Der Proxy muss den ursprünglichen Host-Wert weiterreichen. Ein Unterpfad ist möglich, wenn der Proxy ihn vor der Weitergabe entfernt.

## Datenordner

Vorgabe unter Windows ist `%LOCALAPPDATA%\FileClass`, sonst `~/.local/share/FileClass`. Zum Sichern den Dienst beenden und den Ordner kopieren. Zum vollständigen Löschen den Dienst beenden und den Ordner entfernen.

Wenn alle Administratorpasswörter verloren sind, gibt es keine Wiederherstellung über die Oberfläche.

## Umgebungsvariablen

Alle Werte stehen mit Erklärung in [.env.example](../.env.example).

## Tests

`npm test` prüft Regeln, Anmeldung, Rollen, Scan, echte Windows-Rechte und Berichte. Die Tests legen eigene Ordner im Temp-Verzeichnis an und räumen sie wieder ab. Nicht automatisch getestet sind die Anmeldung an echten Netzwerkfreigaben und Azure AI Search.
