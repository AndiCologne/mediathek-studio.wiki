# Mediathek Studio für macOS installieren

## Was du brauchst

- Einen Mac mit **Apple-Chip (M1, M2, M3, M4 oder M5)**. Welchen Chip dein Mac hat, siehst du unter Apple-Menü → **Über diesen Mac**.
- **macOS 15 (Sequoia) oder neuer**
- Etwa **1 GB freien Speicher** für die App und die Bewertungsdaten

Homebrew, Xcode oder das Terminal brauchst du nicht. ffmpeg ist schon in der App enthalten.

## Schritt 1: Herunterladen

1. Öffne **[Mediathek Studio – Downloads](https://github.com/AndiCologne/mediathek-studio/releases)**.
2. Bei der obersten Version unter **Assets** auf **MediathekStudio-….pkg** klicken.

## Schritt 2: Installieren

Die App ist (noch) nicht bei Apple registriert. Deshalb fragt macOS beim ersten Öffnen einmal nach:

1. Doppelklick auf **MediathekStudio-….pkg** im Ordner Downloads.
2. macOS meldet: **„MediathekStudio-….pkg“ wurde nicht geöffnet**. Auf **Fertig** klicken.
3. Öffne **Systemeinstellungen → Datenschutz & Sicherheit** und scrolle nach unten.
   Dort steht: *„MediathekStudio-….pkg“ wurde blockiert …* – klicke auf **Dennoch öffnen** und bestätige mit deinem Passwort oder Touch ID.
4. Das Installationsprogramm startet. Klicke dich mit **Fortfahren** und **Installieren** durch.

Die App liegt danach im Ordner **Programme** und im Launchpad.

## Schritt 3: Erster Start

Beim ersten Start erscheint ein Willkommensfenster:

1. **Filmliste** – wird automatisch geladen.
2. **Bewertungen** – die App lädt einmalig die IMDb-Bewertungen (etwa 700 MB). Du kannst währenddessen schon stöbern.
3. **Speicherort** – Standard ist dein Ordner **Downloads**. In den Einstellungen (⌘ ,) kannst du eine externe SSD oder ein NAS wählen.

## Aktualisieren

Einfach die neue `.pkg` herunterladen und installieren. Einstellungen und Filter bleiben erhalten.

## Deinstallieren

**Mediathek Studio** aus dem Ordner Programme in den Papierkorb ziehen. Geladene Filme bleiben erhalten.

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| „… wurde nicht geöffnet“ und kein „Dennoch öffnen“ zu sehen | Die Meldung in den Systemeinstellungen erscheint nur etwa eine Stunde lang nach dem Öffnungsversuch. Einfach noch einmal doppelklicken und dann gleich in **Datenschutz & Sicherheit** nachsehen. |
| Mac mit Intel-Prozessor | Wird von diesem Installer nicht unterstützt. Die App lässt sich aber [selbst bauen](https://github.com/AndiCologne/mediathek-studio/wiki/Selbst-kompilieren). |
| Etwas anderes | Bitte ein [Problem melden](https://github.com/AndiCologne/mediathek-studio/issues). |
