# Gamehub

Startseite für meine Browserspiele: <https://ggynpwrg47-collab.github.io/gamehub/>

Die Seite besteht nur aus `index.html` (`dev.html` leitet dorthin weiter). Sie fragt die öffentlichen Repos über die GitHub-API ab und zeigt jedes passende Spiel als Karte, das neueste zuerst.

## Neues Spiel hinzufügen

Im Repo des Spiels (es muss öffentlich sein):

1. **Pages aktivieren:** Settings → Pages → Branch auswählen → Save.
2. **Topic setzen:** auf der Startseite des Repos das Zahnrad neben „About“ öffnen und unter „Topics“ `game` eintragen.
3. **Vorschaubild (optional):** `preview.png` im Querformat (16:9, z. B. 1280 × 720) neben die `index.html` des Spiels legen. Ohne Bild erscheint eine farbige Fläche mit dem Anfangsbuchstaben.

Unter „About“ kannst du außerdem festlegen:

- **Description:** der Text auf der Karte.
- **Website:** der Link hinter „Spielen“, falls das Spiel nicht unter `https://NAME.github.io/REPO/` liegt.

Der Name auf der Karte entsteht aus dem Repo-Namen: `space-race` wird zu „Space Race“. Für Namen ohne Bindestrich gibt es in `index.html` die Liste `NAMES` (`cameragame` → „Camera Game“).

Die Seite zeigt sofort die zuletzt gespeicherte Liste und fragt bei jedem Öffnen im Hintergrund nach Änderungen. Neue Spiele und geänderte Beschreibungen erscheinen deshalb nach wenigen Sekunden.

## Spiele erst testen

Setze statt `game` das Topic `game-dev`. Das Spiel erscheint dann nur auf der Entwicklerseite: <https://ggynpwrg47-collab.github.io/gamehub/dev.html>

Ist es fertig, entferne `game-dev` und setze `game`. Solange `game-dev` gesetzt ist, bleibt das Spiel von der Startseite weg.

Die Entwicklerseite ist nur nicht verlinkt, nicht geschützt: Wer die Adresse kennt, kann sie und die Testspiele öffnen.

## Lokal testen

```sh
python3 -m http.server 8000
```

Dann <http://localhost:8000> öffnen. Lokal kommt der GitHub-Name aus der Konstante `LOCAL_USER` am Anfang des Skripts in `index.html`.
