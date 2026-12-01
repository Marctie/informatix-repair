---
title: Infoblox conferma una violazione arrivata da un fornitore terzo
date: 2026-12-01
description: L'azienda di sicurezza di rete Infoblox ha confermato un accesso non autorizzato partito da un fornitore esterno collegato a SharePoint, un caso che ricorda quanto contino gli accessi concessi a terzi.
---

Infoblox, azienda statunitense che fornisce servizi di rete e sicurezza DNS a molte grandi imprese, ha confermato il 16 novembre un incidente di sicurezza partito non dai propri sistemi ma da un fornitore esterno. Lo riporta Security Affairs: gli attaccanti hanno usato gli account di una società che si occupava per Infoblox di migrazione dati su Microsoft SharePoint, ottenendo così un accesso legittimo da cui sottrarre informazioni.

## Cosa risulta sottratto

Secondo quanto comunicato dall'azienda, tra i dati dei clienti coinvolti risultano alcuni snapshot di configurazione dei dispositivi NIOS, con impostazioni DNS e DHCP, database interni e log. Non si tratta di password o credenziali di accesso, ma di informazioni che permettono di ricostruire nel dettaglio come è organizzata la rete di un'azienda, utili a chi volesse pianificare un attacco successivo. Per il personale, l'amministratore delegato Scott Harrell ha scritto ai dipendenti che sono stati esposti anche dati per gli accrediti bancari, contatti, date di nascita e codici di previdenza sociale di dipendenti e familiari a carico. Infoblox dice di non avere, al momento, indicazioni che i propri prodotti o servizi cloud siano stati compromessi, e ha messo a disposizione due anni di monitoraggio del credito gratuito per chi è stato coinvolto.

## Perché riguarda anche le piccole attività

Il caso mostra un problema comune a molte realtà, comprese quelle più piccole: un fornitore esterno con accesso ai sistemi aziendali, anche per un lavoro temporaneo come una migrazione di file, diventa parte della superficie di attacco dell'azienda che lo ha incaricato. Chi gestisce un'attività, anche di dimensioni modeste, dovrebbe limitare i permessi concessi a consulenti e fornitori allo stretto necessario, togliere gli accessi non appena il lavoro è concluso e controllare di tanto in tanto chi ha ancora una porta aperta sui propri account cloud o di posta, invece di scoprirlo solo dopo un avviso di violazione.
