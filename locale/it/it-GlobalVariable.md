<!-- <img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/simple2.png" width="40%"><br/> -->
## IMPOSTAZIONI DEL NODO VARIABILE GLOBALE

<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/usa-today.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/de-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/germany.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/it-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/italy.png"/></a>
<a href="https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/cn-GlobalVariable"><img src="https://raw.githubusercontent.com/Supergiovane/node-red-contrib-knx-ultimate/master/img/wiki/flags/cn.png"/></a>

- **Gateway**

> Gateway KNX selezionato.

- **Nome variabile**

> Nome della variabile globale. Verranno create 2 variabili con questo nome, una con suffisso _READ (per la lettura degli indirizzi di gruppo) e l'altra con suffisso _WRITE (per la scrittura degli indirizzi di gruppo). Per esempio, se il nome della variabile è "KNXGlobalContext", vengono create le 2 variabili KNXGlobalContext_READ e KNXGlobalContext_WRITE. Poichè la variabile globale è visibile da tutti i nodi (anche quelli non KNX-Ultimate), per ragioni di sicurezza, imposta un nome diverso da quello di default. Clicca il link di esempio in fondo alla pagina.

```javascript
// Proprietà della variabile, sia in lettura che in scrittura
{
    address : "0/0/1",
    dpt: "1.001", 
    payload: true
}

```


- **Esponi come variabile globale**

> Scegli se e come vuoi esporre la variabile globale. Se non intendi scrivere sul BUS KNX, per sicurezza, lascia "sola lettura.

- **Intervallo scrittura su BUS**

> Il nodo controlla la variabile con suffisso _WRITE ad intervalli regolari per scrivere sul bus KNX. Scegli l'intervallo che preferisci.

<br/>

**ESEMPIO**
> [Read and Write variable](https://github.com/Supergiovane/node-red-contrib-knx-ultimate/wiki/SampleGlobalContextNode)