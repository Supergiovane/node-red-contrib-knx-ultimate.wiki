<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## ALERTER KNOTEN KONFIGURATION

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-Alerter-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Mit dem Alerter-Knoten können Sie einem Display oder dem Knoten-Rot-Beitrag-End-Knoten signalisieren (Audio-Feedback), wenn die ausgewählten Geräte alarmiert werden, d. H. Sie haben eine Nutzlast ** true **.
Der Knoten gibt in festgelegten Intervallen (jeweils eine Nachricht) Nachrichten aus, die die Details jedes alarmierten Geräts enthalten. Der Knoten kann Ihnen beispielsweise mitteilen, wie viele und welche Fenster geöffnet sind. <br/>
Der Knoten empfängt die Werte der Geräte direkt vom KNX-BUS. Darüber hinaus können Sie personalisierte Nachrichten an den Knoten senden, die nicht mit KNX-Geräten verbunden sind. <br/>
Auf der Beispielseite wird die Verwendung des Knotens erläutert. <br/>

- **Gateway**

> KNX-Gateway ausgewählt. Es ist auch möglich, kein Gateway auszuwählen. In diesem Fall werden nur eingehende Nachrichten an den Knoten berücksichtigt.


- **Name**

> Name des Knoten.

- **Starttyp des Alarmierungszyklus**

> Hier können Sie das Ereignis auswählen, bei dem der Beginn des Sendens von Nachrichten von alarmierten Geräten übersprungen wird.

- **Intervall zwischen jedem MSG (in Sekunden)**

> Intervall zwischen jeder ausgehenden Nachricht vom Knoten.

## Zu überwachende Geräte

Hier können Sie Geräte zur Überwachung hinzufügen. <br/>
Geben Sie den Gerätenamen oder die Gruppenadresse ein. <br/>

- **Bei Verbindung/Wiederverbindung je Gerät-Wert lesen**

> Bei Verbindung/Wiederverbindung, alle Geräte der Liste werden gelesen und der Wert je Gerät wird aktualisiert.

- **ADD Button**

> Fügen Sie der Liste eine Zeile hinzu.

- **Geräte Liste**

> Das erste Feld ist die Gruppenadresse (Sie können aber auch einen beliebigen Text eingeben, den Sie für eingehende Nachrichten verwenden können, siehe Beispielseite), das zweite ist der Gerätename **(MAX 14 BUCHSTABE)**, das dritte ist der lange Gerätename.

- **Entferne Button**

> Entfernt ein Gerät aus der Liste.



<br/>
<br/>

## MSG AUS DEM NODE

PIN1: Der Knoten sendet in auswählbaren Intervallen eine MSG für jedes alarmierte Gerät.<br/>
PIN2: Der Knoten gibt eine eindeutige MSG aus, die alle alarmierten Geräte enthält.<br/>
PIN3: Der Knoten sendet nur das letzte alarmierte Gerät.<br/>

**PIN1**


```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // Die Anzahl der alarmierten Geräte
    "devicename":"Badezimmer Fenster",
    "longdevicename":"Badezimmer Nordseite Fenster",
    "payload":true
}

```

**PIN2**


```javascript

msg = {
    "topic":"door, 0/0/11, 0/1/2, 0/0/9",
    "devicename":"Tuer, Applique soggioWohnzimmerrno, Applique2 Wohnzimmer, Licht studio",
    "longdevicename":"Main Tuer, Applique recht Wohnzimmer, Applique links Wohnzimmer, Licht links studio",
    "count":4,
    "payload":true
    }

```

**PIN3**


```javascript

msg = {
    "topic":"0/1/12",
    "count":3, // Die Anzahl der alarmierten Geräte
    "devicename":"bath Fenster",
    "longdevicename":"Bath Nord Fenster",
    "payload":true
}

```

Ausgehende Nachricht, wenn alle Geräte in Ruhe sind

**PIN1, PIN2, PIN3**


```javascript

msg = {
    "topic":"",
    "count":0,
    "devicename":"",
    "longdevicename":"",
    "payload":false
}

```

<br/>
<br/>

## MSG IN DEN NODE


```javascript

msg.readstatus = true

```

Alle Geräte der Liste werden gelesen und der Wert wird aktualisiert.


```javascript

msg.start = true

```

Der Sendezyklus aller alarmierten Geräte beginnt. Der Zyklus endet mit dem zuletzt alarmierten Gerät. Senden Sie diese eingehende Nachricht erneut, um den Zyklus zu wiederholen.

<br/>

**Benutzerdefinierte Gerätewarnung** <br/>

Um den True/False Wert eines benutzerdefinierten Geräts zu aktualisieren, können Sie diese eingehende MSG senden


```javascript

msg = {
    "topic":"door",
    "payload":true // Oder false, um die Warnung für dieses Gerät zurückzusetzen
}

```

<br/>

## BEISPIEL

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleAlerter">CLICK HERE FOR THE EXAMPLE</a>

<br/>
<br/>
<br/>