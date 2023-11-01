
<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## LOAD CONTROL SETTINGS

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-LoadControl-Configuration"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

Mit dem Node „Load Control“ kann man die Abschaltung von Verbrauchern (Waschmaschine, Backofen, etc.) automatisch verwalten, wenn die aktuell benötigte Leistung einen definierten Schwellenwert überschritten hat. <br/>
Die Verbraucher werden erst abgeschaltet, nachdem die aktuelle Leistung des Verbrauchers geprüft wurde, um ggf. mehrere Verbraucher gemeinsam abzuschalten. <br/>
Der Node kann u.a. die Verbraucher wieder automatisch aktivieren bzw. zuschalten. <br/>
Der Node schaltet ein oder mehrere Geräte zu einem definierten Zeitpunkt aus, die in einer Reihefolge festgelegt wurden (siehe unten). <br/>


- **Gateway**

> Hier wir das bestehende KNX Gateway angewählt. Es ist aber auch möglich, den Node ohne ein Gateway zu konfigurieren bzw. zu betreiben. In diesem Fall werden nur eingehende Nachrichten / Informationen in der Node berücksichtigt und weiterverarbeitet.


- **Monitor Wh / Anzeige des aktuellen Verbrauchs:**

> Hier wird die Gruppenadresse eingetragen, welche den aktuellen Verbrauch der Anlage (z.B. des Gebäudes) an den KNX Bus sendet.

- **Limit Wh / Leistungsgrenze:**

> Hier wird die maximale Leistung angegeben, welche zur Verfügung steht. Sollte diese Grenze überschritten werden, beginnt der Node damit unten angelegte Verbraucher abzuschalten.

- **Ausschaltverzögerung:(s)**

> Hier wird der Zyklus (s) eingetragen, wie oft der Verbrauch der Anlage überprüft wird, und ggf. unten aufgeführte Geräte ausschaltet werden.


- **Einschaltverzögerung:(s)**

> Hier wird der Zyklus (s) eingetragen, wie oft die aktuelle Gesamtleistung geprüft wird. Bei Bedarf werden Verbraucher wieder zugeschaltet.


## Verwaltung der Verbraucher:

Hier werden Geräte bzw. Verbraucher angelegt, die im Fall von Überlast abgeschaltet werden. <br/>

- **1.Zeile:**
  
> In der ersten Zeile (Control GA) wird die Gruppenadresse und der Name des Verbrauchers, welcher ausgeschaltet werden soll, eingetragen. <br/>
 

- **2.Zeile:**
  
> In der zweiten Zeile kann optional die benötigte Leistung des Gerätes eingetragen werden.
Wenn das Gerät mehr als die angegebene Leistung benötigt, gilt es als eingeschaltet. Würde es weniger Leistung benötigen, gilt es als ausgeschaltet. <br/>


- **Erneute Aktivierung bzw. Einschalten:**
 
> Wenn aktiviert, wird das Gerät oder der Verbraucher nach der oben definierten Einschaltverzögerung wieder eingeschaltet.
 
<br/>
<br/>

## OUTPUT MSG


```javascript

msg = {
  "topic": "Home Total Consumption", // Node Name
  "operation": "Increase Shedding" or "Decrease Shedding" or operation reflecting the input message (disable, enable, reset), // Operation
  "device": "Washing machine", // Device shedded
  "ga": "", // Group address of the shedded device
  "totalPowerConsumption": 3100, // Current power consumption
  "wattLimit": 3000, // Limit you set in the config window
  "payload": 1, // Current shedding stage
}

```

<br/>
<br/>

## INPUT MSG


```javascript
msg.readstatus = true
```

Erzwingt das Lesen der Werte von jedem Gerät aus der obigen Liste vom KNX-BUS.
Der Node macht das selbständig, aber bei Bedarf kann mit "Readstatus" ein erneutes Lesen der aktuellen Werte (W) erzwungen werden.


```javascript
msg.enable = true
```

Aktiviert den Node.


```javascript
msg.disable = true
```

Deaktiviert den Node.


```javascript
msg.reset = true
```

Rücksetzen und alle Verbraucher / Geräte wieder einschalten.

<br/>
<br/>


## SAMPLE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleLoadControl">CLICK HERE FOR THE EXAMPLE</a>

<br/>
<br/>
<br/>