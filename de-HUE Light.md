<p> Mit diesem Knoten können Sie Ihr Philips -Farbton und gruppierte Lichter steuern und auch die Zustände dieses Lichter

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |
|Name |Farbtöne oder Farbtöne gruppiert zu werden.Die durchschnittlichen Lichter und Gruppen werden beim Tippen angezeigt

<br/>

** Optionen **

Hier können Sie die KNX -Adressen auswählen, die mit den Befehlen/Zuständen von Avaable Hue Light verknüpft werden sollen. <br/>
Tippen Sie in das Feld GA, die Name oder die Gruppenadresse Ihres KNX -Geräts, die avabaren Geräte werden beim Eingeben angezeigt.

**Schalten**
| Eigenschaft | Beschreibung |
|-|-|
|Kontrolle |Diese GA wird verwendet, um das Hue -Licht über einen booleschen KNX -Wert true/false | ein-/auszuschalten
|Status |Verknüpfen Sie dies mit der Switch -Statusgruppe des Lichts |

<br/>

** dim **
| Eigenschaft | Beschreibung |
|-|-|
|Kontrolle dim |Relativ dunkel das Farbtonlicht.Sie können die Dimmgeschwindigkeit auf der Registerkarte ** _ Verhalten _ ** festlegen.|
|Kontrolle % |Ändert die Helligkeit des absoluten Farbtonlichts (0-100%) |
|Status % |Verknüpfen Sie dies mit der Helligkeitsstatus der Helligkeitszustand KNX -Gruppenadresse |
|Dim Speed ​​(MS) |Die Dimmgeschwindigkeit in Millisekunden.Dies gilt für das ** Licht ** und auch für die ** einstellbaren weißen ** Dimm -Datenpunkte.Es wurde von 0% bis 100% berechnet.|
|Min Dim Helligkeit |Die Mindesthelligkeit, die die Lampe erreichen kann.Wenn Sie beispielsweise das Licht dimmen, hört das Licht auf, an der angegebenen Helligkeit %zu dimmen.|
|Maximale Helligkeit |Die maximale Helligkeit, die die Lampe erreichen kann.Wenn Sie beispielsweise das Licht dimmen, hört das Licht auf, an der angegebenen Helligkeit %zu dimmen.|

<br/>

** Abstimmbares Weiß **
| Eigenschaft | Beschreibung |
|-|-|
|Kontrolle dim |Ändert die weiße Temperatur des Farbtonlichts unter Verwendung von DPT 3.007 -Dimmen.Sie können die Dimmgeschwindigkeit in der Registerkarte ** _ Verhalten einstellen. |
|Kontrolle % |Ändert die weiße Temperatur des Farbtonlichts unter Verwendung des DPT 5.001.Ein Wert von 0 ist voll warm, ein Wert von 100 ist voll kalt
|Status %|Die Beleuchtungsstatusgruppenadresse.DataPoint ist 5,001 Absolutwert.0 ist voll warm, 100 ist voll kalt. |
|Kontrolle Kelvin |** DPT 7.600: ** Setzen Sie die Temperatur des Farbtonlichts in Kelvin -Grad ein, wobei der KNX -Bereich von 2000 bis 6535 verwendet wird. Dieser Bereich wird dann in Mirek transformiert.Bitte beachten Sie, dass die Konvertierung aufgrund der Umwandlung von KNX RGB oder Kelvin -Grad bis Hue -Mirek -Grad einen geringfügigen Änderungen des Kelvin -Grad -Wertes erzeugen kann.
|Status Kelvin |** DPT 7.600: ** Erhalten Sie die Temperatur des Farbtonlichts in Kelvin -Grad unter Verwendung des KNX -Bereichs von 2000 bis 6535. Dieser Bereich wird dann in Kelvin -Grad transformiert.Bitte beachten Sie, dass die Konvertierung aufgrund der Umwandlung von KNX -RGB oder Kelvin -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Grad -Wert geringfügig zu leichten Änderungen vornehmen kann.|
|Dim Dim Direction |Umdreht die schwache Richtung.|
<br/>

** RGB/HSV **
| Eigenschaft | Beschreibung |
|-|-|
|** RGB -Abschnitt ** ||
|Kontrolle RGB |Dieser Befehl wird verwendet, um die Farbe des Farbtonlichts zu ändern.Der akzeptierte Datenpunkt ist RGB Triplet (R, G, B).Der Knoten kümmert sich um die Farbkorrektur der Vielzahl.Sobald Sie ein Farbknx Telegran schicken, schaltet sich das Licht ein und setzt Farbe und Helligkeit, die aus der menschlichen Wahrnehmung der Helligkeit abgeleitet ist.Sobald Sie ein KNX -Telegramm mit R, G, B auf Null senden, schaltet sich das Licht aus |
|Status RGB |Die Farbstatus -Gruppenadresse des Lichts.Der akzeptierte Datenpunkt ist RGB Triplet (R, G, B) |
|** HSV -Abschnitt ** ||
|Farbe H dim |Fahren Sie durch den HSV -Chromatischen Kreis (HUE) mit DPT 3.007 DIMP.Sie können die Dimmgeschwindigkeit in der Registerkarte ** _ Verhalten einstellen. |
|Status H %|Status des HSV -chromatischen Kreises. |
|Steuerung S dim |Ändert die Farbsättigung des Lichts unter Verwendung von DPT 3.007 -Dimmen.Sie können die Dimmgeschwindigkeit in der Registerkarte ** _ Verhalten einstellen. |
|Status S %|Die Lichtsättigungsstatus -Gruppenadresse der Lichtfarb
|Dim Speed ​​(MS) |Die Dimmgeschwindigkeit in Millisekunden von unten nach oben.|
                                                              
Verwenden Sie die Standardsteuerung der Registerkarte ** Dim **, um die "V" (Helligkeit) des HSV zu steuern.


<br/>

** Effekte **
| Eigenschaft | Beschreibung |
|-|-|
|Blinzeln |_TREE_ Blink das Licht, _false_ Hör auf zu blinzeln.Blinkt das Licht ein- und aus.Nützlich für die Signalübertragung.Funktioniert mit allen Farbtonlichtern.|
|Farbzyklus |_true_ startzyklus, _false_ Stoppzyklus.Verändert zufällig die Farbe des Farbtonlichts in regelmäßigen Abständen.Arbeitet mit allen Farbtonleuchten mit Farbfunktionen.Der Farbffekt beginnt 10 Sekunden nach dem Set.|

<br/>

**Verhalten**

|Eigenschaft |Beschreibung |
|------------------------------------------ |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Status bei Startup lesen |Lesen Sie den Hue-Lichtstatus bei Node-Red Startup oder Node-Red's vollständige Bereitstellung und senden Sie diesen Status an den KNX-Bus |
|KNX Helligkeitsstatus |Aktualisiert den Status der KNX Hellness Group -Adress, wenn die Farbtonlampe ein-/ausschaltet wird.Die Optionen sind **, wenn Hue -Licht ausgeschaltet ist, 0%senden.Wenn Sie eingeschaltet sind, stellen Sie den vorherigen Wert (Standard -KNX -Verhalten) ** und ** zurück, wie dies (Standard -Hue -Verhalten) **.Wenn Sie KNX Dimmer mit Helligkeitsstatus haben, wie MDT, ist die vorgeschlagene Option ***, wenn Hue -Licht ausgeschaltet ist, 0%.Wenn Sie eingeschaltet haben, stellen Sie den vorherigen Wert wieder her (Standard -KNX -Verhalten) *** |
|Verhalten einschalten |Es setzt das Verhalten Ihrer Lichter beim Einschalten.Sie können aus verschiedenen Verhaltensweisen auswählen. <br/> ** Wählen Sie Farbe: ** Das Licht wird mit der Farbe Ihrer Wahl eingeschaltet.Um die Farbe zu ändern, klicken Sie einfach auf den Farbauswahl (unter der Farbe*Farbe*Kontrolle).Falls Sie die Nachtbeleuchtung aktivieren, wird die Lampe nach dem Ende der Nacht den Farb-/Temperatur-/Helligkeitszustand zum Tageszeit wieder aufgenommen.|
|Nachtbeleuchtung |Es ermöglicht nachts eine bestimmte helle Farbe/Helligkeit.Die Optionen sind die gleichen wie der Tag.Sie können entweder eine Temperatur/Helligkeit oder Farbe auswählen.Eine gemütliche Temperatur von 2700 Kelvin mit einer Helligkeit von 10% oder 20% ist eine gute Wahl für das Nachtlicht des Badezimmers
|Tag/Nacht |Wählen Sie die Gruppenadresse aus, mit der das Tag/Nacht -Verhalten festgelegt wird.Der Gruppenadressenwert ist _true_ if taytime, _false_ If Nighttime.|
|Tag/Nacht -Wert invertieren |Umgeben Sie die Werte der Gruppenadresse von _day/night_.Der Standardwert ist ** deaktiviert **.|
|Status bei Startup lesen |Lesen Sie den Status beim Start und geben Sie das Ereignis bei Startup/Wiederverbindung an den KNX -Bus aus.(Standard "nein") |
|Nachtmodus überschreiben |Sie können den Nachtmodus überschreiben, indem Sie das hier beschriebene Licht manuell schalten: ** Um das Tagesmodus zu wechseln, indem Sie das Ligth schnell ausschalten und dann auf (nur dieses Licht) ** das, was beschrieben wird, und nur auf diesem Licht wirkt.** Wechseln Sie zum Tagesmodus, indem Sie das Ligth und dann auf alle leichten Knoten anwenden) ** wirkt an alle leichten Knoten, indem Sie die Tag/Nacht -Gruppenadresse auf den Tagesmodus festlegen.|
|Knoteneingang/Ausgangsnadeln |Ausblenden oder anzeigen Sie die Eingangs-/Ausgangsnadeln.Die Eingangs-/Ausgangsnadeln ermöglichen es dem Knoten, den MSG -Eingang aus dem Durchfluss zu akzeptieren und die MSG -Ausgabe an den Durchfluss zu senden.Eingabe -MSG muss den Hue -API v.2 -Standards folgen.Dies ist ein Beispiel -MSG, das das Licht einschaltet: <Code> msg.on = {"on": true} </code>.Bitte beachten Sie die Seite [offizieller Hue -API] (§url0§) |

### Notiz

Die Dimmfunktion funktioniert im ** KNX -Modus `start` und` stop` **.Senden Sie zum Dimmen nur ein "Start" KNX -Telegramm.Um nicht mehr zu dimmen, senden Sie ein "Stop" -KNX -Telegramm.Bitte erinnern Sie sich an diese **, wenn Sie Ihre Wall -Swiches -Eigenschaften einstellen.

<br/>

** Home Assistant Export **

|Eigenschaft |Beschreibung |
|------------------------------------------ |----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Yaml |Holen Sie sich die Node -Eigenschaften basierend auf dem YAML -Format des Home Assistant.Durch Bearbeitung der Knoteneigenschaften wird die YAML automatisch erstellt.Sie können es kopieren und in die Konfigurationsdatei "KNX_LIGHTS.YAML" Home Assistant einfügen.Noch nicht implementiert: Wenn Sie den einzelnen Lichtdeskriptor aus der Home -Assistant -Konfigurationsdatei "KNX_LIGHTS.YAML" kopieren und hier einfügen, werden die Relativknoteneigenschaften automatisch festgelegt.|

<br/>