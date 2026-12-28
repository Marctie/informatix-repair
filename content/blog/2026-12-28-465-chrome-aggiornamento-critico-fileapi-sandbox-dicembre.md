---
title: Chrome, un altro aggiornamento critico corregge una falla nella gestione dei file
date: 2026-12-28
description: Il 17 dicembre Google ha distribuito una patch separata per una vulnerabilità critica nel componente FileAPI del browser.
---

Il 17 dicembre Google ha distribuito un nuovo aggiornamento di sicurezza per Chrome, distinto da quello più ampio arrivato pochi giorni prima. Questa volta riguarda una sola vulnerabilità, ma classificata come critica: un errore di tipo use after free nel componente FileAPI, la parte del browser che gestisce i file caricati o manipolati dalle pagine web.

## Che cosa rischia chi non aggiorna

Un errore use after free si verifica quando il programma continua a usare una porzione di memoria già liberata. In certi casi un sito costruito ad arte può sfruttare questo errore per eseguire codice al di fuori dell'ambiente isolato, la cosiddetta sandbox, in cui gira normalmente ogni scheda di Chrome. Il bug è stato classificato con una gravità vicina al massimo della scala utilizzata da Google, anche se al momento non risultano segnalazioni di attacchi reali che lo sfruttino, un dettaglio confermato anche dai bollettini citati dalla stampa specializzata di sicurezza informatica.

## Le versioni corrette

Le build che risolvono il problema sono la 159.0.8154.112 o la .113 su Windows e macOS, la 159.0.8154.112 su Linux e sul Play Store per Android; chi usa il canale Extended Stable deve controllare di avere almeno la 156.0.8078.159. Come sempre la distribuzione non arriva a tutti nello stesso momento, quindi conviene controllare da soli: menu con i tre puntini in alto a destra, poi Guida e Informazioni su Google Chrome, lasciando che il browser scarichi l'aggiornamento e chiedendo il riavvio appena è pronto. Vale la pena ripetere il controllo anche su telefono e tablet, oltre che su eventuali browser basati sullo stesso motore, come Edge o Brave, che di solito seguono Chrome con pochi giorni di ritardo.
