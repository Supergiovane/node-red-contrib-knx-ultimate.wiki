![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)

KNX-Ultimate ermöglicht die Steuerung einer KNX Installation mittels node-red. Dazu ist ein KNX - IP Router zwingend erforderlich. Wenn Sie auf diese Seite gestoßen sind, besitzen Sie wahrscheinlich bereits einen und werden andere KNX Knoten ausprobiert haben.

Ich hoffe, Sie finden gefallen an KNX–Ultimate und wissen meine unternommene Anstrengung zu schätzen, um dieses Projekt zu realisieren. 
Mit KNX–Ultimate bekommen Sie einen kopier- und einfügefreundlichen Knoten mit vielen Funktionen und der Möglichkeit, exportierte ETS-CSV-Gruppenadressen zu verwenden.


## Funktionsumfang

<details> <summary> Standalone oder mit ETS-exportierter Datei im CSV- oder ESF-Format (ETS Inside Friendly)</ summary>

Sie können Ihre eigene Gruppenadresse, Ihren Datenpunkt und Ihren Gerätenamen festlegen oder die Liste der ETS-Gruppenadressen importieren und Datenpunkt sowie Gerätenamen automatisch vervollständigen lassen, während Sie die Gruppenadresse eingeben.

</details>
<details> <summary> Automatische Hilfestellung und Unterstützung </ summary>

Wenn Sie Ihre ETS-CSV-Datei importieren, geben Sie einfach die Gruppenadresse oder den Gerätenamen in das Textfeld Gruppenadresse ein. Eine Liste möglicher Übereinstimmungen wird angezeigt. Wählen Sie einfach ein Element aus der Liste und lassen Sie Datenpunkt und Gerätenamen automatisch ausfüllen. Sie können dann die automatisch ausgefüllten Felder akzeptieren oder ändern.

</details>
<details> <summary> Automatische Codierung/Decodierung von KNX Telegrammen </ summary>

Einfaches Senden und Empfangen eines Payload (true, false, Zeichenfolge oder beliebige Zahl), welche in Ihrem Flow weiterverwendet werden können.

</details>
<details> <summary> Mehrfachfunktion </ summary>

Der Knoten kann als einzelnes Gerät arbeiten (z. B. mit der Gruppenadresse 0/0/1) oder als universeller Knoten verwendet werden, welcher alle vom KNX-Bus kommenden Nachrichten empfängt (in diesem Fall gibt der Knoten eine umfassende Nachricht an den Datenfluss aus, enthält Gruppenadresse, Gerätenamen, automatisch dekodierte Nutzdaten und andere nützliche Informationen). Der Knoten kann auch als universeller KNX-Absender fungieren (Sie können eine Nachricht an den Knoten übergeben, die die Zielgruppenadresse, den Datentyp und die Nutzdaten enthält).

</details>
<details> <summary> Emulator für KNX Geräte </ summary>

Sie können den Knoten verwenden, um ein physisch nicht vorhandenes KNX-Gerät zu emulieren. Der Knoten verhält sich genau wie ein normales KNX-Gerät und reagiert auch auf Leseanforderungen, die vom KNX-Bus kommen, indem er den aktuellen Nutzlastwert an den KNX-Bus sendet.

</details>
<details> <summary> Anpassbare Statusanzeige </ summary>

Sie können auswählen, welche Informationen im Status angezeigt werden sollen. Unteranderem der aktuelle Nutzlastwert und die zuletzt geänderte Zeit oder auch der Gerätename.

</details>
<details> <summary> Selbstsicherung </ summary>

Der Knoten schützt sich vor sich selbst [Knotenschutz] (https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

</details>
<details> <summary> Eingebauter RBE-Eingabe- / Ausgabefilter </ summary>

Diese Funktion kann aktiviert oder deaktiviert werden. Im aktiven Zustand reagiert der Knoten nur, wenn die Nutzlast vom KNX-Bus oder von der Eingangsnachricht geändert wird.

</details>
<details> <summary> Automatische Erkennung des KNX-Schnittstellentyps </ summary>

Volle Unterstützung für IP-Schnittstellen sowie für IP-Router. Aufgrund der einfachen Einrichtung und Stabilität, vorallem in Anlagen größeren Umfangs, wird die Verwendung von IP-Routern empfohlen.

</details>
<details> <summary> Unterstützung alter Schnittstellen </ summary>

Die Option "ACK unterdrücken" unterstützt die Kompatibilität mit alten IP-Schnittstellen wie der IP-Schnittstellen-Firmware SWG1 148-1AB22 von Siemens usw.

</details>
<details> <summary> Einfache Handhabung </ summary>

Dieser Knoten ermöglicht eine einfache Umsetzung ihrer Anforderungen. Installieren und losstarten, somit kann fast jede gewünschte Funktion realisiert werden.

</details>
<details> <summary> Watchdog Knoten – für eine KNX Backupverbindung </ summary>

Sie können den Zustand Ihrer KNX-Busverbindung überwachen und falls notwendig, auf einen anderen KNX / IP-Router umschalten z.b. bei einem Ausfall des primären Servers.

</details>
<details> <summary> Watchdog Knoten - zum Ändern der KNX-Gateway-Konfiguration im laufenden Betrieb </ summary>

Ändern Sie programmgesteuert die IP Adresse, den Port usw. der KNX / IP-Schnittstelle oder des Routers über msg.

</details>

<br/>

### ARBEITEN MIT DER ETS CSV ODER ESF DATEI
Anstatt für jede zu steuernde Gruppenadresse einen KNX-Ultimate Knoten zu erstellen, können Sie Ihre ETS-CSV-Gruppenadressen-Datei importieren. Damit, und der Funktion “alle Gruppenadressen überwachen”, wird der KNX-Ultimate Knoten zu einem universellen Eingabe und Ausgabeknoten. Erkannt werden alle Datenpunkte, Gruppenadressen und Gerätenamen (z. B. Wohnzimmerlampe). Senden Sie die Nutzdaten einfach an den KNX-Ultimate Knoten, dieser codiert sie mit dem richtigen Datenpunkt und sendet sie an den Bus. 
Wenn der KNX-Ultimate Knoten ein Telegramm vom Bus empfängt, gibt dieser ebenfalls eine decodierte Nutzlast unter Verwendung des in der ETS-Datei angegebenen Datenpunkts aus.

> Sie können mit mehreren KNX-Ultimate Knoten arbeiten, von denen einige **Alle Gruppenadressen abhören** aktiviert haben und andere nicht. Du bist absolut frei! Sehen Sie dieses Youtube-Video, <a href="https://youtu.be/egRbR_KwP9I"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

