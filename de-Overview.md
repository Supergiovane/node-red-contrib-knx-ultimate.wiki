![Logo](https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/logo-big.png)


Dieser Knoten verwendet die Bibliothek knx.js, um eine Operation zum KNX-Bus durchzuführen und ein Telegramm vom KNX-Bus zu lesen.
Dazu ist ein KNX ETH Router obligatorisch. Wenn Sie hier sind, haben Sie wahrscheinlich bereits einen und Sie haben wahrscheinlich bereits andere knx-Knoten von npm ausprobiert.
Ich hoffe, Ihnen gefällt dies, denn ich habe große Anstrengungen unternommen, um das zu tun, was ich wirklich brauchte, einen kopier- / einfügefreundlichen Knoten mit vielen Funktionen und der Möglichkeit, die exportierten ETS-CSV-Gruppenadressen zu verwenden.
In der Navigationsleiste können Sie die gewünschte Wiki-Seite auswählen.

## Highlights

<details> <summary> Standalone oder mit ETS-exportierter Datei im CSV- oder ESF-Format (ETS Inside Friendly) </ summary>

Sie können Ihre eigene Gruppenadresse, Ihren Datenpunkt und Ihren Gerätenamen festlegen oder die Liste der ETS-Gruppenadressen importieren und Datenpunkt und Gerätenamen automatisch eingeben lassen, während Sie die Gruppenadresse eingeben.

</details>
<details> <summary> Helfer füllen </ summary>

Wenn Sie Ihre ETS-CSV-Datei importieren, geben Sie einfach die Gruppenadresse oder den Gerätenamen in das Textfeld Gruppenadresse ein. Eine Liste möglicher Übereinstimmungen wird angezeigt. Wählen Sie einfach ein Element in der Liste aus und lassen Sie Datenpunkt und Gerätenamen automatisch ausfüllen. Sie können dann die automatisch ausgefüllten Felder akzeptieren oder ändern.

</details>
<details> <summary> Automatisches Codieren / Dekondieren von KNX-Datagrammen </ summary>

Übergeben Sie einfach eine normale Nutzlast an den Knoten (true, false, eine Zeichenfolge oder eine beliebige Zahl) und empfangen Sie einfach eine normale Nutzlast (true, false, eine Zeichenfolge oder eine beliebige Zahl), die Sie in Ihrem Flow verwenden können.

</details>
<details> <summary> Doppelte Persönlichkeit </ summary>

Der Knoten kann als einzelnes Gerät fungieren (z. B. mit der Gruppenadresse 0/0/1) oder als universeller Knoten verwendet werden, der alle vom KNX-Bus kommenden Nachrichten abfängt (in diesem Fall gibt der Knoten eine umfassende Nachricht an den Datenfluss aus , enthält Gruppenadresse, Gerätenamen, automatisch dekodierte Nutzdaten und andere nützliche Informationen). Der Knoten kann auch als universeller KNX-Absender fungieren (Sie können eine Nachricht an den Knoten übergeben, die die Zielgruppenadresse, den Datenkontontyp und die Nutzdaten enthält).

</details>
<details> <summary> Emuliert ein echtes KNX-Gerät </ summary>

Sie können den Knoten verwenden, um ein phisisch nicht vorhandenes KNX-Gerät zu emulieren. Der Knoten verhält sich genau wie ein normales KNX-Gerät und reagiert auch auf Leseanforderungen, die vom KNX-Bus kommen, indem er den aktuellen Nutzlastwert an den KNX-Bus sendet.

</details>
<details> <summary> Anpassbare Statusanzeige </ summary>

Sie können auswählen, was im Status angezeigt werden soll (die Zeile unter dem Knoten). Sie können beispielsweise auswählen, ob der aktuelle Nutzlastwert und die zuletzt geänderte Zeit oder auch der Gerätename angezeigt werden sollen.

</details>
<details> <summary> Selbstschutz </ summary>

Der Knoten schützt dich vor dir. [Knotenschutz] (https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

</details>
<details> <summary> Eingebauter RBE-Eingabe- / Ausgabefilter </ summary>

Sie können auswählen, ob es aktiviert oder deaktiviert werden soll. Wenn aktiv, reagiert der Knoten nur, wenn die Nutzlast vom KNX-Bus oder von der Eingangsnachricht geändert wird.

</details>
<details> <summary> Automatischer KNX-Schnittstellentyp </ summary>

Volle Unterstützung für IP-Schnittstellen sowie für IP-Router. Aufgrund der einfachen Einrichtung und Stabilität in einer großen Umgebung wird die Verwendung von IP-Routern empfohlen.

</details>
<details> <summary> Alte Schnittstellen freundlich </ summary>

Die Option "ACK unterdrücken" unterstützt die Kompatibilität mit alten IP-Schnittstellen wie der IP-Schnittstellen-Firmware SWG1 148-1AB22 von Siemens usw.

</details>
<details> <summary> Granulare Optionen </ summary>

Der Knoten ist sehr einfach "out of the box" zu verwenden, aber Sie können ihn plasmatisieren, um jedes gewünschte Ziel zu erreichen.

</details>
<details> <summary> WATCHDOG-Knoten für KNX-Sicherungsverbindung und Benachrichtigung </ summary>

Sie können den Zustand Ihrer KNX-Busverbindung überprüfen und auf einen anderen KNX / IP-Router umschalten, wenn der primäre Server ausfällt.

</details>
<details> <summary> WATCHDOG-Knoten zum Ändern der KNX-Gateway-Konfiguration im laufenden Betrieb </ summary>

Ändern Sie programmgesteuert die IP, den Port usw. der KNX / IP-Schnittstelle oder des Routers über msg.

</details>
<details> <summary> ACTIVE DEVELOPED </ summary>

Ich persönlich benutze meinen Knoten zu Hause, daher habe ich mich sehr bemüht, ihn zu entwickeln, und ich reagiere sehr schnell auf Ihre "Github-Probleme"

</details>



<br/>

### ARBEITEN MIT DER ETS CSV-DATEI
Anstatt für jede zu steuernde Gruppenadresse einen knx-ultimativen Knoten zu erstellen, können Sie Ihre ETS-CSV-Gruppenadressen-Datei importieren.
Dank dessen wird der knx-ultimative Knoten, auf dem Sie ** Alle Gruppenadressen abhören ** ausgewählt haben, zu einem universellen Eingabe- / Ausgabeknoten, der alle Datenpunkte, Gruppenadressen und den Gerätenamen kennt (z. B. Wohnzimmerlampe). Senden Sie die Nutzdaten einfach an den knx-Ultimate-Knoten, und er codiert sie mit dem richtigen Datenpunkt und sendet sie an den Bus. Wenn der knx-Ultimate-Knoten ein Telegramm vom Bus empfängt, gibt er ebenfalls eine rechtsdecodierte Nutzlast unter Verwendung des in der ETS-Datei angegebenen Datenpunkts aus.
> Sie können mit einer Mischung aus knx-ultimativen Knoten arbeiten, von denen einige ** Alle Gruppenadressen abhören ** aktiviert haben und andere nicht. Du bist absolut frei! Sehen Sie dieses Youtube-Video,

<a href="https://youtu.be/I32_qG7yhFc"><img src='https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/yt.png' width='60%'></a>

