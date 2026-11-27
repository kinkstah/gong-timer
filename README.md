# Klangschale

Ein ruhiger Timer für Meditation und Übung: Zeit am Klöppel einstellen, in bis zu sechs Abschnitte teilen, starten. Eine Klangschale eröffnet und beschließt die Einheit, eine gestrichene Schale schwillt an jedem Abschnittswechsel an und ab. Die Minuten werden pro Monat gesammelt und als Jahresdiagramm angezeigt.

Die App ist eine einzelne Webseite (Progressive Web App). Sie läuft im Browser, lässt sich auf dem Handy wie eine App auf den Startbildschirm legen und funktioniert danach auch ohne Internet.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App: Aussehen, Klänge, Timer, Statistik |
| `manifest.webmanifest` | Name, Symbol und Farben für die Installation auf dem Handy |
| `sw.js` | macht die App offline nutzbar |
| `icons/` | App-Symbole in verschiedenen Größen |

## Veröffentlichen mit GitHub Pages

1. Bei [github.com](https://github.com) anmelden und oben rechts **+ › New repository** wählen.
2. Als Namen zum Beispiel `klangschale` eingeben, **Public** auswählen und **Create repository** klicken.
3. Auf der leeren Seite des Repositorys **uploading an existing file** anklicken und alle Dateien und den Ordner `icons` hineinziehen. Unten **Commit changes** klicken.
4. Im Repository **Settings › Pages** öffnen. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen, bei **Branch** `main` und `/ (root)`, dann **Save**.
5. Nach ein bis zwei Minuten steht oben auf derselben Seite die Adresse, etwa `https://DEIN-NAME.github.io/klangschale/`.

## Auf dem Handy installieren

- **Android (Chrome):** Adresse öffnen, oben rechts das Drei-Punkte-Menü, dann **App installieren** oder **Zum Startbildschirm hinzufügen**.
- **iPhone (Safari):** Adresse öffnen, unten auf **Teilen**, dann **Zum Home-Bildschirm**.

## Deine Daten

Statistik und Einstellungen werden nur auf deinem Gerät gespeichert, nicht auf GitHub und nirgendwo sonst. Löscht man die Website-Daten im Browser oder wechselt das Handy, sind sie weg. Unter **Einstellungen › Daten** lässt sich deshalb eine Sicherung als Datei speichern und später wieder laden. Beim Laden werden die Daten zusammengeführt: Pro Monat gilt jeweils der Stand mit den meisten Minuten.

## Neue Version hochladen

1. Geänderte Dateien im Repository über **Add file › Upload files** ersetzen.
2. In `sw.js` die Zahl in `const CACHE = "klangschale-v1";` um eins erhöhen (`v2`, `v3` …). Sonst zeigen installierte Apps noch eine Weile die alte Fassung.
3. In `index.html` ganz unten bei den Einstellungen die Versionsnummer anpassen, damit man sieht, welche Fassung läuft.
