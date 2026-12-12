---
title: WalletLink, l'estensione Chrome che dirotta i bonifici bancari
date: 2026-12-12
description: Una campagna scoperta da Cleafy Labs installa estensioni false per Chrome che cambiano IBAN e importo dei bonifici all'insaputa di chi li conferma.
---

Malwarebytes ha descritto il 10 dicembre, basandosi su una ricerca di Cleafy Labs, una famiglia di estensioni dannose per Chrome chiamata WalletLink. Le estensioni compaiono nel browser con nomi che iniziano sempre con "Cloud" seguiti da una stringa casuale e non passano dal Chrome Web Store: vengono installate forzando le policy interne di Chrome tramite PowerShell, dopo che la vittima apre un allegato email con doppia estensione nel nome del file oppure segue una falsa verifica "non sono un robot" che chiede di premere Win+R e incollare un comando copiato dalla pagina.

## Cosa succede durante un bonifico

Una volta attiva, l'estensione resta in ascolto quando l'utente usa il sito della propria banca. Alla conferma del bonifico sostituisce l'IBAN del beneficiario e in alcuni casi anche l'importo, ma continua a mostrare sullo schermo i dati originali digitati dalla vittima, che quindi non si accorge della sostituzione. Secondo Cleafy Labs, alcune varianti arrivano a cambiare pure il numero di assistenza della banca con uno controllato dagli aggressori e bloccano il download della ricevuta, così da ritardare la scoperta della frode. I ricercatori hanno individuato finora 14 app bancarie prese di mira dalla campagna.

## Come proteggersi

La regola più importante è non incollare mai comandi in Esegui, PowerShell o Terminale perché una pagina web lo chiede, qualunque sia il pretesto mostrato. Conviene controllare periodicamente l'elenco delle estensioni installate su Chrome e rimuovere quelle non riconosciute, in particolare se il nome inizia con "Cloud". Cleafy segnala che la sola disinstallazione non basta a eliminare il rischio, perché il sistema può restare compromesso: meglio far verificare il computer da chi può controllare se sono rimaste tracce del malware e cambiare le password più sensibili da un altro dispositivo. Per chi fa home banking da PC, confrontare sempre IBAN e importo riportati dall'app della banca o dall'SMS di conferma prima di autorizzare un pagamento resta il controllo più semplice e, al momento, il più efficace.
