If you would like additional features, describe them here and perhaps open an issue or create an appropriate page in the wiki for describing the user story/feature request.

## Current ToDo's

- [x] ENUM-Varianten der TaskType-Klasse sollten über HTTP GET abfragbar sein
- [x] ENUM-Varianten der MaterialType-Klasse sollten als Datenstruktur hinterlegt werden
- [x] material_information der Klasse TaskMaterial sollte validiert werden
- [x] task_solutions der Klasse Task ist von TaskType abhängig und sollte nicht nur ein String sein (ENUM-Lösung?)
- [ ] Metadaten-Berechnung für register_task_material und register_task, die zur Filterung genutzt werden könnten
  - [x] Für Text,
  - [ ] Queries,
  - [ ] Schema -> (Graphviz/DOT),
  - [ ] Datenbank -> (CREATE-query - Postgres/Oracle)
- [x] In registerTask kann direkt TaskMaterial angelegt werden, welches dann intern erstellt werden muss
- [x] Aufteilung der Datei in mehrere Teile: models.py, router.py, main.py (Hauptcode), controller.py (Anlegen von TaskMaterial, Berechnung der Metadaten etc.)
- [x] Anbindung einer echten Datenbank (MongoDB)
- [x] Beispielanfragen für großes Meeting vorbereiten und vorstellen

## Item Pool Schema Considerations

[Sheets-Link](https://docs.google.com/spreadsheets/d/1KoMPBrpQwkc_MqvEMF8f3S4bohgVmD9xl5TsExAQftQ/edit?gid=1482087079#gid=1482087079)