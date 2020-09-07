Der erste Node ermöglicht die Abfrage und das Steuern von Geräten in Deinem homee. Per Drag and Drop kann der Node auf die Arbeitsfläche gezogen werden. Vor der ersten Nutzung muss der Node konfiguriert werden. Mit einem Doppelklick auf den Node können die Einstellungen aufgerufen werden.

Hier ist zunächst nur ein Feld sichtbar. Über das Stiftsymbol lassen sich die Daten deines physischen homees eintragen.

- **Name:** Ein beliebiger Name.
- **IP/Host:** Die IP-Adresse des homee oder die homee-ID. Bei Eingabe der homee-ID erfolgt die Kommunikation über die Cloud, bei Eingabe der IP erfolgt die Kommunikation ausschließlich im lokalen Netzwerk.
- **Username:** Der Benutzername zum Zugriff auf den homee. Der User kann ein extra Benutzer sein, allerdings wird ein *großer homee User* benötigt.
- **Password:** Das Passwort des Benutzers.
- **Globaler Kontext:** Das Plugin bietet die Möglichkeit, die Daten in den [globalen Kontext von Node-RED](https://nodered.org/docs/user-guide/context) zu übertragen. Damit steht immer eine aktuelle Version des Zustands lokal zur Verfügung. Weitere Infos siehe unten. **Achtung:** Bei einem Update von einer älteren Version als der 0.6.0 muss die Funktion einmalig neu aktiviert werden.

**Sicherheitshinweis zu Benutzername und Passwort:** Die Daten werden in Node-RED als *Credentials* behandelt. Sie werden in Node-RED verschlüsselt abgelegt und beim Export von Flows nicht mit exportiert.

## Empfang von Daten
Der homeeApi-Node kann beliebig oft verwendet werden. Er besitzt sowohl einen Ein- als auch einen Ausgang. Über den Ausgang können die Daten, welche von homee gesendet werden, empfangen werden.

Die Kommunikation läuft über einen so genannten Websocket. Die Anmeldung am Websocket übernimmt das Plugin im Hintergrund. homee versendet automatisch alle relevanten Änderungen (z.B. eine Attributwertänderungen wenn ein Gerät an- oder ausgeschaltet wird) an die über den Websocket angemeldeten Geräte. Daher ist eine manuelle Abfrage von Werte am homee eigentlich nicht erforderlich.

Um zu sehen, welche Daten homee sendet, kann ein DEBUG-Node angeschlossen werden. Nach einem Deploy können die Nachrichten von homee in der rechten Seitenleiste betrachtet werden. Diese Informationen können beispielsweise mit einer Funktion verarbeitet werden.

### Nachrichtenfilter
Um nur bestimmte Nachrichten zu empfangen, bietet der API-Node ab Version 0.7.0 eine Filtermöglichkeit für Nachrichten.
- Nach Nachrichtentyp: Hier kann ausgewählt werden, welche Nachrichten vom Node weitergeleitet werden sollen. Ist kein Feld aktiviert, werden alle Nachrichten durchgelassen.
- Node-ID: Durch die Angabe einer Node-ID kann die Weitergabe von Nachrichten auf ein bestimmtes Gerät beschränkt werden.
- Attribut-ID: Die Angabe einer eindeutigen Attribut-ID führt dazu, dass nur Nachrichten zu einem Attribut weitergegeben werden.

## Senden von Befehlen an homee
Der Eingang am Node kann für den Versand von Befehlen genutzt werden. So können z.B. Homeegramme ausgelöst oder Geräte geschaltet werden. Hier sind die IDs der Geräte und Attribute aus homee als Parameter anzugeben. Der Befehl muss als String (Text) an den Eingang versandt werden, z.B. mit Hilfe eines Inject-Nodes oder aus einer Funktion heraus.

Wir wollen hier keine vollständige Liste von möglichen Befehlen bereitstellen, aber die nachfolgenden Beispiele und viele Threads im [Forum](https://community.hom.ee) bieten einen guten Einstieg.

**Hinweis:** Die in geschweiften Klammern angegebenen Ausdrücke müssen mitsamt den Klammern durch den jeweiligen Wert ersetzt werden.

### Schalten eines Geräts
```
PUT:nodes/{NODE_ID}/attributes/{ATTRIBUTE_ID}?target_value={TARGET_VALUE}
```

### Abspielen eines Homegrams
```
PUT:homeegrams/{HOMEEGRAM_ID}?play=1
```

## Globaler Kontext
Wie oben erwähnt sollte kein ständiges polling, also ein Abfragen von Werten im bestimmten Intervallen, erfolgen. Die ständige Abfrage von Werten bindet unnötigerweise Rechenleistung des homee-Brains und ist aufgrund der Websocket Verbindung nicht notwendig.

Wenn die Option im homee Konfigurationsnode aktiviert ist, stellt das Plugin die Daten zu Geräten, Attributen, Gruppen und Beziehungen (Gerät <--> Gruppe) über den globalen Kontext in Node-RED zur Verfügung. Darüber lassen sich die aktuellen Zustände von Geräten und deren Attribute ohne direkte Abfrage beim homee auslesen und verarbeiten. Zur Abfrage stehen die folgenden Schlüssel zur Verfügung:
- Geräte: `homee.nodes`
- Attribute: `homee.attributes`
- Gruppen: `homee.groups`
- Beziehungen: `homee.relationships`

Weitere Informationen zur Nutzung des Kontext in Node-RED gibt im [Node-RED User Guide](https://nodered.org/docs/user-guide/context).
