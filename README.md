# Klangschale

Ein ruhiger Timer für Meditation und Übung: Zeit am Klöppel einstellen, in bis zu sechs Abschnitte teilen, starten. Eine Klangschale eröffnet die Einheit und beschließt sie zweimal, eine gestrichene Schale schwillt an jedem Abschnittswechsel an und ab. Die Statistik zeigt die Minuten der letzten 10 Tage und den gleitenden Mittelwert über die letzten 100 Tage.

Die App ist eine einzelne Webseite (Progressive Web App). Sie läuft im Browser, lässt sich auf dem Handy wie eine App auf den Startbildschirm legen und funktioniert danach auch ohne Internet.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App: Aussehen, Klänge, Timer, Statistik |
| `manifest.webmanifest` | Name, Symbol und Farben für die Installation auf dem Handy |
| `sw.js` | macht die App offline nutzbar |
| `icons/` | App-Symbole in verschiedenen Größen |

## Erstes Veröffentlichen mit GitHub Pages

1. Bei [github.com](https://github.com) anmelden und oben rechts **+ › New repository** wählen.
2. Als Namen zum Beispiel `klangschale` eingeben, **Public** auswählen und **Create repository** klicken.
3. Auf der leeren Seite des Repositorys **uploading an existing file** anklicken und alle Dateien und den Ordner `icons` hineinziehen. Unten **Commit changes** klicken.
4. Im Repository **Settings › Pages** öffnen. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen, bei **Branch** `main` und `/ (root)`, dann **Save**.
5. Nach ein bis zwei Minuten steht oben auf derselben Seite die Adresse, etwa `https://DEIN-NAME.github.io/klangschale/`.

## Auf dem Handy installieren

- **Android (Chrome):** Adresse öffnen, oben rechts das Drei-Punkte-Menü, dann **App installieren** oder **Zum Startbildschirm hinzufügen**.
- **iPhone (Safari):** Adresse öffnen, unten auf **Teilen**, dann **Zum Home-Bildschirm**.

## Deine Daten

Statistik und Einstellungen werden nur auf deinem Gerät gespeichert, nirgendwo sonst. Die App bewahrt nur die Minuten der letzten 110 Tage auf (100 Tage Verlauf plus 10 Tage Fenster). Gehen die Daten einmal verloren, etwa auf einem neuen Handy, ist die 10-Tage-Summe nach 10 Tagen wieder vollständig.

## Neue Version hochladen

1. Im Repository **Add file › Upload files** wählen, die geänderten Dateien hineinziehen und **Commit changes** klicken. Gleichnamige Dateien werden dabei ersetzt.
2. In `sw.js` die Zahl in `const CACHE = "klangschale-v3";` bei jeder neuen Fassung um eins erhöhen (`v4`, `v5` …). Sonst zeigen installierte Apps noch eine Weile die alte Fassung.
3. In `index.html` ganz unten bei den Einstellungen die Versionsnummer anpassen, damit man sieht, welche Fassung läuft.
