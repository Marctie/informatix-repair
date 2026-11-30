---
title: pCloud Pass sotto attacco, cosa sapere se usi questo password manager
date: 2026-11-30
description: pCloud ha confermato un attacco informatico contro il suo password manager Pass, con tentativi di accesso e indirizzi email esposti. L'azienda dice di aver contenuto rapidamente l'incidente.
---

pCloud ha confermato un attacco informatico contro pCloud Pass, il gestore di password integrato nel suo servizio di cloud storage. Lo riportano diverse testate di sicurezza tra il 26 e il 28 novembre, tra cui Punto Informatico e BleepingComputer. Secondo l'azienda un numero limitato di indirizzi email di utenti di Pass è rimasto esposto e sono stati registrati tentativi di accesso, ma l'incidente sarebbe stato "rapidamente contenuto" dal team pCloud.

## Cosa risulta compromesso e cosa no

pCloud sostiene che le password custodite in Pass restano protette dalla cifratura lato client, quindi leggibili solo con la master password dell'utente, e che il servizio di cloud storage non è stato toccato dall'incidente. L'azienda non ha però chiarito pubblicamente se gli aggressori siano riusciti a scaricare copie dei vault cifrati, un dettaglio che resta da verificare. Alcuni utenti hanno segnalato di aver ricevuto avvisi di accesso da dispositivi non riconosciuti anche con l'autenticazione a due fattori attiva, e in alcuni casi pur non avendo mai usato il password manager.

## Attenzione alle email di avviso

Un elemento utile per riconoscere comunicazioni sospette: in alcune delle email di notifica circolate il link "Open settings" puntava a un sottodominio di test dell'azienda (passqa1.pcloud.com) e non al sito di produzione. Chi riceve messaggi che chiedono di inserire la master password per "verificare l'account" dovrebbe diffidarne: pCloud, come qualsiasi servizio serio, non la richiede mai via email.

## Cosa fare se si usa pCloud Pass

Per chi usa questo servizio è prudente cambiare la master password direttamente dall'app o dal sito ufficiale digitato a mano (non da link ricevuti via email), controllare l'elenco delle sessioni attive e revocare quelle non riconosciute. Vale anche l'occasione per un controllo più generale: chi non lo ha già fatto può attivare l'autenticazione a due fattori su tutti gli account importanti e verificare periodicamente gli accessi recenti dei servizi che custodiscono password o dati sensibili.
