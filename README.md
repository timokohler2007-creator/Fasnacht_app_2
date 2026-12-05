# Kohlers Kostüme

Kostüm-Sammlung zum Durchstöbern und Ausleihen: Galerie, Entdecken (Swipen), Ideen und Merkliste per WhatsApp.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues, öffentliches Repository anlegen, z. B. `kostueme`.
2. Den ganzen Inhalt dieses Ordners hochladen: `index.html`, `README.md` und die Ordner `data`, `img`, `th`.
   - Am einfachsten mit **GitHub Desktop**: Repository klonen, die Dateien in den Ordner kopieren, «Commit» und «Push».
   - Im Browser («Add file → Upload files») gehen höchstens 100 Dateien auf einmal. `img` und `th` haben je 149 Fotos, du müsstest also in mehreren Portionen hochladen und dabei die Ordner beibehalten.
3. Im Repository: **Settings → Pages** → Source «Deploy from a branch», Branch `main`, Ordner `/ (root)` → **Save**.
4. Nach ein bis zwei Minuten läuft die Seite unter `https://<dein-name>.github.io/kostueme/`.

`index.html` per Doppelklick zu öffnen funktioniert nicht, weil der Browser dann `data/fundus.json` nicht laden darf. Zum lokalen Testen im Ordner `python -m http.server` starten und `http://localhost:8000` öffnen.

## Was gespeichert wird

GitHub Pages zeigt nur feste Dateien. Die Merkliste, der Name und die Kachelgrösse bleiben im Browser des jeweiligen Geräts gespeichert. Für andere Besucher wird nichts gespeichert.

## Daten ändern

Alle Teile stehen in `data/fundus.json`. Du kannst die Datei direkt auf GitHub bearbeiten, oder du bearbeitest in der Claude-Version unter «Verwalten» und kopierst dort mit «Alle Daten als JSON kopieren» den ganzen Inhalt in diese Datei. Neue Fotos aus der Claude-Version liegen bei Claude und erscheinen auf GitHub nicht.
