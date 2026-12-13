---
title: Chrome si aggiorna ancora: corrette 273 falle, sei delle quali critiche
date: 2026-12-13
description: Google ha rilasciato un nuovo aggiornamento di Chrome che risolve 273 problemi di sicurezza, incluse sei vulnerabilità critiche nei componenti grafici e audio.
---

Google ha distribuito l'8 dicembre un nuovo aggiornamento di Chrome per il canale stabile, che porta il browser alla versione 159.0.8154.58/.59 su Windows e macOS e alla 159.0.8154.58 su Linux e Android. Secondo quanto riportato da Malwarebytes il giorno successivo, la release corregge 273 problemi di sicurezza, sei dei quali classificati come critici, il livello di gravità più alto previsto da Google.

## Cosa riguardano le falle critiche

Le sei vulnerabilità critiche sono tutte legate alla gestione della memoria in componenti che si occupano di grafica, audio e analisi delle immagini: ANGLE, Dawn e WebAudio. In pratica si tratta di errori come buffer overflow e uso di memoria già liberata, il tipo di bug che un sito costruito appositamente può sfruttare per eseguire codice sul dispositivo della vittima, semplicemente facendo caricare una pagina nel browser. Malwarebytes segnala che, su Android, alcune di queste falle possono essere attivate da una pagina web dannosa senza bisogno di altre azioni da parte dell'utente.

## Come proteggersi

Non risulta che le falle siano già state usate in attacchi reali, ma la storia recente di Chrome insegna che gli aggiornamenti di sicurezza vanno installati il prima possibile: più tempo passa tra il rilascio della patch e l'aggiornamento effettivo del browser, più aumenta il rischio di essere presi di mira. Chrome di solito si aggiorna da solo in background, ma conviene controllare manualmente aprendo il menu con i tre puntini in alto a destra, poi Impostazioni, Informazioni su Chrome: se è disponibile una nuova versione, la pagina mostra il pulsante per aggiornare e riavviare. La stessa attenzione va riservata a chi usa Chrome su Android e su computer aziendali, dove gli aggiornamenti automatici sono talvolta disattivati dalle politiche IT. Chi gestisce più dispositivi in famiglia o in ufficio farebbe bene a verificarli tutti, non solo quello che usa più spesso.
