---
title: Falla critica in FortiWeb, gli attacchi rubano backup e chiavi TLS
date: 2026-12-24
description: Una vulnerabilità nell'interfaccia di gestione dei firewall Fortinet FortiWeb viene sfruttata per creare account amministratore nascosti e rubare backup con password e certificati.
---

Negli ultimi giorni diversi ricercatori di sicurezza hanno segnalato attacchi attivi contro FortiWeb, il firewall applicativo di Fortinet usato da molte aziende per proteggere siti e servizi online. La falla, identificata come CVE-2026-142383, permette a chi non è autenticato di aggirare il controllo di accesso e operare con i privilegi di un amministratore.

## Cosa hanno scoperto i ricercatori

Secondo l'azienda di sicurezza Lava Security, che ha osservato le prime intrusioni il 15 dicembre su un proprio sistema esca, gli attaccanti creano account amministratore nascosti e, in almeno un caso analizzato, sono riusciti a scaricare l'intero backup della configurazione del dispositivo. Quel file conteneva gli hash delle password degli amministratori, le credenziali dei servizi di directory e di backup e le chiavi private TLS dei siti protetti dal firewall. Con queste informazioni un attaccante può provare a entrare nelle applicazioni interne dell'azienda o, nel caso delle chiavi TLS, impersonare un sito legittimo e decifrare il traffico diretto a quel servizio. Fortinet ha pubblicato la correzione il 9 dicembre, nell'avviso FG-IR-26-280, per le versioni 8.0.6, 7.6.10, 7.4.14 e 7.2.13, ma lo sfruttamento è iniziato appena sei giorni dopo.

## Cosa fare se si gestisce un FortiWeb

Chi amministra uno di questi apparati dovrebbe aggiornare subito alla versione corretta, togliere l'interfaccia di gestione dall'accesso diretto da internet e controllare se esistono account amministratore non riconosciuti. Se viene trovato un account sospetto, la configurazione va considerata compromessa: servono quindi il cambio di tutte le credenziali salvate sul dispositivo (amministrazione, directory, RADIUS, SNMP, backup) e la riemissione dei certificati le cui chiavi private erano memorizzate lì.

Per una piccola attività che si affida a un fornitore esterno per la rete, la cosa più semplice resta chiedere conferma scritta che l'aggiornamento sia stato applicato: una falla di questo tipo, lasciata aperta per settimane, può restare invisibile fino a quando i dati rubati non vengono già usati altrove.
