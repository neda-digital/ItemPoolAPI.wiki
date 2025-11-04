Welcome to the ItemPoolAPI wiki!

feature/mongodb-connection:
* Ursprünglich war das Projekt so aufgebaut, dass es Aufgaben und Materialien in einer Art ItemPool-Struktur verwaltet.
* Ich habe die DAO-Schicht (Data Access Object) angepasst, sodass die Daten nicht mehr „irgendwo“ landen, sondern in MongoDB gespeichert und von dort gelesen werden.
* Mit meinen ersten Aufgabe habe ich das Ganze durchgespielt und getestet:
    - Über /registerTask eine Aufgabe gespeichert.
    - In MongoDB Compass taucht diese unter den Collections tasks und materials auf.
    - Über /fetchMaterialFromId habe ich erfolgreich wieder Daten abgefragt.

