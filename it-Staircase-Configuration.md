# Scala temporizzata

Il nodo **Scala temporizzata** replica il classico timer delle luci di pianerottolo utilizzando indirizzi di gruppo KNX. Quando la GA di impulso riceve un fronte attivo la lampada viene accesa, parte il conto alla rovescia e (se configurato) viene emesso un preavviso prima dello spegnimento. Sono disponibili funzioni di override manuale, blocco e generazione di eventi verso il flow di Node-RED.

## Indirizzi di gruppo

| Funzione | Proprietà | Note |
| -- | -- | -- |
| Impulso | `Trigger GA` (`gaTrigger`) | Il valore 1 avvia/estende il timer. Se abilitato il valore 0 interrompe subito il ciclo. |
| Uscita | `GA uscita` (`gaOutput`) | Pilota l’attuatore (default DPT 1.001). |
| Stato | `GA stato` (`gaStatus`) | Replica lo stato della scala e il flag di preavviso. Facoltativa. |
| Override | `GA override` (`gaOverride`) | Mantiene la luce accesa fintanto che vale 1 e sospende il timer. |
| Blocco | `GA blocco` (`gaBlock`) | Evita nuove attivazioni e, se richiesto, spegne l’uscita. |

## Timer

* **Durata timer** definisce il tempo base in secondi.
* **Nuovo impulso** stabilisce se riavviare il timer, estendere il tempo residuo oppure ignorare l’impulso.
* **Il valore 0 annulla** permette di spegnere manualmente la luce inviando 0 sulla GA di impulso.
* **Quando è bloccato** decide se spegnere l’uscita o mantenerne lo stato corrente quando arriva il blocco.

## Preavviso

Attivando il preavviso si può avvisare dell’imminente spegnimento:

* *Attiva GA stato* – la GA di stato viene commutata.
* *Lampeggia l’uscita* – l’attuatore viene spento/acceso per la durata indicata.

## Eventi

Con l’opzione *Emetti eventi* il nodo invia messaggi JSON (trigger, extend, prewarn, timeout, manual-off, override, block) contenenti tempo residuo, stato, override e blocco. Utile per dashboard o log.

## Suggerimenti

* L’override è comodo per pulizie o manutenzione.
* Il blocco permette di disattivare rapidamente l’automatismo in caso di guasto.
* Evitare il lampeggio se l’attuatore non supporta commutazioni rapide.
