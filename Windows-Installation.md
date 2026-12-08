# Mediathek Studio für Windows installieren

Diese Anleitung ist bewusst einfach gehalten. Du brauchst nichts außer einem Windows-PC mit Internet.

## Was du brauchst

- **Windows 10 oder Windows 11** (64 Bit – das haben praktisch alle PCs der letzten zehn Jahre)
- Etwa **1 GB freien Speicher** für die App und die Bewertungsdaten
- Platz für die Filme: ein Spielfilm braucht etwa 1,5 bis 3 GB

## Schritt 1: Herunterladen

1. Öffne diese Seite: **[Mediathek Studio – Downloads](https://github.com/AndiCologne/mediathek-studio/releases)**
2. Bei der obersten Version, unter **Assets**, auf **MediathekStudio-Setup-….exe** klicken.
3. Die Datei landet in deinem Ordner **Downloads**.

## Schritt 2: Installieren

1. Doppelklick auf **MediathekStudio-Setup-….exe**.
2. Wahrscheinlich erscheint ein blaues Fenster: **„Der Computer wurde durch Windows geschützt“**.
   Keine Sorge – das kommt bei jedem Programm, das Windows noch nicht kennt.
   - Klicke auf **Weitere Informationen**
   - dann auf **Trotzdem ausführen**
3. Im Installationsprogramm einfach immer auf **Weiter** und am Ende auf **Fertigstellen** klicken.

Mediathek Studio startet danach von selbst. Auf dem Desktop liegt jetzt ein Symbol zum Starten.

> Es werden **keine Administratorrechte** gebraucht. Alles Nötige (auch ffmpeg zum Umwandeln) ist schon dabei.

## Schritt 3: Erster Start

Beim ersten Start erscheint ein Willkommensfenster:

1. **Filmliste** – wird automatisch geladen (dauert etwa eine Minute).
2. **Bewertungen** – die App lädt einmalig die IMDb-Bewertungen (etwa 700 MB). Das dauert je nach Internet 5 bis 15 Minuten. Du kannst währenddessen schon stöbern.
3. **Speicherort** – hier landen die Filme. Standard ist dein Ordner **Downloads**. Mit **Ändern …** kannst du auch eine externe Festplatte oder ein Netzlaufwerk wählen.

Dann auf **Los geht’s** klicken.

## So benutzt du die App

- **Links** wählst du aus: Spielfilme, Serien, Neu, Downloads oder einen bestimmten Sender.
- **Oben** kannst du nach einem Titel suchen. Mit **Filter** stellst du zum Beispiel ein, dass nur Filme mit einer IMDb-Bewertung ab 7,5 erscheinen. Den Filter kannst du speichern – er erscheint dann links unter „Meine Filter“.
- **Rechts** siehst du Poster, Bewertung und Beschreibung des gewählten Films.
- **Laden** (oder Doppelklick auf einen Film) lädt den Film herunter und wandelt ihn platzsparend um. Den Fortschritt siehst du links unter **Downloads**.

Fertige Filme liegen im Speicherort in einem eigenen Ordner, zum Beispiel `Der Pate (1972)`, zusammen mit Poster und Infos. Programme wie **Plex**, **Jellyfin** oder **Kodi** erkennen sie dort automatisch.

## Aktualisieren

Für eine neue Version einfach Schritt 1 und 2 wiederholen. Deine Einstellungen und Filter bleiben erhalten.

## Deinstallieren

**Einstellungen → Apps → Installierte Apps → Mediathek Studio → Deinstallieren.** Deine geladenen Filme bleiben dabei erhalten.

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| „Der Computer wurde durch Windows geschützt“ | **Weitere Informationen** → **Trotzdem ausführen** (siehe Schritt 2). |
| Das Virenprogramm meldet sich | Mediathek Studio ist quelloffen und enthält keine Schadsoftware. Im Virenprogramm „Zulassen“ wählen. |
| „Zielordner nicht erreichbar“ | Ist die externe Festplatte bzw. das Netzlaufwerk angeschlossen? Sonst in den Einstellungen (Zahnrad oben rechts) einen anderen Ordner wählen. |
| Die Umwandlung ist sehr langsam | Ältere PCs ohne passende Grafikkarte wandeln mit dem Prozessor um. Das kann so lange dauern wie der Film selbst. In den Einstellungen steht, womit umgewandelt wird. Schneller geht es mit der Einstellung „Original behalten“ (dafür größere Dateien). |
| Filme aus der Schweiz oder Österreich lassen sich nicht laden | Manche Sendungen sind nur in dem jeweiligen Land abrufbar („Verfügbar in“ in den Details). |
| Etwas anderes | Bitte ein [Problem melden](https://github.com/AndiCologne/mediathek-studio/issues) – gern mit einem Foto vom Bildschirm. |
