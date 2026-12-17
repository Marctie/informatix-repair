---
title: Un worm automatico sfrutta la falla NemesIIS nei server Windows
date: 2026-12-17
description: ESET scopre un malware che scansiona da solo internet alla ricerca di server IIS e ASP.NET vulnerabili, sfruttando una falla critica corretta da Microsoft l'8 dicembre.
---

I ricercatori di ESET hanno reso pubblica il 14 dicembre l'esistenza di un worm, battezzato dagli stessi autori del malware "NemesIIS Autohunt", che si diffonde da solo cercando in rete server Windows con Internet Information Services (IIS) e applicazioni ASP.NET esposte online. Il bersaglio è la falla nota come NemesIIS, identificata come CVE-2026-142748, con un punteggio di gravità di 9,8 su 10: Microsoft l'aveva già corretta con l'aggiornamento dell'8 dicembre, ma i server non ancora aggiornati restano scoperti.

## Come funziona l'infezione

Secondo ESET, il worm non ha bisogno di indicazioni esterne per scegliere i bersagli: si appoggia a un servizio online che fornisce gli intervalli di indirizzi IP per ciascun paese, sceglie a caso un blocco di rete e lo scansiona sulle porte 80 e 443 con centinaia di connessioni simultanee. Una volta trovato un server vulnerabile, lo infetta ed esegue codice senza bisogno di credenziali. Chi lo ha scritto sembra parlare cinese, a giudicare dai messaggi di stato interni al programma individuati dai ricercatori. Il payload scaricato dal worm è per ora un semplice programma che ne recupera altri: ESET ha osservato in alcuni casi l'installazione di software per il mining di criptovalute, ma gli aggressori possono distribuire qualsiasi altro tipo di malware.

## Chi deve preoccuparsi

Il problema riguarda soprattutto chi gestisce un sito o un'applicazione web su server Windows con IIS, quindi principalmente aziende e professionisti con un server proprio, non il computer di casa. Chi amministra direttamente un server di questo tipo dovrebbe verificare subito di avere installato l'aggiornamento di dicembre di Microsoft e controllare la presenza di file sospetti, perché alcuni ricercatori hanno già segnalato webshell lasciate sui sistemi anche dopo l'applicazione della patch. Chi si affida a un fornitore esterno per il proprio sito può limitarsi a chiedere conferma che l'aggiornamento sia stato applicato.
