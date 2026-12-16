---
title: Finte fatture via PEC, nuova ondata del malware MintsLoader più difficile da riconoscere
date: 2026-12-16
description: Il CERT-AGID segnala una campagna partita il 14 dicembre con centinaia di caselle PEC compromesse e una tecnica più raffinata rispetto a quella vista a settembre.
---
Il CERT-AGID ha pubblicato il 15 dicembre un nuovo avviso su una campagna di malspam individuata la sera precedente, alle 23:21 del 14 dicembre, che riprende lo schema dei falsi solleciti di pagamento via PEC già segnalato a fine settembre, ma con una tecnica più curata.

## Come funziona la nuova ondata

I messaggi partono da centinaia di caselle PEC compromesse e arrivano verso altri indirizzi PEC, con oggetti diversi (il CERT-AGID ne ha contati 21, tra cui varianti di "Avviso: fattura ancora in attesa di pagamento") e provenienti da oltre 250 indirizzi IP sorgente. L'allegato è un archivio ZIP con dentro una pagina HTML che imita un servizio di download di fatture elettroniche.

## Una tecnica pensata per aggirare i controlli

Rispetto alla campagna di settembre, questa versione aggiunge diversi accorgimenti: la pagina controlla il sistema operativo di chi la apre e mostra il pulsante di download solo su Windows, il link per scaricare il file è offuscato e si ricostruisce solo al passaggio del mouse, e il file scaricato è un JavaScript mascherato da fattura che, una volta eseguito, genera ed esegue uno script PowerShell nascosto tramite Windows Management Instrumentation. Lo script decodifica un ulteriore indirizzo e cancella le tracce dei passaggi iniziali; i domini usati per la distribuzione cambiano in continuazione e restano inattivi per alcune ore prima di entrare in funzione, una tecnica già vista a settembre per rallentare le analisi. Il CERT-AGID non ha ancora reso pubblico quale malware finale venga installato in questa fase, ma la catena d'attacco è coerente con quella già attribuita a MintsLoader.

## Come proteggersi

L'ente ricorda che la PEC certifica la trasmissione del messaggio, non la sicurezza di chi lo invia o di cosa contiene: una casella compromessa resta un canale credibile per diffondere malware proprio perché chi riceve tende a fidarsene. Davanti a un sollecito di pagamento inatteso, anche se arriva da un indirizzo PEC noto, conviene verificarlo chiamando il presunto mittente con un contatto già in proprio possesso, non quello indicato nel messaggio, prima di aprire qualsiasi allegato compresso. Chi avesse già eseguito il file e notasse rallentamenti o comportamenti anomali del computer dovrebbe scollegarlo dalla rete e farlo controllare prima di continuare a usarlo per operazioni delicate come l'home banking.
