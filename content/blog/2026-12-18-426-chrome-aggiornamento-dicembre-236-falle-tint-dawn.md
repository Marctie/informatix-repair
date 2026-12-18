---
title: Chrome corregge 236 vulnerabilità, sei riguardano il motore grafico Tint
date: 2026-12-18
description: Google ha distribuito un nuovo aggiornamento di sicurezza per Chrome che risolve 236 falle, ventidue delle quali classificate come critiche.
---

Google ha rilasciato il 15 dicembre un nuovo aggiornamento di sicurezza per Chrome, arrivato su Windows, macOS, Linux e Android nei giorni successivi. Secondo quanto riportato da Malwarebytes, l'aggiornamento corregge 236 vulnerabilità, ventidue delle quali classificate come critiche, il livello di gravità più alto previsto da Google per il proprio browser. Su Windows e macOS la versione corretta è la 159.0.8154.107 o .108, su Linux e Android la 159.0.8154.107.

## Dove si trova il problema più delicato

Sei delle ventidue falle critiche riguardano Tint, il compilatore che Chrome usa per elaborare il linguaggio shader di WebGPU all'interno del progetto Dawn. In pratica si tratta del componente che traduce in istruzioni per la scheda grafica il codice che una pagina web può inviare per disegnare effetti visivi complessi. Un file costruito ad arte potrebbe sfruttare un errore nella gestione della memoria durante questa elaborazione per far eseguire del codice non previsto. Il processo coinvolto gira comunque in un ambiente isolato dal resto del sistema, ma con privilegi più alti di quelli della normale pagina web, il che rende la falla più interessante per chi cerca di uscire da quell'isolamento.

## Cosa conviene fare

Non risultano al momento segnalazioni di attacchi in corso che sfruttino queste vulnerabilità, ma la distribuzione dell'aggiornamento è comunque graduale: non tutti gli utenti lo ricevono nello stesso giorno. Conviene controllare da soli piuttosto che aspettare, aprendo il menu con i tre puntini in alto a destra e andando su Guida, poi Informazioni su Google Chrome: se è disponibile una versione più recente, il browser la scarica e basta riavviarlo per completare l'installazione. Vale la pena farlo anche sul telefono, dove Chrome si aggiorna di solito da solo tramite il Play Store o l'App Store, ma un controllo manuale toglie ogni dubbio. Chi usa browser basati sullo stesso motore, come Edge o Opera, dovrebbe verificare allo stesso modo se è già arrivata una versione aggiornata.
