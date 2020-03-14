# FAQ E RISOLUZIONE DEI PROBLEMI

*Prima di tutto, grazie per acer scelto uno dei miei nodi! Ho lavorato molto su questo progetto e spero che apprezzerai i miei sforzi nell'offrire il mio lavoro a tutti gli utenti. <br/>
Se sei qui, vuol dire che è probabile che tu abbia dei problemi. Mi dispiace. <br/> **Non preoccuparti e rilassati**, scopriremo qual è il tuo problema, perchè **knx-ultimate FUNZIONA**, ha  migliaia di installazioni nel mondo e l'ho installato anche per la mia casa. Quindi, per favore segui le FAQ e se hai ancora problemi, contattami.*

<details><summary>IL NODO NON FUNZIONA</summary>

#### Segui questa checklist

- Hai creato il [nodo di configurazione Gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-1.-Gateway-configuration) con l'IP e la porta che puntano al tuo KNX / Router / interfaccia IP?
- Se disponi di un **router KNX/IP**, devi inserire il campo **Host**, l'indirizzo IP KNX multicast **224.0.23.12** e la porta **3671**
- Se hai un'**interfaccia KNX/IP**, devi inserire nel campo **Host**, l'indirizzo IP dell'interfaccia, ad esempio **192.168.1.22** e la porta **3671**
- Se hai **due o più interfacce Ehternet** (come il Raspberry PI), specifica l'interfaccia Ethernet da utilizzare nel [nodo di Configurazione gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-1.-Gateway-configuration) o disabilita totalmente l'interfaccia WIFI.
- Utilizzare solo router KNX/IP certificati (preferibili) o interfacce KNX/IP. Non utilizzare dispositivi "tutto in uno" o proxy o dispositivi che, oltre ad altre funzioni, facciano anche il routing KNX/IP. Una connessione stabile tra **LAN e KNX è la cosa più importante** e deve funzionare. Spendi qualcosa in più per un Router KNX/IP e non te ne pentirai.
- Se si dispone di **un'interfaccia IP**, prova a disabilitare l'ACK selezionando *Sopprimi richieste ACK* nel [nodo di Configurazione gateway](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-1.-Gateway-configuration).
- Segui il punto **POSSO RICEVERE SOLO TELEGRAMMI, MA NON INVIARLI - O VICE VERSA** 
- Se stai eseguendo Node-Red in un container (o una VM), **ritarda l'avvio di node-red, dopo l'avvio del container**. Alcuni utenti segnalano che la scheda Ethernet è ancora inattiva all'avvio di node-red. Puoi prove arrestando manualmente node-red, disabilitando l'avvio automatico di node-red all'avvio, riavviare il contenitore, attendere 2-3 minuti e avviare manualmente node-red. Se KNX-Ultimate funziona, il problema è quello.

</details>

<details><summary>DOPO UN PO', IL NODO SMETTE DI FUNZIONARE</summary>

#### Segui questa checklist

- Leggi le faq **IL NODO NON FUNZIONA**.
- Controlla ed eventualmente **disabilita la protezione DDOS o la protezione da UDP flood sui tuoi switch/router. Questo come regola generale. In caso contrario, i pacchetti UDP KNX potrebbero venir bloccati.
- Prova a collegare **direttamente** il tuo router / interfaccia KNX/IP e il tuo PC con node-red.
- Se hai un'interfaccia KNX/IP economica, specialmente se si tratta di un dispositivo "all in onde", può bloccarsi. Consiglio di acquistare un vero router KNX/IP.
- Se usi un'interfaccia KNX/IP, assicurati di non aver raggiunto il limite massimo di connessione (consulta il manuale utente dell'interfaccia KNX/IP). **Preferisci sempre i router KNX / IP**, che non hanno limiti di connessione.
</details>

<details><summary>POSSO RICEVERE SOLO TELEGRAMMI, MA NON INVIARLI - O VICE VERSA</summary>

#### Segui questa checklist

La tua interfaccia KNX/IP potrebbe avere il filtro sugli indirizzi di gruppo o indirizzi fisici.

- Controlla in ETS se il router ha il filtro abilitato. Se sì, consenti **l'inoltro** in tutte le pagine di configurazione del tuo router KNX o modifica l'indirizzo fisico del nodo di configurazione knx-ultimate in base alle tabelle dei filtri del router.
- Se usi **knxd**, controlla le tabelle di filtro e modifica di conseguenza l'indirizzo fisico del nodo di configurazione KNX.

</details>

<details><summary>VALORI ERRATI DAL NODO</summary>

#### Segui questa checklist

- Assicurati di utilizzare il datapoint corretto. Ad esempio, per la temperatura, utilizzare 9.001
- Se possibile, importa il file csv ETS nel nodo di configurazione del gateway. Avrai sempre i Datapoints giusti!
- Assicurati di non avere due o più nodi knx-ultimate, con **lo stesso indirizzo di gruppo** ma **diverso Datapoint**.

</details>

<details><summary>SE INVIO UN MESSAGGIO A UN NODO DA NODE-RED, ALTRI NODI NEI FLOWS CHE HANNO LO STESSO INDIRIZZO DI GRUPPO, NON RICEVONO/NON REAGISCONO A QUESTO MESSAGGIO</summary>

#### Questo accade se usi una connessione tunneling/unicast, come fanno ad esempio le interfacce KNX/IP o knxd.

- Abilita il **Echo messaggi inviati su tutti i nodi con lo stesso indirizzo di gruppo** nel nodo di configurazione del gateway, sotto le opzioni avanzate.
</details>

<details> <summary>FUNZIONA CON ROUTER/INTERFACCE KNX "SECURE"? </summary>

#### Segui questa lista di controllo

Secure IP Router/Interfaces non funzionano se impostate su "sicure". Funzionano, invece, se si consentono connessioni non sicure al router.

- Assicurati di disabilitare il routing sicuro o di consentire connessioni non sicure.
- Se hai paura di poter essere hackerato, puoi utilizzare una seconda scheda Ethernet, collegando direttamente la macchina node-red al tuo router/interfaccia KNX con un cavo LAN dedicato. Nel nodo di configurazione del gateway, cambia l'opzione **Utilizza l'interfaccia locale** e seleziona l'interfaccia che è collegata direttamente al gateway KNX/IP.
- La connessione sicura verrà implementata, un giorno, forse molto lontano.

</details>

<details> <summary>SI ATTIVA LA FLOOD PROTECTION, CHE CAVOLO E'? </summary>

#### Segui questa lista di controllo

La protezione da Flood Protection evita che l'interfaccia utente node-red smetta di rispondere, a causa di una quantità troppo elevata di messaggi inviati al pin di input del nodo, in un intervallo di tempo specificato di 1 secondo.<br/>
Il numero massimo di msg che è possibile inviare a un nodo è 120 al secondo. <br/>
[Vedi qui](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it--Protections)

- Correggi il tuo flow. Invia meno messaggi al nodo o usa un nodo **delay**.
- Utilizza il filtro RBE per eliminare i messaggi con un payload uguale al payload corrente.

</details>

<details> <summary>HO IMPORTATO IL FILE DI ETS MA CI SONO AVVERTENZE SUI DATAPOINTS </summary>

#### Segui questa lista di controllo

In un'installazione ETS, l'impostazione di Datapoints è obbligatoria, almeno se vuoi essere un *professionista*.<br/>
Con i Datapoints, tutti i tuoi dispositivi di visualizzazione e controllo sanno come gestire i telegrammi e come eseguire una corretta decodifica dei valori. <br/>
Vedrai che TUTTI i dispositivi, i software di controllo, i sistemi di visualizzazione e tutto il mondo KNX hanno bisogno di Datapoints, quindi perché non ringraziare knx-ultimate, per averti costretto a sistemare finalmente la tua installazione ETS, che aspetta da così tanto tempo di essere sistemata? :-) <br/>

- Metti una cuffia in testa, con buona musica, apri ETS e inizia ad aggiungere datapointss.
- Oppure ... importa il file csv ETS selezionando l'opzione **Se l'indirizzo di gruppo non ha datapoint**, su **Importa con un finto datapoint 1.001 (Non raccomandato)**.

</details>

<details> <summary> PARTECIPA LA PROTEZIONE CIRCOLARE DI RIFERIMENTO. CHE COSA È L'INFERNO? </summary>

#### Segui questa lista di controllo

La protezione circolare di riferimento evita che l'interfaccia utente rossa del nodo non risponda e che l'installazione di KNX venga inondata, disabilitando due nodi con lo stesso link di indirizzo di gruppo insieme. <br/>
Ad esempio, se si collega il pin ** output ** di un nodo con indirizzo di gruppo 0/1/1, al ping ** input ** di un altro nodo con lo stesso indirizzo di gruppo 0/1/1, la protezione verrà entra. <br/>
[Vedi qui] (https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/-Protections)

- Rivedi il tuo flusso. Stacca i due nodi identici o cerca qualcosa tra di loro, fungendo da "moderatore".
- Utilizzare il filtro RBE per eliminare i messaggi con un payload uguale al payload del nodo corrente.

</details>

<details> <summary> SONO ANCORA UN PROBLEMA </summary>

#### Usa uno dei canali di seguito per raggiungermi (preferisco mai gitHub)

- Apri un problema su [Github] (https://github.com/Supergiovane/node-red-contrib-knx-ultimate/issues). Ogni volta che apri un problema, ricevo un'email e posso risolverlo immediatamente.
- Inviami un PM su [Knx-User-Forum] (https://knx-user-forum.de). Sono qui come TheMax74. Mein Deutsch è così gentile, daher bitte auf Englisch schreiben!

</details>

Ora che il problema è stato risolto, puoi [! [Donare tramite PayPal] (https://img.shields.io/badge/Donate-PayPal-blue.svg?style=flat-square)] (https: // www.paypal.me/techtoday) e <a href="http://eepurl.com/gJm095" target="_blank"> iscriviti al mio canale </a>, per le ultime notizie e lavori in corso sui miei nodi, niente spam, niente pubblicità. Sono uno sviluppatore di github, non un commerciante.
