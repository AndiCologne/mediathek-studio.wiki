# Mediathek Studio selbst bauen

Diese Anleitung ist für alle, die noch nie eine App selbst gebaut haben. Du brauchst keine Programmierkenntnisse, nur das Terminal und etwa 30 Minuten (das meiste davon ist Warten auf Downloads).

## Was du brauchst

- Einen Mac mit **macOS 15 (Sequoia) oder neuer**. Apple Silicon (M1 bis M5) ist empfohlen, weil die Umwandlung dort den schnellen Hardware-Encoder nutzt.
- Etwa **15 GB freien Speicher** für Xcode.
- Eine Internetverbindung.

## Schritt 1: Xcode installieren

Xcode ist Apples kostenlose Entwicklungsumgebung. Sie bringt alles mit, was zum Bauen der App nötig ist.

1. Öffne den **App Store** und suche nach **Xcode**.
2. Klicke auf **Laden**. Der Download ist groß und dauert eine Weile.
3. Starte Xcode **einmal**, bestätige die Lizenz und lass die zusätzlichen Komponenten installieren. Danach kannst du Xcode wieder schließen – du musst es nie wieder öffnen.

Prüfen, ob alles geklappt hat (im Terminal, das findest du unter Programme → Dienstprogramme):

```bash
xcodebuild -version
```

Es sollte etwas wie `Xcode 16.x` oder neuer erscheinen.

> **Fehlermeldung „xcode-select: error: tool 'xcodebuild' requires Xcode, but active developer directory '/Library/Developer/CommandLineTools' is a command line tools instance“?**
> Dann nutzt der Mac noch die „Command Line Tools“ statt Xcode. Das passiert oft, wenn die Command Line Tools schon vorher installiert waren. Umstellen mit (fragt nach deinem Passwort):
>
> ```bash
> sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
> sudo xcodebuild -license accept
> sudo xcodebuild -runFirstLaunch
> ```
>
> Danach `xcodebuild -version` erneut prüfen.

## Schritt 2: Homebrew und ffmpeg installieren

[Homebrew](https://brew.sh/de/) ist ein Paketmanager für den Mac. Damit installierst du ffmpeg, das die App zum Umwandeln der Filme braucht.

Falls du Homebrew noch nicht hast, kopiere diese Zeile ins Terminal und folge den Anweisungen:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Am Ende zeigt der Installer zwei Befehle an („Next steps“), die du noch ausführen sollst – bitte nicht überspringen.

Dann ffmpeg installieren:

```bash
brew install ffmpeg
```

## Schritt 3: Den Code herunterladen

Lege den Code zum Beispiel in deinen Dokumente-Ordner:

```bash
cd ~/Documents
git clone https://github.com/AndiCologne/mediathek-studio.git
cd mediathek-studio
```

> **Ohne git?** Auf der [Startseite des Projekts](https://github.com/AndiCologne/mediathek-studio) auf **Code → Download ZIP** klicken, die ZIP-Datei entpacken und im Terminal mit `cd` in den Ordner wechseln.

## Schritt 4 (optional): Schlüssel für Kinoposter

Die App zeigt Original-Kinoposter von [TMDB](https://www.themoviedb.org). Dafür brauchst du einen eigenen, kostenlosen Schlüssel:

1. Konto bei [themoviedb.org](https://www.themoviedb.org/signup) anlegen.
2. Unter **Einstellungen → API** einen Schlüssel beantragen (Art: persönlich, nicht-kommerziell).
3. Den **API-Schlüssel** (die kurze Zeichenfolge, nicht den langen Token) in eine Datei im Projektordner schreiben:

```bash
echo "DEIN_SCHLÜSSEL" > .tmdb-schluessel
```

Ohne Schlüssel funktioniert die App trotzdem. Sie zeigt dann selbst gezeichnete Poster. Du kannst den Schlüssel auch später in den Einstellungen der App eintragen.

## Schritt 5: Die App bauen

```bash
./app_bauen.sh
```

Beim ersten Mal dauert das ein paar Minuten. Am Ende öffnet sich ein Finder-Fenster mit **Mediathek Studio.app** im Ordner `build`.

Ziehe die App in deinen **Programme**-Ordner. Fertig!

> Nur zum Ausprobieren, ohne App zu erzeugen: `./run.sh` baut und startet die App direkt.

## Schritt 6: Erster Start

Beim ersten Start fragt die App nach dem Ordner, in dem die Filme landen sollen (Standard: dein Downloads-Ordner). Außerdem lädt sie einmalig die Filmliste und die IMDb-Bewertungen (etwa 700 MB). Das dauert ein paar Minuten, du kannst aber sofort loslegen.

## Aktualisieren

Wenn es eine neue Version gibt:

```bash
cd ~/Documents/mediathek-studio
git pull
./app_bauen.sh
```

Danach die neue App wieder in den Programme-Ordner ziehen und die alte ersetzen.

## Wenn etwas nicht klappt

| Meldung | Lösung |
|---|---|
| `tool 'xcodebuild' requires Xcode, but active developer directory … is a command line tools instance` | `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`, dann `sudo xcodebuild -license accept` (siehe Schritt 1). |
| `xcrun: error: invalid active developer path` | Xcode ist nicht (fertig) installiert. Schritt 1 wiederholen und Xcode einmal starten. |
| `zsh: permission denied: ./app_bauen.sh` | `chmod +x *.sh` eingeben und erneut versuchen. |
| `command not found: brew` | Die „Next steps“ am Ende der Homebrew-Installation ausführen oder ein neues Terminalfenster öffnen. |
| In der App: „ffmpeg wurde nicht gefunden“ | `brew install ffmpeg` |
| Die App startet nicht, „beschädigt“ oder „nicht verifiziert“ | Rechtsklick auf die App → **Öffnen** → nochmals **Öffnen**. Das ist nur beim ersten Mal nötig. |
| Andere Fehler beim Bauen | Bitte ein [Issue](https://github.com/AndiCologne/mediathek-studio/issues) mit der kompletten Fehlermeldung anlegen. |
