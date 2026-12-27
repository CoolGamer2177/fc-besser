# FC BESSER – Version 0.9

Ein lokales 3D-Fußballspiel mit Three.js. Spielfeld, Stadion, Wappen, Trikots, Spieler und Ball werden im Browser aus einfachen 3D-Modellen erzeugt.

## Lokal starten

1. Öffne PowerShell im Projektordner.
2. Starte einen lokalen Webserver mit `py -m http.server 8000`.
3. Öffne `http://localhost:8000` im Browser.
4. Beende den Server später mit `Ctrl+C`.

Three.js und die Vereinsdatei liegen im Projekt. Während des Spiels werden keine Vereinsdaten oder Grafiken aus dem Internet nachgeladen.

## Teams und Spieler

Die Auswahl enthält 1.378 Vereinsnamen aus 80 erfassten Liga-Wettbewerben und 66 Ländern. Die Datenquellen umfassen mehrere Ligen je Land, auch untere Spielklassen. Land, Wettbewerb und Daten-Saison werden in der Auswahl angezeigt. Die deutsche 3. Liga 2026/27 ist mit allen 20 Vereinen enthalten.

Die offenen Spielplan-Daten bilden nicht jede Liga weltweit vollständig ab. Je Wettbewerb wird die jüngste gefundene Saison ab 2024 verwendet. Die 11er-Kader, Spielernamen, Wappen, Trikotfarben und Trikotmuster sind Demo-Daten und keine offiziellen Kader oder Vereinsgrafiken. Die Spielfiguren haben prozedural erzeugte Gesichter, unterschiedliche Größen, Haut- und Haarfarben, Ausrüstung sowie Lauf-, Sprint-, Schuss-, Einwurf- und variable Torjubelanimationen. Es sind stilisierte 3D-Modelle und keine fotorealistischen Abbilder realer Spieler.

Für die deutsche 3. Liga enthält der Ligamodus alle 20 vom DFB bestätigten Vereine der Saison 2026/27. Bei Wettbewerben mit unvollständigen lokalen Daten werden gleiche Wettbewerbsnamen über vorhandene Saisons zusammengefasst und doppelte Vereinsnamen entfernt; solche Tabellen können Saisons mischen.

## Spielmodi und Steuerung

Im Freundschaftsspiel wählst du zwei Vereine. In der Spielerkarriere wählst du zusätzlich einen Feldspieler; Einsätze, Tore, Spielzeit und Erfahrung werden lokal im Browser gespeichert. Im Modus **Liga** wählst du einen Verein und einen Saisonstart: zwei Vorbereitungsspiele vor einer neuen Saison oder Einstieg nach dem simulierten ersten Spieltag. Nach dem Spiel pausierst du mit **Esc** und speicherst es über die Ergebnis-Schaltfläche. Die Tabelle und absolvierten Spieltage bleiben lokal im Browser gespeichert; andere Spiele des Spieltags werden simuliert. **Turniere** bietet DFB-Pokal mit 32 Vereinen, Weltmeisterschaft mit 32 Nationalteams sowie eine 16er-K.-o.-Phase für Europameisterschaft und Champions League. Nicht vom Nutzer gespielte Partien werden simuliert; Ergebnisse bleiben lokal gespeichert. Mit **Q** oder **Tab** wechselst du den gesteuerten Feldspieler. Die fünf KI-Stufen heißen Anfänger, Leicht, Noob, Mittel und Schwer.

- **C** oder **Taktik** öffnet ein pausierbares Gespräch mit dem Trainer.
- Vor dem Anstoß laufen beide Teams ein; die Tribüne zeigt eine Vereins-Choreo und einfache Pyro-Effekte.
- Ein prozedural erzeugter Schiedsrichter folgt dem Spiel.
- Bei einem Tor zeigt eine VAR-Sequenz die Torlinienprüfung, bevor der Treffer bestätigt wird.

- **W A S D** bewegen, **Shift** sprinten
- **Leertaste halten und loslassen**: Schusskraft aufladen und schießen
- **E** passen oder Einwurf
- **G** flacher Steilpass in den Laufweg
- **H** hoher Steilpass
- **F** Skill-Move mit kurzem Antritt (am Handy über die Skill-Taste)
- **Q** oder **Tab** Mitspieler wechseln
- **C** Taktikgespräch
- **R** Spielstand und Spielzeit zurücksetzen
- **Esc** oder die Pausetaste öffnet das Menü

Auf Smartphones und Tablets erscheinen im laufenden Spiel ein virtueller Bewegungsstick sowie Sprint-, Skill-, Pass-, Steilpass-, Hochpass- und Schusstasten. Die mobile Kamera startet in First Person; am PC bleibt die TV-Kamera aktiv. Den Schuss kannst du zum Aufladen gedrückt halten. Die PC-Tastatursteuerung bleibt parallel aktiv. Für die Installation auf dem Startbildschirm muss das Spiel über `http://localhost` oder HTTPS laufen (nicht direkt als `file://` öffnen). Im Browser-Menü „Zum Startbildschirm“ bzw. „App installieren“ wählen. Nach dem ersten Laden hält der Service Worker die Spieloberfläche für Offline-Starts bereit.

In den Einstellungen kannst du Gegnerstärke und Spielgeräusche ändern. Der Spielstand und die Spielzeit stehen oben. Der Computergegner verfolgt den Ball und schießt Richtung Tor.

## Spiel

Beim Dribbling bleibt der Ball im Lauf nah am Fuß und wird beim Sprint weiter nach vorn gelegt. Spieler und Ball werden an Feldgrenzen und Kollisionen gebremst. Mitspieler rücken beim Angriff nach. **E** spielt einen normalen Pass, **G** einen flachen Steilpass in den Laufweg und **H** einen hohen Steilpass. Bei einem Einwurf wird **E** zur Wurfaktion. Ein Tor zählt, wenn der Ball vollständig zwischen den Pfosten und unter der Latte die Linie überquert. Der Spielstand steigt einmal; danach folgen Toranzeige, kurze Wiederholung, Jubel und automatischer Anstoß.

Der Name, die Rückennummer und die Position des gesteuerten Spielers stehen in einer Namensleiste. Wenn der Ball über Seiten- oder Torauslinie geht, startet ein Einwurf, Abstoß oder eine Ecke. Fouls nahe am Tor können einen Elfmeter auslösen; andere Fouls geben einen Freistoß. Heim-Standards werden am gesetzten Ball ausgeführt. Im Stadion sind einfache 3D-Fans sichtbar; kurze eigens geschriebene Rufe werden eingeblendet und bei aktivierten Spielgeräuschen per Sprachsynthese gesprochen.

## Dateien

- `index.html` – Spielfläche und Menü
- `style.css` – Benutzeroberfläche
- `game.js` – Three.js-Szene, Steuerung und Spielregeln
- `clubs.json` – lokale Vereinsauswahl
- `vendor/three.module.js` – lokal gespeicherte Three.js-Bibliothek
- `manifest.webmanifest`, `sw.js`, `app-icon.svg` – PWA-Installation und Offline-Cache
- `work/build-clubs.ps1` – aktualisiert `clubs.json` aus offenen Spielplan-Daten
- `TEAM-DATA.md` – Datenquellen und Abdeckung
