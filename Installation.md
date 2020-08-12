## Voraussetzungen
Zur Nutzung des Plugins ist eine Node-RED Installation notwendig. Die Installation kann z.B. auf einem Raspberry Pi oder einem anderen ständig laufenden Gerät erfolgen. Dank Docker ist die Installation z.B. auch auf einem aktuelles NAS möglich. Eine detaillierte Anleitung gibt es auf der offiziellen [Node-RED Seite](https://nodered.org/docs/getting-started/)

## Installation des Plugins
Die Installation des Plugins kann entweder über die so genannte Palette in Node-RED oder die Kommandozeile erfolgen.

### Palette
Die Palette erreicht man in Node-RED über das Menü (oben rechts) - Palette verwalten. Unter dem Reiter Installation sucht man nach `node-red-contrib-homee`. Über den Installations-Button wird das Plugin installiert.

### Terminal
Die Installation über die Kommandozeile erfolgt im Benutzerverzeichnis von Node-RED. Dieses befindet sich normalerweise Home Verzeichnis des Nutzers.

```
cd ~/.node-red
npm install node-red-contrib-homee
```

Mit dem Befehl wir automatisch die aktuellste Version des Plugins installiert.

## Die ersten Schritte
Nach der Installation findet man in der linken Seitenleiste zwei Nodes, welche die Kommunikation mit homee ermöglichen. Das Plugin bietet grundsätzlich zwei Möglichkeiten: Die Nutzung der [[homee-API|homeeApiNode]] zur Kommunikation mit eurem physischen homee und die Erstellung eines [[virtuellen Gerätes|homeeDeviceNode]] um es in eurem physischen homee anzulernen.

## Hinweise zu Docker
Wenn Node-RED nicht im *network_mode* `host` ausgeführt wird, müssen zusätzlich zum Port `1880` für Node-RED noch folgende Ports gemappt werden:
- `7681:7681`
- `"15263:15263/udp"`

Ohne die Angabe der Ports lässt sich der virtuelle homee nicht nutzen.
