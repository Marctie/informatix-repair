---
title: iPhone, Apple corregge una falla già sfruttata in attacchi mirati: aggiornare subito a iOS 27.3.1
date: 2026-12-22
description: La vulnerabilità riguarda la funzione di backup e colpisce le versioni precedenti a iOS 27.3.1, rilasciato da Apple il 21 dicembre.
---

Apple ha distribuito il 21 dicembre l'aggiornamento iOS 27.3.1 per correggere una vulnerabilità che, secondo l'azienda, potrebbe essere già stata sfruttata in un attacco descritto come "estremamente sofisticato" contro persone specifiche. La falla, identificata come CVE-2026-145459, riguarda il componente che gestisce il backup del dispositivo (MobileBackup) e permetterebbe di eseguire codice arbitrario facendo elaborare al sistema un database appositamente creato.

A segnalarla ad Apple sono state Maddie Stone, ricercatrice di OpenAI, e Bill Marczak del Citizen Lab dell'Università di Toronto, organizzazione che in passato ha documentato diversi casi di spyware commerciale usato contro giornalisti e attivisti. Apple non ha reso noto chi sarebbe stato preso di mira né quanti dispositivi risultino coinvolti.

## Altre due correzioni nello stesso aggiornamento

Lo stesso pacchetto risolve anche un difetto in BoringSSL (CVE-2026-114015) nella verifica dei certificati, che un aggressore con una posizione privilegiata sulla rete potrebbe sfruttare per intercettare il traffico: secondo chi l'ha segnalato il problema sarebbe presente fin dal 2018. Corretto anche un bug di WebKit che permetteva a un sito web di risalire all'indirizzo IP reale dell'utente anche con la funzione Private Relay attiva, già sistemato ad agosto e poi ricomparso con una versione successiva di iOS.

## Chi deve aggiornare e come

L'aggiornamento riguarda iPhone, iPad, Mac, Apple Watch, Apple TV e HomePod, oltre a Safari per i sistemi meno recenti. Si installa da Impostazioni, Generali, Aggiornamento Software, oppure tramite l'App Store per Safari su Mac con versioni di sistema meno recenti.

Vista la possibile presenza di un attacco reale in corso, conviene installare l'aggiornamento appena possibile invece di rimandarlo alla prossima occasione: per la maggior parte degli utenti non cambia nulla nell'uso quotidiano del telefono, ma chiude una porta che qualcuno ha già provato ad aprire.
