<p> Mit diesem Knoten können Sie sich an eine Hue -Szene über KNX erinnern. </p>

Der Knoten verfügt über 2 Betriebsoptionen: Einfacher Modus und Multi -Modus.
** Einfacher Modus ** ist der einfachste Modus, in dem Sie eine Hue -Szene entweder mit einem Booleschen DataPoint oder einem KNX -Szenendatenpunkt aktivieren können.
** Multi -Modus ** ist die leistungsstärkere, wobei Sie für mehrere KNX -Szenenzahlen mehrere Hue -Szenen aktivieren können.
Tippen Sie in das Feld GA, die Name oder die Gruppenadresse Ihres KNX -Geräts, die avabaren Geräte werden beim Eingeben angezeigt.
Dies funktioniert auch mit dem Feld der Hue -Szene.

**Allgemein**
| Eigenschaft | Beschreibung |
|-|-|
|KNX GW |Wählen Sie das zu verwendende KNX -Gateway |
|Hue Bridge |Wählen Sie die zu verwendende Farbtonbrücke aus |

** Registerkarte "Einzelmodus" **
| Eigenschaft | Beschreibung |
|-|-|
|Hue -Szene |Hue -Szene zu kontrollieren.Die seriablen Szenen werden beim Tippen angezeigt
|Rückruf als |Dies legt den Anrufmodus fest.|

** KNX **
| Eigenschaft | Beschreibung |
|-|-|
|Rückruf |Wählen Sie Ihre Gruppenadresse aus, die zum Erinnern an die Hue -Szene verwendet werden kann.Im Falle von DataPoint 1.x senden Sie _TREE_ an diese Gruppenadresse, um die Szene abzurufen.|
|# |Wählen Sie die KNX -Szenennummer aus.Nur mit DataPoint 18.001 sichtbar.|
|Status |Es ist der Szenenstatus._True_ Wenn die Szene aktiv ist, _false_ Wenn die Szene nicht aktiv ist.|

** Multi -Modus -Registerkarte **
| Eigenschaft | Beschreibung |
|-|-|
|Rückruf |Wählen Sie Ihre Gruppenadresse und Ihren Datenpunkt aus, um das Abrufen der Hue -Szene zu verwenden.|

** Szenenauswahl **

Die Szene -Selektorliste enthält alle Szenen, die für jede KNX -Szenennummer ativiert sind.
Klicken Sie unten in der Liste auf die Schaltfläche <code>+add </code>, um eine Zeile hinzuzufügen.
Klicken Sie ganz rechts in jeder Zeile auf den <code> x </code>, um die Zeile zu löschen.
Ziehen Sie den <code> Toast </code> (das Symbol mit drei Zeilen) ganz links in einer Zeile, um das Element in der Liste neu zu ordnen.

** Verhalten Tab **
| Eigenschaft | Beschreibung |
|-|-|
|Knoteneingang/Ausgangsnadeln |Ausblenden oder anzeigen Sie die Eingangs-/Ausgangsnadeln.Die Eingangs-/Ausgangsnadeln ermöglichen es dem Knoten, den MSG -Eingang aus dem Durchfluss zu akzeptieren und die MSG -Ausgabe an den Durchfluss zu senden.Eingabe -MSG muss den Hue -API v.2 -Standards folgen.Bitte beachten Sie die Seite [offizieller Hue -API] (§url0§) |
