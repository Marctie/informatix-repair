---
title: Ledger avvisa di una falla nelle vecchie app Bitcoin che può esporre le chiavi private
date: 2026-12-14
description: Il produttore di portafogli hardware segnala un problema nelle versioni precedenti dell'app Bitcoin legato agli indirizzi Taproot, con un aggiornamento già disponibile.
---

Ledger, uno dei produttori più diffusi di portafogli hardware per criptovalute, ha confermato l'11 dicembre un problema di sicurezza nelle versioni più vecchie della sua app Bitcoin. Secondo quanto riportato da The Hacker News e da diverse testate specializzate in criptovalute, il difetto riguarda il modo in cui l'app firmava le transazioni verso indirizzi di tipo Taproot, quelli che iniziano con "bc1p", e in alcuni casi può permettere di risalire alla chiave privata partendo da transazioni già registrate sulla blockchain.

## Come funziona il problema

Il rischio cresce con l'uso ripetuto dello stesso indirizzo. Secondo le analisi riprese dalle fonti, bastano circa cinquanta movimenti di fondi dallo stesso indirizzo Taproot per esporre la chiave che lo controlla. Non sono coinvolte le frasi di recupero e gli altri tipi di indirizzo Bitcoin restano al sicuro, ma il problema interessa anche altre applicazioni che condividono lo stesso componente software, tra cui quelle usate per Kaspa, Qtum e Babylon Vault.

Il ricercatore Robert Clarke ha segnalato il 10 dicembre i primi indirizzi Taproot svuotati senza autorizzazione del proprietario. Le stime sui fondi effettivamente a rischio, diffuse da Galaxy Research, sono cambiate più volte nei giorni successivi e vanno quindi considerate con cautela, non come un dato definitivo.

## Cosa fare se si usa un Ledger

Ledger ha corretto il problema con la versione 2.6.0 dell'app Bitcoin, disponibile da novembre, e invita chi utilizza ancora una versione precedente ad aggiornare subito tramite Ledger Live. Chi ha ricevuto o inviato fondi verso un indirizzo Taproot dovrebbe spostarli verso un nuovo indirizzo generato dopo l'aggiornamento, invece di continuare a riutilizzare quello vecchio. Prima di qualunque altra operazione conviene controllare la versione installata direttamente nel gestore delle app di Ledger Live: è un passaggio di pochi minuti che evita di lasciare fondi esposti più a lungo del necessario.
