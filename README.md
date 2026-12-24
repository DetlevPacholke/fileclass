# FileClass

FileClass erfasst vorhandene Dateibestände, stuft sie nach festen Regeln in Vertraulichkeitsstufen ein und zeigt, welche Dateien zu breite Windows-Rechte haben.
Es läuft auf dem eigenen Rechner oder Server und wird im Browser bedient.

*English summary below.*

![Bestand mit Klassifizierung, Rechten und Risiko](docs/bilder/bestand.jpg)

*Alle Dateien im Bild sind frei erfunden.*

## Was es kann

- **Scannen:** lokale Ordner, Netzwerkfreigaben und synchronisierte Cloud-Ordner
- **Einstufen:** Öffentlich, Intern, Vertraulich, Streng vertraulich. Grundlage sind Vertraulichkeitslabel aus Office-Dateien, dann Begriffe im Datei- und Ordnernamen. Die Begriffe sind einstellbar.
- **Rechte prüfen:** erkennt Zugriff für „Jeder“, „Authentifizierte Benutzer“, „Benutzer“ und ähnliche Gruppen und erhöht damit den Risikowert
- **Nachvollziehen:** Verlauf aller Änderungen, manuelle Einstufungen bleiben bei neuen Scans erhalten
- **Berichten:** HTML, PDF und CSV mit den gesetzten Filtern
- **Absichern:** Anmeldung mit den Rollen Leser, Prüfer und Administrator, Protokoll der Verwaltungsschritte

FileClass bewertet **keine Dateiinhalte**. Eine Gehaltsliste mit unauffälligem Namen bleibt „Nicht klassifiziert“. Die Schwesterversion FileClassAI ergänzt dafür eine KI-Einschätzung.

## Starten

Voraussetzung ist [Node.js](https://nodejs.org) ab Version 22.13.

Unter Windows genügt ein Doppelklick auf `start.bat`. Sonst:

```powershell
npm ci --ignore-scripts
npm run build
npm start
```

Danach <http://127.0.0.1:8790> öffnen und mit dem angezeigten Einrichtungscode den ersten Administrator anlegen.

Zum Ausprobieren erzeugt dieser Befehl einen erfundenen Bestand:

```powershell
npm run beispiel -- C:\Beispielbestand
```

Nach einem Update die ersten beiden Befehle erneut ausführen.

## Gut zu wissen

- Der Dienst sieht nur, was das Windows-Konto sieht, unter dem er läuft. Rechte sind nur unter Windows auswertbar.
- Vertraulichkeitslabel werden aus DOCX, XLSX, XLSM und PPTX gelesen. Verschlüsselte Dateien liefern keine Metadaten.
- Der Risikowert ist eine Sortierhilfe, keine Risikoanalyse.
- Die Einstufung steht nur in FileClass. Die Dateien selbst werden nie verändert.
- Der Dienst ist nur auf dem eigenen Rechner erreichbar. Für den Zugriff im Netz gehört ein Reverse Proxy mit HTTPS davor, siehe [docs/TECHNIK.md](docs/TECHNIK.md).

Welche Daten wo liegen, steht in [docs/DATENSCHUTZ.md](docs/DATENSCHUTZ.md).

## English summary

FileClass inventories existing file shares, classifies files by configurable name rules and Microsoft sensitivity labels, and highlights overly broad Windows permissions.
It runs locally, stores its data in SQLite, requires sign-in, and exports HTML, PDF and CSV reports. It does not read file contents for classification. The user interface is in German.

## Lizenz

Apache License 2.0, Copyright 2026 Detlev Pacholke. Siehe [LICENSE](LICENSE) und [NOTICE](NOTICE).
Das Projekt entstand mit Unterstützung von KI-Werkzeugen.
