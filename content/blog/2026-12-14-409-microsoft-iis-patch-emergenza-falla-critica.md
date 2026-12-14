---
title: Microsoft rilascia una patch d'emergenza per una falla critica in IIS
date: 2026-12-14
description: Un aggiornamento fuori calendario corregge una vulnerabilità di Internet Information Services già sfruttata in attacchi reali.
---

Microsoft ha pubblicato il 10 dicembre un aggiornamento di sicurezza fuori dal consueto ciclo mensile per correggere una falla critica in Internet Information Services (IIS), il servizio di Windows usato per pubblicare siti e applicazioni web. Secondo quanto riportato da BleepingComputer e confermato da Microsoft, la vulnerabilità, identificata come CVE-2026-105519 e con un punteggio di gravità di 8,1, è già oggetto di attacchi attivi.

## Come funziona l'attacco

Il problema nasce da un errore nella gestione dei percorsi dei file su IIS. Nei sistemi che usano l'autenticazione ASP.NET Forms insieme a restrizioni di accesso basate sulla configurazione, un malintenzionato può aggirare questi controlli: a seconda dei casi riesce a leggere dati riservati, bloccare il servizio o, nello scenario peggiore, eseguire codice sul server. Microsoft ha collegato la scoperta di questa falla a un'indagine su un'altra vulnerabilità di dicembre, nota come NemesIIS, già corretta con l'aggiornamento di .NET Framework dell'8 dicembre.

## Chi deve aggiornare e come

La correzione riguarda soprattutto chi gestisce un server Windows con IIS attivo: aziende con un sito ospitato in casa, gestionali interni o piccoli portali locali. Gli aggiornamenti sono disponibili tramite Windows Update per Windows 11 (24H2, 25H2 e 26H2) e per le edizioni Server 2025 e 2022, oltre a diverse versioni di Windows 10 ancora supportate. Microsoft segnala inoltre che chi ha già subito una compromissione dovrebbe rigenerare le chiavi macchina di ASP.NET, perché un attacco riuscito prima della patch potrebbe restare valido anche dopo l'aggiornamento.

Per chi non amministra direttamente un server, la ricaduta pratica è più indiretta ma non trascurabile: molti siti di piccole attività vengono gestiti da fornitori terzi, ed è utile chiedere conferma che l'aggiornamento sia stato applicato, soprattutto se il sito gestisce moduli di contatto o aree riservate per i clienti.
