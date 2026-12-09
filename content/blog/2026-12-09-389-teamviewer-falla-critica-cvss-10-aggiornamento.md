---
title: TeamViewer avverte di una falla critica, punteggio di gravità massimo
date: 2026-12-09
description: Il bollettino ufficiale TV-2026-1017 segnala una catena di vulnerabilità con CVSS 10.0 nei client Windows, Linux e macOS: ecco chi è coinvolto e come aggiornare.
---

TeamViewer ha pubblicato il 7 dicembre il bollettino di sicurezza TV-2026-1017, che descrive una catena di vulnerabilità identificata come CVE-2026-125690 con punteggio CVSS 3.1 di 10.0, il massimo della scala. Secondo l'azienda la falla riguarda TeamViewer Remote, TeamViewer Tensor e TeamViewer ONE: non sono invece coinvolti DEX, Frontline ed Engage. Il problema non richiede né autenticazione né alcuna azione da parte di chi riceve la connessione, il che lo rende particolarmente delicato per un programma pensato proprio per il controllo remoto di un computer.

## Perché conviene aggiornare subito

TeamViewer precisa di non avere, al momento della pubblicazione, segnalazioni di attacchi reali che sfruttino questa falla. Un CVSS massimo accompagnato dall'assenza di credenziali richieste significa però che, se qualcuno pubblicasse il modo per sfruttarla, i tempi per un attacco automatizzato potrebbero essere molto brevi. L'azienda ha già attivato una protezione lato server che limita le nuove connessioni ai soli dispositivi già associati in precedenza, ma ha chiarito che questa misura non sostituisce l'aggiornamento del software.

## Quali versioni installare

Per i client desktop la versione corretta è la 15.84.7, valida per Windows, macOS, Linux e per il client ARM. Chi usa le versioni legacy trova le patch dedicate (15.64.12 per Windows 7 e 8, oltre alle serie 14.7 e 13.2). Anche le app mobili e Quick Support hanno numeri di versione specifici indicati nel bollettino ufficiale. Chi non può aggiornare nell'immediato dovrebbe almeno chiudere l'applicazione e i servizi TeamViewer fino a quando non riesce a farlo. Vale la pena controllare la versione installata su ogni computer dove TeamViewer resta acceso in background, compresi quelli usati per assistenza a distanza di familiari o colleghi.
