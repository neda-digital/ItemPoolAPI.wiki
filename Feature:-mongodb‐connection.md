# Feature-description:

## User-Story:
* Ursprünglich war das Projekt so aufgebaut, dass es Aufgaben und Materialien in einer Art ItemPool-Struktur verwaltet.
* Ich habe die DAO-Schicht (Data Access Object) angepasst, sodass die Daten nicht mehr „irgendwo“ landen, sondern in MongoDB gespeichert und von dort gelesen werden.
* Mit meinen ersten Aufgabe habe ich das Ganze durchgespielt und getestet:
    - Über /registerTask eine Aufgabe gespeichert.
    - In MongoDB Compass taucht diese unter den Collections tasks und materials auf.
    - Über /fetchMaterialFromId habe ich erfolgreich wieder Daten abgefragt.


## Durchgeführte Schritte:

### 1. MongoDB installiert und eingerichtet
- Installation des MongoDB Community Servers unter Windows
- Start als Windows-Service (mongod)
- Zugriff über `mongodb://localhost:27017`
- Testverbindung in MongoDB Compass

### 2. Python-Anbindung mit pymongo
- Installation des MongoDB-Treibers: pip install pymongo
- Anpassung der Datei src/database/DAO.py: statt In-Memory-Struktur jetzt echte Collections
    ```- self.client = MongoClient("mongodb://localhost:27017")
    self.db = self.client["itempool"]
    self.tasks = self.db["tasks"]
    self.materials = self.db["materials"]
    self.counters = self.db["counters"]```
- Damit werden Aufgaben und Materialien beim Registrieren automatisch in MongoDB gespeichert.

### 3. Server gestartet
- `python -m uvicorn src.main:app --reload`
- Die FastAPI-App läuft dann unter `http://127.0.0.1:8000/docs`

### 4. Test einer Aufgabenregistrierung über Swagger UI
- Endpoint: POST `/registerTask`
- Beispielpayload (Aufgabe 1a):
```json
{
  "type": "sql",
  "task": {
    "task_stimulus": { ... },
    "task_solutions": { ... }
  }
}
```
- Nach erfolgreichem 200 OK erscheinen die Daten in MongoDB Compass:
   - itempool.tasks → Aufgaben mit Verweisen auf Materials
   - itempool.materials → einzelne Texte, Datenbankschemata, Queries
   - itempool.counters → ID-Verwaltung

### 5. Abruf gespeicherter Materialien
- Endpoint: GET `/fetchMaterialFromId?id=2`
    → liefert z. B. das gespeicherte Problem-Statement mit berechneten Text-Metriken.

### Ergebnis:
* Die API speichert Aufgaben und Materialien jetzt dauerhaft in MongoDB.
* Jedes registrierte Objekt kann über die API wieder abgerufen werden.
* Compass zeigt die Collections tasks, materials und counters.
* Die Aufgabe 1a wurde erfolgreich gespeichert und abgerufen.
* Die nächste Aufgabe 1b konnte mit demselben Mechanismus registriert werden.

#### Zusatzinfos (aus vorgehensweise.txt)
MongoDB Compass öffnen - auf localhost:27017 klicken und connecten

python -m uvicorn src.main:app --reload

http://127.0.0.1:8000/docs

Aufgabe registrieren

Im MongoDB Compass unbedingt links und rechts refreshen!!!

Über /fetchMaterialFromId jeweilige ID abrufen