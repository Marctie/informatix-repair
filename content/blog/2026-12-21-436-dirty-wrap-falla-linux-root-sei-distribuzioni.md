---
title: Dirty Wrap, la falla Linux che regala accesso root in pochi secondi
date: 2026-12-21
description: Un ricercatore ha pubblicato un exploit funzionante contro sei famiglie di distribuzioni Linux con impostazioni predefinite, patch del kernel gia' disponibili.
---

Il 16 dicembre e' stata resa pubblica una vulnerabilita' del kernel Linux soprannominata Dirty Wrap, catalogata come CVE-2026-145930 e legata al modulo kTLS, con codice difettoso che risale al 2018. Red Hat la classifica come "importante", con un punteggio di gravita' preliminare di 7,8. Il ricercatore Juan Agustin Niccolini ha pubblicato insieme alla segnalazione un codice dimostrativo funzionante, mostrando di poter ottenere i permessi di amministratore partendo da un account utente qualsiasi, senza privilegi particolari.

## Cosa rende seria questa falla

La particolarita' di Dirty Wrap e' la velocita' e l'affidabilita' con cui funziona: il ricercatore ha riprodotto l'accesso root su sei famiglie di distribuzioni con impostazioni di fabbrica, tra cui Ubuntu, Debian, Red Hat Enterprise Linux e Fedora. In alcune configurazioni e' stato possibile anche uscire da un container Docker predefinito e arrivare al sistema che lo ospita, sempre che il modulo kTLS fosse gia' caricato. Va detto che l'attacco richiede di poter gia' eseguire codice sulla macchina: non e' quindi sfruttabile da remoto via internet come un virus qualunque, e il pericolo reale riguarda soprattutto server condivisi, macchine virtuali in affitto e computer usati da piu' persone, piu' che un normale PC domestico con un solo utente.

## Come mettersi al riparo

Le correzioni sono gia' incluse nelle versioni del kernel 6.1.195, 6.6.165, 6.12.122 e 6.18.68, quindi la prima cosa da fare e' installare gli aggiornamenti di sistema non appena proposti e riavviare davvero il computer, passo che molti rimandano ma che serve perche' il nuovo kernel entri in funzione. Al momento della scoperta Debian 12 risultava ancora esposta, segno che conviene controllare quando e' stato fatto l'ultimo aggiornamento anche su sistemi che sembrano a posto. Chi gestisce server o macchine condivise e non puo' aggiornare subito puo' disattivare temporaneamente il modulo tls, un'operazione tecnica meglio affidata a chi si occupa abitualmente della manutenzione del sistema.
