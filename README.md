# Teilprüfung Git/GitHub

## a) Git-Repository erstellen und initialisieren

Zuerst habe ich einen neuen Projektordner für die Webanwendung erstellt:

```bash
mkdir Webanwendungsprojekt
cd Webanwendungsprojekt
```

Anschließend habe ich ein neues Git-Repository initialisiert:

```bash
git init
```

Danach habe ich eine README.md-Datei erstellt:

```bash
touch README.md
```

Die Datei wurde dem Repository hinzugefügt:

```bash
git add README.md
```

Für den ersten Commit habe ich die Commit-Nachricht „Initial Commit“ verwendet:

```bash
git commit -m "Initial Commit"
```

Dadurch wurde die erste Version des Projekts im Repository gespeichert.

## b) .gitignore erstellen

Zur Vermeidung unnötiger Dateien im Repository habe ich eine .gitignore-Datei erstellt:

```bash
touch .gitignore
```

Folgende Einträge wurden hinzugefügt:

```text
*.log
*.tmp
node_modules/
```

Dadurch werden Log-Dateien, temporäre Dateien, installierte Abhängigkeiten sowie Entwicklungsumgebungsdateien von Git ignoriert.

## c) Branches erstellen

Zunächst habe ich einen Entwicklungsbranch erstellt:

```bash
git branch develop-Branch
```

Danach habe ich zu diesem Branch gewechselt:

```bash
git switch develop-Branch
```

Für die Implementierung der Login-Funktion wurde ein Feature-Branch erstellt:

```bash
git switch -c login-Funktionalität
```

Zwischen den Branches kann mit folgendem Befehl gewechselt werden:

```bash
git switch develop-Branch
git switch login-Funktionalität
```

## d) Merging durchführen

Nach Abschluss der Login-Funktion wurde zunächst zum develop-Branch gewechselt:

```bash
git switch develop-Branch
```

Danach wurde der login-Funktionalität  zusammengeführt:

```bash
git merge login-Funktionalität
```

Falls Konflikte auftreten, müssen die betroffenen Dateien manuell bearbeitet werden. Anschließend werden die Änderungen gespeichert und erneut committet:

```bash
git add .
git commit -m "Merge-Konflikte gelöst"
```

## e) Remote-Repository auf GitHub erstellen

Auf GitHub wurde ein neues Repository erstellt.

Danach wurde das lokale Repository mit GitHub verbunden:

```bash
git remote add origin https://github.com/Vianine/Webanwendung
```

Der develop-Branch wurde anschließend auf GitHub hochgeladen:

```bash
git push -u origin develop-Branch
```

Dadurch wurde die lokale Entwicklung mit dem Remote-Repository synchronisiert.

## f) GitHub-Issue und Milestone

Zur Dokumentation einer neuen Anforderung würde ich auf GitHub ein neues Issue erstellen.

Beispiel:

Titel:
„Passwort-Zurücksetzen implementieren“

Beschreibung:
„Benutzer sollen ihr Passwort per E-Mail zurücksetzen können.“

Anschließend würde ich das Issue einem passenden Milestone zuordnen, beispielsweise:

„Version 1.1“

Dadurch können Anforderungen geplant, priorisiert und der Fortschritt des Projekts besser überwacht werden.
