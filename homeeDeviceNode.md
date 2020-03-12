Der zweite Node des Plugins ermöglicht das Erstellen von virtuellen Geräten über einen virtuellen homee. Die virtuellen Geräte können über die homee-in-homee Funktion in den physichen homee integriert werden. Somit können nahezu alle Geräte die bisher nicht unterstützt wurden und eine Node-RED Schnittstelle haben, angelernt werden.

Der Node lässt sich auf der Arbeitsfläche ebenfalls mit einem Doppelklick zur Konfiguration öffnen. Hier fällt die Konfiguration deutlich umfangreicher aus.

Zunächst muss ein virtueller homee angelegt werden. über das Stiftsymbol lässt sich eine maximal 15-stellige, alphanumerische homee-ID und ein beliebiger Benutzernamen samt Passwort vergeben. Diese Daten benötigst Du später beim Anlernen in Node-RED. Bevor es weitergeht, sollte der Flow nun erstmal "deployed" werden.

Pro Host auf dem Node-RED läuft ist nur ein einziger virtueller homee möglich, da zur Kommunikation ein bestimmter Port eures Rechners blockiert wird.

Die übrigen Felder:

- **Name:** Ein frei wählbarer Name für das Gerät, z.B. Schreibtischlampe
- **Node-ID:** Die Node-ID ist eine Zahl größer 0. Bei der Anlage von mehreren Geräten darf diese ID innerhalb des virtuellen homees nur einmalig verwendet werden.
- **Profile:** Das Profil ist der Gerätetyp des virtuellen Gerätes. Hier ist eine Liste mit sämtlichen bekannten Geräten hinterlegt.
- **Icon:** Wie beim Profil kann hier aus einer Liste ein Icon für das Gerät gewählt werden. Bei der Wahl von *default* wird das Standard-Icon für den Gerätetyp verwendet.
- **Attributes:** Die Attribute bilden die Eigenschaften des Geräts ab. Dies ist der aufwendigste Teil der Konfiguration. Hier empfiehlt es sich auf die vielen Beispiele im [deutschsprachigen Forum](https://community.hom.ee) bzw. im extra dafür eingerichteten [Github Repository](https://github.com/homeean/node-red-contrib-homee-flows) zurückzugreifen. Die Attribute folgen einem festen Schema, welches nachfolgend erläutert wird.

## Attribute
Die Attribute eins virtuellen Geräts müssen im JSON-Format angegeben werden, genauer gesagt als Array von Objekten (auch Collection genannt), wobei ein Objekt einem Attribut entspricht. Ein Gerät kann also mehrere Attribute, z.B. einen An/Aus Status und einen Verbrauchswert besitzen.

Die Notation einer Collection folgt dem Schema `[{}, {}, ... ]`
Ein Beispiel für ein gültiges Attribut ist der folgende Code-Schnipsel:

```
[{
    "id": 10,
    "node_id": 10,
    "instance": 0,
    "minimum": 0,
    "maximum": 1,
    "current_value": 0,
    "target_value": 0,
    "last_value": 0,
    "unit": "",
    "step_value": 1,
    "editable": 1,
    "type": 1,
    "state": 1,
    "last_changed": 12345555,
    "changed_by": 1,
    "changed_by_id": 0,
    "based_on": 1,
    "data": ""
}]
```

Die Eigenschaften des Attributs werden wie folgt definiert:

- **id:** Die ID des Attributes. Sie muss über alle Attribute aller Geräte einzigartig sein.
- **node_id:** Die Node-ID des Geräts die zuvor vergeben wurde.
- **instance:** Die Instanz ist meistens 0. Bei Geräten mit mehrere Attributen eines Typs (z.B. zwei An/Aus Schalter bei einem Double-Switch) muss die Instanz hochgezählt werden.
- **minimum:** Der minimale Wert, welchen das Attribut annehmen kann. 
- **maximum:** Der maximale Wert, welchen das Attribut annehmen kann.
- **current_value:** Der aktuelle Wert des Attributs. Muss zwischen Minimum und Maximum (Die Min und Max Werte sind jeweils eingeschlossen) liegen.
- **target_value:** Der Zielwert für das Attribut. Das ist der Wert der verändert wird. Nach erfolgter Schaltung bzw. Aktualisierung des Wertes wird current_value von homee ebenfalls angepasst. Beispiel: Bei Veränderung der Temperatur dauert es etwas, bis das Thermostat die Änderung umgesetzt hat.
- **last_value:** Der vorherige Wert des Attributs.
- **unit:** Die Einheit, z.B. W, °C usw. Kann wie im Beispiel oben auch leer sein.
- **step_value:** Schrittgröße bei Veränderung, z.B. 0,5 bei Temperaturen.
- **editable:** Gibt an, ob der Wert des Attributs verändert werden kann.
- **type:** Der Attributtyp. Eine Liste möglichen Typen gibt es [hier](https://github.com/stfnhmplr/homee-api/blob/master/lib/enums.js).
- **state:** Status des Attributs.
- **last_changed:** Timestamp der letzten Änderung.
- **changed_by:** Gibt an durch was die letzte Änderung erfolgt ist, z.B. User oder ein Homeegram.
- **changed_by_id:** Die ID zum Attribut *changed_by*.
- **based_on:** Gibt an wie die Datenabfrage erfolgt, sollte für virtuelle Geräte immer 1 sein.
- **data:** Ein Text.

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

**Hinweis:** Die alte Syntax im Format `{ "id": 10, "value": 1 }` wird aktuell auch noch unterstützt, aber in einer der nächsten Versionen entfernt.

### Änderung des Gerätestatus
Der Status eines Geräts kann verschiedene Werte annehmen. Mit Version 0.4.0 des Plugins kann der State des Plugins mit Hilfe einer Nachricht verändert werden.

```JSON
{
	"state": 1
}
``` 

Diese Nachricht, ebenfalls im JSON Format, wird auch an den homee Device Node versandt. Mit dem Wert `1` wird der Status auf verfügbar gesetzt, der Wert `2` setzt den Status auf nicht verfügbar. Das Gerät wird dann in homee deaktiviert und lässt sich nicht mehr schalten.