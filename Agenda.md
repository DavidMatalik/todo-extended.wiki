
***
Main issues:
* Full webpack esm support (no need for full qualified path with .js ending)
* Full compatibility for firebaseui with firebase v9 
  

How the app is structured:
* App Part (MVC)
* Auth/FirebaseUI Part
* DB Part (Model part (mapper.js) to write and read from database)
* Test Part

# Next
### 18:30 - 18:50: Schritte vom letzten Treffen
1. Issues für Item View Tests erstellen (Christian)
2. 
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. Was wird in die renderAll Methode übergeben? (Zusammen abstimmen)
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 
  


# 24.07.2022 (13:00)

### 13:00 - 13:30: Schritte vom letzten Treffen
1. Liste mit Punkten priorisieren
2. UML Diagramm verfeinern - Wo Schwerpunkt legen? Was am Wichtigsten?
### 13:30 - 14:30: Potenzielle neue Schritte besprechen
1. HTML-Gerüst teilweise in JS-Code übersetzen, siehe Tania
2. Christian: Highlight tests für List, siehe done tests David
3. Christian: Disable ES-Lint rule for unused variables
4. David: renderTask tests, siehe Christians list tests
### 15:00 - 16:00: Konkrete Schritte bis nächstes Mal 
### Liste mit Punkten

3. Controller Part definieren

4. Chai-DOM Tests pair programming/auswerten
5. Für bind functions überhaupt tests?
7. Objekt oder Parameter in die render Funktionen übergeben?


6. Genauer spezifizieren wie das mit order gemacht wird.
2. Kurz (max. 30 min) schauen, ob die Möglichkeit besteht, den Model Part in der (Browser) Console auszuführen (wie bei Tania)


# 15.12.2021 (18:30)

### 18:30 - 18:50: Schritte vom letzten Treffen
1. ESLint so konfigurieren, dass Fehler angezeigt werden
2. Index.js aufräumen + Prettier 
3. Chai-DOM installieren, falls möglich. 
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. 
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 

# 24.11.2021 (18:30)

### 18:30 - 18:50: Schritte vom letzten Treffen
1. View Tests Möglichkeiten
2. Index.js aufräumen
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. 
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 

# 10.11.2021 (18:30)

### 18:30 - 18:50: Schritte vom letzten Treffen
1. Auth Part besprechen (wie kann man es noch weiter auf MVC aufteilen?)
2. Model Implementierung (Console App? => eher weiter machen mit Controller und View Part)
3. Sprintplanung mit TDD Controller und View Part
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. 
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 
1. View Part Test => Recherchieren ob wir die Möglichkeit haben für den View Part Tests zu schreiben
2.

# 26.10.2021 (18:30)

### 18:30 - 18:50: Schritte vom letzten Treffen
1. Kurz präsentieren: Praktische Möglichkeit Code modular aufzubauen, vermutlich für uns relevant (erst in Todo angewendet)
2. [.firebase in gitignore file mit rein?](https://stackoverflow.com/questions/52130772/whats-the-purpose-of-firebase-hosting-alphanum-cache) Viell. auch .github/workflows und .vscode/? 
3. Adnan (uptodate) meinte, dass dist folder auch in gitignore rein gehört
4. Passiert da aktuell was mit den files in github/workflows? Das zu deinem letzten PR verlinkte Issue wurde automatisch auf fertig gesetzt. Aber wurde nicht in Spalte Done geschoben, war aber auch noch in Spalte Backlog. Vielleicht wenns in anderer Spalte gewesen wäre?
5. Auth Part besprechen 
6. Model Implementierung (Console App)
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. package.json dokumentieren (Wo?)
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 

# 13.10.2021 (18:30)

### 18:30 - 18:50: Schritte vom letzten Treffen
1. [.firebase in gitignore file mit rein?](https://stackoverflow.com/questions/52130772/whats-the-purpose-of-firebase-hosting-alphanum-cache) Viell. auch .github/workflows und .vscode/? 
2. Passiert da aktuell was mit den files in github/workflows? Das zu deinem letzten PR verlinkte Issue wurde automatisch auf fertig gesetzt. Aber wurde nicht in Spalte Done geschoben, war aber auch noch in Spalte Backlog. Vielleicht wenns in anderer Spalte gewesen wäre?
3. Auth Part besprechen 
4. Model Implementierung (Console App)
5. Kurz präsentieren: Praktische Möglichkeit Code modular aufzubauen, vermutlich für uns relevant (erst in Todo angewendet)
6. Adnan (uptodate) meinte, dass dist folder auch in gitignore rein gehört
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. package.json dokumentieren (Wo?)
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal  

# 15.09.2021 (18:30)

### 18.30 - 18.50: Schritte vom letzten Treffen
1. Dokumentation besprechen
2. Sprint 3 auswerten 
3. Readme Struktur
### 18.50 - 19.10: Potenzielle neue Schritte besprechen
1. [.firebase in gitignore file mit rein?](https://stackoverflow.com/questions/52130772/whats-the-purpose-of-firebase-hosting-alphanum-cache) Viell. auch .github/workflows und .vscode/?
2. Passiert da aktuell was mit den files in github/workflows?
### 19.10 - 19.30: Konkrete Schritte bis nächstes Mal  

# 25.08.2021 (18:30)

### 18.30 - 18.50: Schritte vom letzten Treffen
- Auswertung Sprint 3
- Sprint 4: was bei letzten Aufgaben aufgepopped?
### 18.50 - 19.10: Potenzielle neue Schritte besprechen
- Ordentliche Dokumentation zum Aufbau der App (mit allen Komponenten involviert (webpack, babel, eslint, firebase))
- vielleicht mal Readme Datei wieder überarbeiten
- webpack esm Problem
- was macht Babel nochmal? Brauchen wir das noch?
- Aufbau der webpack.config.js durchgehen (wir müssen den Scheiss verstehen!)
### 19.10 - 19.30: Konkrete Schritte bis nächstes Mal
- Readme überarbeiten (Projektstruktur einzeln abgebildet und kurz beschrieben, was es macht) (David & Christian)
- einzelne Dateien für babel, eslint, webpack, firebase, vscode config, mit Kommentaren ergänzen (David & Christian)
- Entscheidung 'webpack as esm' oder mit configs arbeiten für dev, prod und test (Christian)

# 11.08.2021 (18:30)

### 19.00 - 19.20: Schritte vom letzten Treffen
- ToDos aus Sprint 3 (siehe Project Board)
- title Implementierung (David)
- Ziel: using import statement (not require)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
- Sprint 4?
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  

# 28.07.2021 (18:30)

### 19.00 - 19.20: Schritte vom letzten Treffen
- für setTitle noch tests schreiben (David) 
- title Implementierung (David)
- Order-/Dateistruktur nach UML Diagramm erstellen (Christian)
- ID Simple Test mit Länge und ob String (Christian)
- Recherche import statement in test files (Christian)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
- User-/Auth-/Firebase Part aufräumen (Christian)
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  

# 21.07.2021 (18:30)

### 19.00 - 19.20: Schritte vom letzten Treffen
- Recherche import statement in test files (Christian)
- FirebaseDB/FirebaseDb anschauen und Entscheidung dazu treffen (David)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
- Order-/Dateistruktur nach UML Diagramm erstellen
- User-/Auth-/Firebase Part aufräumen
- für setTitle noch tests schreiben
 
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  
  

# 07.07.2021 (18.30)

### 19.00 - 19.20: Schritte vom letzten Treffen
- Vorher kurz Gedanken zu Einarbeitung User Object machen
- Tasks-Lists-Strukturierung: Variante 1 oder Variante 2? Siehe UML-Diagramm
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. 
1. 
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  
- Recherche import statement in test files (Christian)
- FirebaseDB/FirebaseDb anschauen und Entscheidung dazu treffen (David)
- Project issues erledigen

# 30.06.2021 (18:30 Uhr)

### 19.00 - 19.20: Schritte vom letzten Treffen
- Vorher kurz Gedanken zu Einarbeitung User Object machen
- Tasks-Lists-Strukturierung: Variante 1 oder Variante 2? Siehe UML-Diagramm
- Sprintplanung (Christian)
- Test-Framework aufsetzen (Christian)
- Einen CRUD Test für item schreiben (David)

### 19.20 - 19.40: Potenzielle neue Schritte besprechen


### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal 
- Recherche import statement in test files
- FirebaseDB/FirebaseDb anschauen und Entscheidung dazu treffen

# 09.06.2021 (18:30 Uhr)

### 19.00 - 19.20: Schritte vom letzten Treffen
- Vorher kurz Gedanken zu Einarbeitung User Object machen
- Tasks-Lists-Strukturierung: Variante 1 oder Variante 2? Siehe UML-Diagramm

### 19.20 - 19.40: Potenzielle neue Schritte besprechen
- Einführung von Sprints (Sprintplanung/Sprintreview/...) mit kleinen Ergebnissen --> Neues Repo?!
- Was könnte das erste kleine Ergebnis sein für nächstes Meeting?

### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal 
- Sprintplanung (Christian)
- Test-Framework aufsetzen (Christian)
- Einen CRUD Test für item schreiben (David)

# 02.06.2021 (18:30 Uhr)

### 19.00 - 19.20: Schritte vom letzten Treffen
1. Weiteres Einlesen in Data Structure, evtl. Entscheidung Verbindung zwischen Liste und Task(s) (Array/Id's?) (Christian)
2. Fußnoten vereinheitlichen (David)
3. Offene Fragen in eigenen Bereich (David)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. Von David zeigen lassen, wie in der ToDo App (https://github.com/DavidMatalik/todo) die Listen Objekte behandelt werden und wie dort Tasks zwischen den Listen verschoben werden.
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal 
1. User Objekt in UML einarbeiten (beim nächsten Termin gemeinsam)
2. Vorher kurz Gedanken machen
3. 

# 19.05.2021 (17:45 Uhr)

### 19.00 - 19.20: Schritte vom letzten Treffen
1. Notizen als Fußnoten mit Bezug (Ziffern) im UML einfügen (David)
2. (Farbige) Darstellung der Beziehungen zwischen den Klassen herausarbeiten (David)
3. Wie kann man die Verbindung zwischen Liste und Task(s) am besten abbilden? (Array/Id's?) (Christian)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. Einführung in JS Data Structures und was wir für Entscheidungen treffen müssen
=> https://adrianmejia.com/data-structures-for-beginners-trees-binary-search-tree-tutorial/
=> Tree Data Structure (DOM Tree/Database Tree/Code Missing Tree?)
2. Einheitliche commit messages schreiben - einigen auf commit message struktur
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal
1. Weiteres Einlesen in Data Structure, evtl. Entscheidung Verbindung zwischen Liste und Task(s) (Array/Id's?) (Christian)
2. Fußnoten vereinheitlichen (David)
3. Offene Fragen in eigenen Bereich (David)

# 05.05.2021

### 19.00 - 19.20: Schritte vom letzten Treffen
1. Model-Controller Verbindung (Tania)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. Darstellung UML Beziehung
https://creately.com/blog/diagrams/class-diagram-relationships/
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal 
1. Notizen als Fußnoten mit Bezug (Ziffern) im UML einfügen (David)
2. (Farbige) Darstellung der Beziehungen zwischen den Klassen herausarbeiten (David)
3. Wie kann man die Verbindung zwischen Liste und Task(s) am besten abbilden? (Array/Id's?) (Christian)


# Agenda 18.02.2021

### 19.00 - 19.20: Schritte vom letzten Treffen
1. Implement User view in App
1. Implement Firebase Authentication
1. Implement a JS Linter
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. 
1. 
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  
1. Write 3 default lists and per list 2 tasks in database.
1. Make index.js work with linting.
1. Implement model structure in Firebase Realtime DB

# Agenda 03.02.2021

### 19.00 - 19.20: Schritte vom letzten Treffen
1. 2 Beispiel Listen und je 2-3 Tasks in DB schreiben
1. User Darstellung in App implementieren
1. Linting
1. Firebase Realtime DB an Objekte anbinden
1. (Styling)
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. 
1. 
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal  

# Agenda 13.01.2021

### 19.00 - 19.20: Aufgaben letzte Woche besprechen
1. Korrektes Laden auf lokalem Server
1. MVC-Pattern auf unser Projekt anwenden --> In Pattern-Buch lesen
### 19.20 - 19.40: Potenzielle neue Schritte besprechen
1. Erkenntnisse aus Pattern-Buch
1. Komprimieren von JS-Code
### 19.40 - 19.50: Konkrete Schritte bis nächstes Mal



# Agenda Vorlage

### 18:30 - 18:50: Schritte vom letzten Treffen
1. 
2. 
### 18:50 - 19:10: Potenzielle neue Schritte besprechen
1. 
2. 
### 19:10 - 19:30: Konkrete Schritte bis nächstes Mal 
  

  
* * 