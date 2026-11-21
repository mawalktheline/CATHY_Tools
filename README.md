# CATHY_Tools

Begleitdaten für **Cathy** („Counter And Trigger Helper for You“), eine private Android-App für Magic-Commander-Runden.

## regeln.json

Die Datei sagt Cathy, wie sie bestimmte Karten im Spiel behandeln soll, zum Beispiel wie viele Zähler beim Eintritt dazukommen. Die App holt sie mit „Regeln aktualisieren“ im Profil ab, über HTTPS und ohne Konto oder Kennung:

`https://raw.githubusercontent.com/mawalktheline/CATHY_Tools/main/regeln.json`

- Format: JSON mit `format`, `version` (yyyyMMddHHmm), `karten` (Regeln je Scryfall-Oracle-Id im RegelText-Format von Cathy) und `unklar` (Oracle-Id → Kartenname für Karten ohne Regel).
- Die Datei enthält **keine Kartentexte**, nur Cathys eigene Regeln und Kartennamen. Die Texte selbst liefert Scryfall.
- Erzeugt wird sie im App-Projekt mit `gradlew :engine:regeln -Pziel=<Pfad zu diesem Ordner>`.
- In Cathy haben eigene Regeln Vorrang vor den eingebauten, und eingebaute Vorrang vor diesen Online-Regeln. Im Profil gibt es „Online-Regeln entfernen“.

Magic: The Gathering ist eine Marke von Wizards of the Coast. Dieses Projekt ist inoffiziell und steht in keiner Verbindung zu Wizards of the Coast.
