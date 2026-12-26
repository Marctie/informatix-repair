---
title: Falla critica in IIS sfruttata attivamente, Microsoft rilascia una patch urgente
description: Un aggiornamento fuori dal normale calendario corregge una vulnerabilità già usata negli attacchi contro i server Windows che ospitano siti e applicazioni web.
date: 2026-12-26
---

Il 10 dicembre Microsoft ha pubblicato un aggiornamento fuori ciclo, cioè non legato al consueto martedì delle patch, per correggere una vulnerabilità critica in Internet Information Services (IIS), il software che su Windows gestisce siti web e applicazioni online. Secondo quanto riportato da Thurrott e da BleepingComputer, l'azienda ha confermato di essere a conoscenza di uno sfruttamento attivo della falla, identificata come CVE-2026-105519, già individuata pubblicamente prima della pubblicazione della patch.

## Cosa rischia chi gestisce un server

Il problema riguarda tutte le versioni supportate di Windows 11, Windows 10 e Windows Server. Un aggressore non autenticato può aggirare alcune restrizioni di accesso alle applicazioni ospitate sul server: a seconda della configurazione, questo può portare all'esposizione di informazioni riservate, all'accesso a funzioni protette, al blocco del servizio o, nei casi più gravi, all'esecuzione di codice da remoto. Microsoft ha specificato che l'installazione dell'aggiornamento è necessaria per proteggere completamente i server IIS esposti su internet.

## Non è l'unica falla di dicembre

Lo stesso mese, il consueto aggiornamento del secondo martedì ha corretto altre due vulnerabilità critiche legate a IIS, note come NemesIIS e iis2bleed, quest'ultima riguardante la componente http.sys. Chi non aveva ancora installato gli aggiornamenti di dicembre riceve quindi, con la patch fuori ciclo, anche queste correzioni precedenti in un unico intervento.

Per la maggior parte degli utenti privati il rischio diretto è limitato, perché IIS è un software per server, non per i normali PC di casa usati solo per navigare o lavorare. Chi però gestisce un sito aziendale, un gestionale interno o qualsiasi servizio ospitato su un server Windows dovrebbe verificare con urgenza lo stato degli aggiornamenti e, in caso di dubbi sulla configurazione, farsi affiancare da chi si occupa dell'assistenza informatica prima di considerare il sistema al sicuro.
