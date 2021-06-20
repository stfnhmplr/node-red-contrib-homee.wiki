Der zweite Node des Plugins ermöglicht das Erstellen von virtuellen Geräten über einen virtuellen homee. Die virtuellen Geräte können über die homee-in-homee Funktion in den physichen homee integriert werden. Somit können nahezu alle Geräte die bisher nicht unterstützt wurden und eine Node-RED Schnittstelle haben, angelernt werden.

Der Node lässt sich auf der Arbeitsfläche ebenfalls mit einem Doppelklick zur Konfiguration öffnen. Hier fällt die Konfiguration deutlich umfangreicher aus.

Zunächst muss ein virtueller homee angelegt werden. über das Stiftsymbol lässt sich eine maximal 15-stellige, alphanumerische homee-ID und ein beliebiger Benutzernamen samt Passwort vergeben. Diese Daten benötigst Du später beim Anlernen in Node-RED. Bevor es weitergeht, sollte der Flow nun erstmal "deployed" werden.

Pro Host auf dem Node-RED läuft ist nur ein einziger virtueller homee möglich, da zur Kommunikation ein bestimmter Port eures Rechners blockiert wird.

Die übrigen Felder:

- **Name:** Ein frei wählbarer Name für das Gerät, z.B. Schreibtischlampe
- **Node-ID:** Die Node-ID ist eine Zahl größer 0. Bei der Anlage von mehreren Geräten darf diese ID innerhalb des virtuellen homees nur einmalig verwendet werden. Seit Version 0.5.0 kann die Node-ID zusätzlich im Titel des Nodes angezeigt werden.
- **Profile:** Das Profil ist der Gerätetyp des virtuellen Gerätes. Hier ist eine Liste mit sämtlichen bekannten Geräten hinterlegt.
- **Icon:** Wie beim Profil kann hier aus einer Liste ein Icon für das Gerät gewählt werden. Bei der Wahl von *default* wird das Standard-Icon für den Gerätetyp verwendet.
- **Attributes:** Die Attribute bilden die Eigenschaften des Geräts ab. Dies ist der aufwendigste Teil der Konfiguration. Hier empfiehlt es sich auf die vielen Beispiele im [deutschsprachigen Forum](https://community.hom.ee) bzw. im extra dafür eingerichteten [Github Repository](https://github.com/homeean/node-red-contrib-homee-flows) zurückzugreifen. Die Attribute folgen einem festen Schema, welches im nächsten Abschnitt erläutert wird.
- **Access-Token** Der Access Token dient zur Anmeldung des physischen homees am virtuellen homee. Er wird automatisch erzeugt. Falls es Probleme mit der Anmeldung gibt, die auf einen abgelaufenen Token hindeuten, kann der Token hier erneuert werden. Anschließend ist eine übernahme der Änderungen (Deploy) notwendig. Die Funktion steht mit Version 0.10.0 zur Verfügung.

## Attribute
Jedes virtuelle Gerät verfügt über verschiedene Eigenschaften (Attribute), welche die Funktion bestimmen. So hat ein Temperatursensor z.B. ein Attribut *Temperatur* und ein Schalter das Attribut *An/Aus*. Ein Gerät kann mehrere Attribute haben. Ein schaltbarer Zwischenstecker hat z.B. neben dem *An/Aus* Attribut noch ein Attribut *Aktueller Verbrauch*.

Die Attribute werden seit Version 0.7.0 über eine Liste verwaltet. Zunächst muss dem Attribut eine eindeutige ID zugewiesen werden. Über ein Dropdown Menü wird anschließend der gewünschte Attributtyp gewählt. Nach der Auswahl versucht das Plugin ein passendes Attribut-Template zu finden, aus welchem die restlichen Werte vorausgewählt werden. Wird kein Template gefunden, erscheint ein entsprechender Hinweis.

Die Reihenfolge der Attribute lässt sich seit Version 0.8.0 per Drag&Drop sortieren. Die IDs werden dabei angepasst.

Über den *Expertenmodus* (das Stiftsymbol) können die vorgeschlagenen Werte des Attributs abgeändert werden. Dazu öffnet sich ein Editor, in dem die Parameter im JSON-Format angegeben werden können.

- **instance:** Die Instanz ist meistens 0. Bei Geräten mit mehrere Attributen eines Typs (z.B. zwei An/Aus Schalter bei einem Double-Switch) muss die Instanz hochgezählt werden.
- **minimum:** Der minimale Wert, welchen das Attribut annehmen kann.
- **maximum:** Der maximale Wert, welchen das Attribut annehmen kann.
- **current_value:** Der aktuelle Wert des Attributs. Muss zwischen Minimum und Maximum (Die Min und Max Werte sind jeweils eingeschlossen) liegen.
- **target_value:** Der Zielwert für das Attribut. Das ist der Wert der verändert wird. Nach erfolgter Schaltung bzw. Aktualisierung des Wertes wird current_value von homee ebenfalls angepasst. Beispiel: Bei Veränderung der Temperatur dauert es etwas, bis das Thermostat die Änderung umgesetzt hat.
- **last_value:** Der vorherige Wert des Attributs.
- **unit:** Die Einheit, z.B. W, °C usw. Darf auch leer sein. Seit Version 0.7.0 muss die Einheit nicht mehr URL-kodiert werden.
- **step_value:** Schrittgröße bei Veränderung, z.B. 0,5 °C bei Temperaturen.
- **editable:** Gibt an, ob der Wert des Attributs verändert werden kann.
- **state:** Status des Attributs.
- **last_changed:** Timestamp der letzten Änderung.
- **changed_by:** Gibt an durch was die letzte Änderung erfolgt ist, z.B. User oder ein Homeegramm.
- **changed_by_id:** Die ID zum Attribut *changed_by*.
- **based_on:** Gibt an wie die Datenabfrage erfolgt, sollte für virtuelle Geräte immer 1 sein.
- **data:** Ein Text.
- **name:** Ein Text. Optional kann der Standardname des Attributs umbenannt werden. Erfordert Version 0.8.0 dieses Plugins und Version 2.3.0 in homee.

```json
{
    "state": 1,
    "instance": 0,
    "minimum": 0,
    "maximum": 100,
    "current_value": 0,
    "target_value": 0,
    "last_value": 0,
    "data": "",
    "name": "",
    "unit": "%",
    "step_value": 1,
    "editable": 1,
    "last_changed": 1599456145,
    "changed_by": 1,
    "changed_by_id": 0,
    "based_on": 1,
    "options": []
}
```
Beispiel für eine gültige Konfiguration im JSON-Schema.

## Anmelden der Geräte in homee
Zur Anmeldung der Geräte ist nur der Brain-Cube erforderlich. Die virtuellen Geräte werden über die homee-in-homee Integration (unter dem Funkstandard WLAN) eingebunden. Nach der Auswahl von homee-in-homee werden die oben vergebenen Daten, bestehend aus der homee ID, dem Benutzernamen und dem Passwort abgefragt.

**Sicherheitshinweis zu Benutzername und Passwort:** Die Daten werden in Node-RED als *Credentials* behandelt. Sie werden in Node-RED verschlüsselt abgelegt und beim Export von Flows nicht mit exportiert.

Anschließend wird eine Liste von Geräten angezeigt. Hier können die virtuellen Geräte ausgewählt werden. Nach Abschluss des Dialogs können die ausgewählten Geräte wie jedes normale physische Gerät gesteuert und in Homeegramme eingebunden werden.

## Empfangen von Änderungen
Wird ein virtuelles Gerät von homee geschaltet, gibt der Node des Geräts eine JSON Nachricht aus. Der Payload der Nachricht hat dann folgendes Format:

```json
{
  "attributeId": 10,
  "targetValue": 1
}
```

Diese Nachricht gibt die Attribut-ID (das Gerät kann ja aus mehreren Attributen bestehen) und den Sollwert der Eigenschaft an.

Die Nachricht wird automatisch bestätigt, so dass homee davon ausgeht, dass die Wertänderung korrekt erfolgt ist.

## Senden von Änderungen
Das senden von Änderungen erfordert den Versand einer Nachricht mit einem Payload im JSON-Format. Die Struktur des Payloads muss beispielsweise für eine Attributänderung wie folgt aussehen:

```JSON
{
  "attribute": {
    "id": 10,
    "value": 1
  }
}
```

Diese Nachricht kann z.B. über einen Inject-Node oder aus einer Funktion an den homee Device Node versandt werden. Wichtig ist, dass es sich um einen Payload mit einem korrekt formatierten JSON handelt, der Ausdruck darf also z.B. nicht als Text versandt werden. Außerdem müssen sowohl die ID als auch der Wert von `value` als Zahl übertragen werden.

Im obigen Beispiel wird dem Attribut mit der ID 10 der Wert 1 zugewiesen.

### Mehrere Attribute gleichzeitig ändern
Mit Version 0.5.0 ist es möglich, mehrere Attribute gleichzeitig zu ändern. Dazu muss die an den Device-Node gesandte Nachricht wie folgt aufgebaut sein.

```JSON
{
  "attributes": [{
    "id": 10,
    "value": 0
  },
  {
    "id": 11,
    "value": 250
  }]
}
```

### Aktuellen Wert und Zielwert einzeln ändern
Während bei obiger Syntax Zielwert (targetValue) und aktueller Wert (currentValue) unmittelbar geändert werden, ist es in Ausnahmefällen notwendig, dass der aktuelle Wert und der Zielwert einzeln geändert werden müssen. Ab Version 0.10.0 ist dies mit folgender Syntax möglich.

```JSON
{
  "attribute": {
    "id": 10,
    "currentValue": 1
  }
}
```

```JSON
{
  "attribute": {
    "id": 10,
    "targetValue": 1
  }
}
```

### Änderung des Gerätestatus
Der Status eines Geräts kann verschiedene Werte annehmen. Mit Version 0.4.0 des Plugins kann der State des Plugins mit Hilfe einer Nachricht verändert werden.

```JSON
{
  "state": 1
}
```

Diese Nachricht, ebenfalls im JSON Format, wird auch an den homee Device Node versandt. Mit dem Wert `1` wird der Status auf verfügbar gesetzt, der Wert `2` setzt den Status auf nicht verfügbar. Das Gerät wird dann in homee deaktiviert und lässt sich nicht mehr schalten.

### Änderungen des Data-Attributes zur Laufzeit
Mit Version 0.6.0 kann auch das Data-Attribut zur Laufzeit geändert werden. Dazu ist eine Nachricht mit folgender Syntax notwendig:
```JSON
{
  "attribute": {
    "id": 10,
    "data": "content",
    "value": 1
  }
}
```
Mit Version 0.8.0 kann auf das mitsenden eines Wertes für `value` verzichtet werden.

## Speichern von Daten
Mit Version 0.5.0 lassen sich optional einige Daten der Attribute persistieren. In Node-RED erfolgen die Änderungen (z.B. Attributänderungen bei einem virtuellen Gerät) als Standard nur im Speicher und gehen so bei einem Deploy oder einem Neustart von Node-RED verloren.

Um das Speichern von Daten zu ermöglichen müssen die Einstellungen von Node-RED angepasst werden. In der `settings.js` muss ein neuer contextStorage mit dem Namen `homeeStore` angelegt werden.

```js
contextStorage: {
  default: {
    module: "memory",
  },
    homeeStore: {
    module: "localfilesystem",
  }
},
```

Durch den Wert `localfilesystem` werden die Zustände alle 30 Sekunden auf den Speicher (z.B. die SD-Karte) geschrieben und stehen auch nach einem Neustart wieder zur Verfügung. Weitere Informationen und Konfigurationsparameter findet man in der [Node-RED Dokumentation](https://nodered.org/docs/api/context/store/localfilesystem).

### Speicher mit ioBroker und Docker
Das Speichern der Zustände in Docker und ioBroker funktioniert bis zur Node-RED Version `1.1` nicht ohne weiteres. Folgende Workarounds können genutzt werden:
- Der Docker Container in dem Node-RED läuft muss mit `docker kill --signal=SIGINT <container>` beendet werden, damit der Speichervorgang ausgeführt wird. `<container>` muss dabei durch den richtigen Containernamen oder die Container-ID ersetzt werden.
- Ihr legt einen Flow zur Beendigung von Node-RED an und startet erst im Anschluss den Container neu.
  ```
  [{"id":"160af036.51897","type":"inject","z":"543e0450.b46e2c","name":"","topic":"","payload":"","payloadType":"date","repeat":"","crontab":"","once":false,"onceDelay":0.1,"x":180,"y":360,"wires":[["cf6c0df5.4c121"]]},{"id":"cf6c0df5.4c121","type":"exec","z":"543e0450.b46e2c","command":"kill -SIGINT 1","addpay":true,"append":"","useSpawn":"false","timer":"","oldrc":false,"name":"Node-RED Shutdown","x":380,"y":360,"wires":[[],[],[]]}]
  ```
  Die Zahl `1` am Ende des Befehls muss ggf. durch die richtige Prozess-ID ersetzt werden. Diese findet man z.B. mit dem Unix-Befehl `top`.

## Anpassung des Status Text
Mit Hilfe des Feldes **Status Template** kann der Status Text unterhalb des Nodes angepasst werden. Um auch die Werte von Attributen anzeigen zu können, wird eine Template-Syntax (`{{ #[Attribut-ID].[Eigenschaft] }}`) verwendet.

`Aktuell: {{ #1.current_value }}{{ #1.unit }}` gibt z.B. folgenden Status aus: `Aktuell: 5°C`.
