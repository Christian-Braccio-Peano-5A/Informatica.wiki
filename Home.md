# Ripasso per l'interrogazione di informatica

***

## DEFINIZIONE||  
Sono delle collezioni di dati logicamente correlati, organizzati e strutturati. Sono gestiti nelle memorie di massa e utilizzando appositi software 
(indicati col termine DBMS) possono essere gestiti

***

## EFFICIENZA||  
In un DB l'efficienza sarebbe la velocità di elaborazione con la quale si trova un'informazione, specialmente quando si applicano criteri di ricerca.

***

## SICUREZZA||  
	- Sicurezza: impedire che il DB venga danneggiato volontariamente (attacco hacker/fisico) o involontariamente (ops ci sono caduto sopra)
	- Integrità: garantire che le operazioni effettuate (da utenti autorizzati) non provochino una perdita di consistenza di quest'ultimi
	- Consistenza: garantire che i dati immessi siano significative utilizzabili nelle applicazioni dell'azienda

***

## NOTA BENE||  
I DBMS consentono all'utente di allontanarsi dall'hardware e di avvicinarsi al software, cosicchè il software non debba concentrarsi sul lato hardware.

***

## DBMS||  
Il DBMS gestisce gli archivi di dati e dev'essere in grado di:
1) creare nuovi DataBase attraverso il linguaggio DDL (Data Definition Language). Esso inoltre gestisce le tabelle (inserimento, variazione e cancellazione) e le 
   autorizzazioni agli accessi ai permessi (come "solo lettura" ed "inserimento di dati")
2) Facilitare l'utente a gestire i dati (inserimento, variazione e cancellazione) sfruttando il DML (Data Manipulation Language)
3) Estrarre le info interrogando il DB attraverso il QL (Query Language)
4) Effettuare le precedenti operazioni tramite un linguaggio semplice da apprendere

***

## METADATI||  
Tutti i dati che descrivono uno o più dati (contenuti nel dizionario/catalogo dei dati)
Essi sono memorizzati direttamente nel DB, fornendo dunque indipendenza logica dei programmi dai dati
Grazie ad essi il DBMS è in grado di realizzare controlli garantendo l'integrità dei dati, autorizzare gli utenti in base alle regole per l'accesso ai dati e controlli della
consistenza

***

## DIFFERENZA TRA "DIPENDENZA DAI DATI" E "INDIPENDENZA DALLA STRUTTURA LOGICA DEI DATI"||  
La "DIPENDENZA DAI DATI" è "file based" (che presenta la difficoltà nel modificare gli archivi del sistema perchè bisognerebbe aggiornare i programmi che li utilizzano)
mentre la "INDIPENDENZA DALLA STRUTTURA LOGICA DEI DATI" è basata su database (che presenta "flessibilità" nel modificare la struttura dei dati con poche modifiche ai 
programmi che ne fanno utilizzo). Un altro aspetto di efficienza nell'organizzazione degli archivi con i DB è la possibilità di utilizzare linguaggi specifici

***

## I 3 LIVELLI DI ASTRAZIONE||  
Sono impostazioni concettuali e sono:  
	1. Livello Esterno: la visione del DB che importa di più all'utente  
	2. Livello Logico: la visione del DB dal punto di vista logico e descrive entità, attributi, associazioni e vincoli  
	3. Livello Interno: rappresenta fisicamente il DB nel computer fornendo le info sulla realizzazione del livello  logico. Si interfaccia con il sistema operativo per la collocazione dei dati sui dischi  

***

## REPORT||  
La presentazione dei dati in un formato comodo per una categoria di utenti.

***

## SQL||  
è un linguaggio non procedurale per un DB relazionale che serve ad interrogare e persino a definire e manipolare i dati utilizzando un "linguaggio dichiarativo" ovvero
"CREATE TABLE nomeTabella" invece di "begin  file nomeTabella;  string Buffer, ecc..."

## DATABASE ADMINISTRATOR//PROGRAMMATORI//UTENTI FINALI||  
Il DBA ovvero l'amministratore (dunque gestore) del DB ha i seguenti compiti:  
	1) Implementazione del modello logico del DB su hard disk  
	2) Gestione dei dati  
	3) Autorizzazione degli accessi  
	4) Definizione di viste (per accessi parziali di utenti al DB)  
	5) Controllo dei programmi che richiedono l'uso del DB  
	6) Manutenzione periodica del DB (efficienza e ottimizzazione risorse)  
	7) Controllo sugli interventi di recupero di dati  
	8) Controllo dello spazio disponibile residuo su memoria di massa  
Il DBA si fa aiutare da DBMS e sistemisti, analisti, programmatori ecc..  

I programmatori che vogliono utilizzare i dati presenti nel DB per le loro applicazioni utilizzano un linguaggio DML  

Gli utenti finali più esperti che intendono accedere al DB utilizzano un linguaggio QL mentre quelli meno esperti si fanno aiutare da programmi con interfacce grafiche

***

## TRANSAZIONE||  
Una transazione è l'insieme di operazioni di interrogazione o modifica del DB eseguite all'unisono come un'unica operazione
Per evitare anomalie durante una transazione si fa uso dei "lock" dove ogni transazione invia una richiesta di lock al controllore (non del pullman ma quello della 
concorrenza) prima di accedere ai dati.
Ci sono due tipi di richieste lock:
a) read-lock: un dato può essere letto da molte transazioni contemporaneamente
b) write-lock: la scrittura può avvenire da una sola transazione

Il DEADLOCK è una situazione di stallo in cui un processo deve accedere ad una risorsa che è già in uso da un altro processo, dunque per risolvere (non sempre) il problema
si fa uso del TIMEOUT cosicché un processo, in questo la transazione, può rimanere in attesa di un lock per un tempo definito, facendo ripartire da capo la transazione se
dovesse scadere questo tempo predefinito.

***

## ACID(non di stomaco)||  
Atomicità: la transazione è un'entità indivisibile
Consistenza: la transazione non deve violare i vincoli di integrità 
Isolazione: gli effetti di una transazione dev'essere indipendente da quelle di tutte le altre
Durabilità: le informazioni (anche dopo una transazione) devono essere memorizzate in modo persistente (permanentemente)




