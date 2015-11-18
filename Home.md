### “Progettazione di un sistema di interoperabilità tra sistemi informativi mediante protocollo OAI-PMH”

Il progetto è caratterizzato dalla realizzazione di un sistema di harvesting OAI-PMH di dati provenienti da sistemi aderenti che utilizzano CollectiveAccess, da eventuali altri software e dal provider OAI-PMH del SAN.

Questa macroarea consiste nella realizzazione di un sistema di harvesting OAI di dati provenienti da sistemi aderenti che utilizzano CollectiveAccess ed eventuali altri software ma che sempre espongono i dati attraverso un provider OAI e i tracciati SAN, insieme al sistema di presentazione dei dati utilizzando il CMS Wordpress. 
L’intento di questo progetto è di riuscire ad importare i dati da ISAD-1 ad ISAD-4, in modo da estendere, rispetto allo standard del SAN, la profondità gerarchica, per importare i dati fino ai livelli bassi.
Di seguito l’organizzazione dei livelli presenti sull’installazione CollectiveAccess profilo ISAD da cui verranno esportati i dati:
ISAD1: superfondo, fondo, subfondo;
ISAD2: serie;
ISAD3: fascicolo;
ISAD4: documento, corrispondenza, manoscritto, verbale, iconografia, fotografia, bibliografia, delibera, audiovideo.

L’insieme dei metadati importati rimarrà invariato rispetto ai tracciati SAN o verranno apportate delle piccole modifiche. I dati raccolti dall’harvester OAI verranno inseriti all’interno del database di un’installazione di CollectiveAccess o di un sottoinsieme di essa per permettere una comunicazione trasparente con il CMS WordPress che si occuperà della parte di presentazione dei dati, attraverso il plugin WP-CollectiveAccess da noi sviluppato. L’harvester OAI dovrà recuperare informazioni anche dal provider OAI esposto dal SAN;










