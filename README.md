# Der Förster 2027

Partyspiel-App für den Herrenabend vom 1. Januar 2027 bei Greg.

## Inhalt dieses Ordners

- `index.html`: die ganze App
- Alle Töne (Computerstimme, Schnapp, Lachen, Zahn-Geräusche) sind direkt in `index.html` eingebaut.
- `aufnahmen.json` (später, optional): deine eigenen Aufnahmen, fest eingebaut

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `foerster`, Sichtbarkeit «Public».
2. «Add file» → «Upload files» und den **Inhalt** dieses Ordners hochladen: `index.html` und `README.md`. Mit «Commit changes» bestätigen.
3. Im Repository auf «Settings» → «Pages» gehen. Bei «Source» die Option «Deploy from a branch» wählen, als Branch `main` und den Ordner `/ (root)`, dann «Save».
4. Nach ein bis zwei Minuten läuft die App unter `https://DEIN-NAME.github.io/foerster/`.
5. Die App öffnen, als Master einloggen (Passwort `Förster2027`) und unter Einstellungen → «Link zur App» genau diese Adresse eintragen.

## Eigene Stimme aufnehmen

1. Die veröffentlichte App öffnen, am besten auf dem iPad, das am Abend auf dem Tisch liegt.
2. Als Master einloggen, Einstellungen → «Aufnahme-Modus öffnen».
3. Bei jedem Text «Aufnehmen» tippen, sprechen und «Stopp» tippen. Beim ersten Mal das Mikrofon erlauben.
4. Unter Einstellungen die Verfremdung wählen (Leicht, Mittel oder Stark) und als Stimme «Meine Aufnahmen».

Die Aufnahmen bleiben in diesem Browser gespeichert. Damit sie auf jedem Gerät klingen:

5. Im Aufnahme-Modus «Alle Aufnahmen exportieren» tippen. Das lädt `aufnahmen.json` herunter.
6. Diese Datei im GitHub-Repository neben `index.html` hochladen. Die App erkennt sie automatisch und zeigt die Texte als «eingebaut».

Fehlt ein Text, spricht automatisch die Computerstimme.

## Gut zu wissen

- Auf GitHub läuft die App **ohne gemeinsamen Speicher**: Das Master-iPad funktioniert vollständig, die Handys sehen aber den Spielstand des iPads nicht. Für den Abgleich zwischen iPad und Handys bräuchte es eine Datenbank, zum Beispiel Firebase.
- Das Master-Passwort und die Codes sind ein Partyschloss, kein echter Schutz.
