Mit Version 0.11.0 steht ein weiterer Node bereit: Der homee Log Node. Mit Hilfe des Nodes kann die Log-Datei des homee abgefragt werden.

Zur Nutzung des Nodes muss in den Einstellungen ein physischer homee konfiguriert oder ausgewählt werden. Es wird hier auf den gleichen Konfigurationstyp wie auch im homee Api Node zurückgegriffen.

Optional kann dem homee Log Node ein beliebiger Name zugewiesen werden. Die letzte Konfigurationsmöglichkeit bestimmt das Ausgabeformat. Hier kann aus folgenden Optionen gewählt werden:
- **Rohdaten:** Der Log wird so wie er ist als Text ausgegeben. Perfekt um die Ausgabe automatisch in einer Datei zu speichern.
- **Array:** Der Log wird zeilenweise in einen Array umgewandelt.
- **Collection:** Neben der zeilenweisen Umwandlung wird hier noch die eigentliche Log-Nachricht geparsed. Dazu wird zeilenweise ein Objekt mit den Attributen *datetime*, *topic*, *level* und *message* erzeugt, welches im Anschluss weiter verarbeitet werden kann.

Das Ausgabeformat kann optional auch über `msg.output` überschrieben werden. Hier sind die Werte `raw`, `array` und `collection` möglich.
