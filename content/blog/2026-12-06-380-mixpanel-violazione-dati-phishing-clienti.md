---
title: Violato Mixpanel, l'azienda che analizza i dati per molte app e siti
date: 2026-12-06
description: Un attacco informatico ha colpito i sistemi di Mixpanel, fornitore di strumenti di analisi usato da numerose applicazioni; l'azienda invita i clienti coinvolti a diffidare di email sospette.
---

Il 5 dicembre Mixpanel, società statunitense che fornisce ad altre aziende strumenti per analizzare il comportamento degli utenti dentro app e siti, ha reso nota una violazione dei propri sistemi. Secondo quanto riportato da BleepingComputer, gli autori dell'attacco avrebbero sfruttato una falla in un software open source di terze parti usato dall'applicazione web di Mixpanel, ottenendo un accesso non autorizzato nei giorni precedenti alla segnalazione. L'azienda non ha confermato pubblicamente quali dati siano stati esposti né quante aziende clienti siano state coinvolte.

## Le misure prese da Mixpanel

Una volta scoperto l'accesso, Mixpanel ha corretto la falla, bloccato gli attaccanti, disconnesso tutti gli utenti forzando un nuovo accesso e rinnovato le credenziali interne per precauzione. Ha inoltre disattivato il vecchio sistema di autenticazione tramite chiave segreta per le API di esportazione e interrogazione dei dati, ora riservate ai soli account di servizio, e revocato l'accesso delle applicazioni collegate tramite OAuth. Alle aziende clienti risultate coinvolte è arrivato un avviso diretto, con la raccomandazione di fare attenzione a email che chiedono di confermare credenziali o di effettuare pagamenti.

## Perché riguarda anche chi non conosce questo nome

Mixpanel lavora dietro le quinte di tante app che le persone usano ogni giorno, senza che il nome compaia mai nell'interfaccia. Non è la prima volta: un attacco avvenuto a novembre 2025, sempre secondo BleepingComputer, aveva coinvolto clienti come OpenAI e il servizio di gestione di portafogli in criptovalute CoinTracker. Quando un fornitore di questo tipo viene colpito, il rischio concreto per chi usa le app collegate non è tanto la violazione in sé, quanto le email di phishing che spesso arrivano nei giorni successivi, camuffate da avvisi di sicurezza con un link su cui inserire la password. La regola resta sempre la stessa: se arriva una email che parla di un account compromesso, meglio non cliccare il link proposto e controllare la situazione aprendo direttamente l'app o il sito dal browser, digitando l'indirizzo a mano.
