---
title: Router e KVM GL.iNet, una falla con punteggio massimo impone l'aggiornamento del firmware
date: 2026-12-26
description: Una vulnerabilità nel modulo AstroWarp permette di ottenere i permessi di amministratore sui dispositivi GL.iNet anche quando la funzione è disattivata, e il produttore invita ad aggiornare subito il firmware.
---

GL.iNet, produttore di router e dispositivi KVM molto usati anche per l'accesso remoto a reti domestiche e piccoli uffici, ha pubblicato un avviso di sicurezza che segnala quattro vulnerabilità corrette con un aggiornamento firmware, una delle quali con il punteggio di gravità più alto possibile, 10 su 10 nella scala CVSS. I relativi codici identificativi sono stati assegnati il 22 dicembre.

## Il problema più grave: comandi come amministratore

La falla principale riguarda AstroWarp, un modulo del firmware. Secondo quanto riportato, un aggressore che riesce a inviare un valore costruito ad arte può eseguire comandi con i privilegi più alti del sistema, gli stessi di un amministratore, anche sui dispositivi dove AstroWarp risulta disattivato. Le altre tre vulnerabilità corrette riguardano un errore di permessi nel servizio di gestione remota GoodCloud, una verifica dei certificati che si può aggirare nel client per l'accesso da terminale e un meccanismo di accesso con un valore prevedibile legato alla funzione di condivisione file. GL.iNet ha attribuito la scoperta della falla principale al ricercatore che l'ha segnalata e ha pubblicato le versioni firmware corrette sul proprio sito.

## Chi deve aggiornare

L'avviso riguarda diversi modelli di router GL.iNet (tra cui le serie Flint, Beryl e Mango) e alcuni dispositivi KVM per l'amministrazione remota. Il produttore consiglia di aggiornare il firmware anche a chi non utilizza il servizio cloud GoodCloud, perché i componenti coinvolti fanno parte del sistema installato su ogni dispositivo e la correzione arriva solo con il nuovo firmware.

Chi possiede un router o un KVM GL.iNet dovrebbe controllare la versione firmware installata dal pannello di amministrazione e scaricare quella più recente dal sito del produttore, cambiando poi la password di accesso come misura precauzionale. Per chi non è sicuro di come verificare o aggiornare il proprio dispositivo, è il tipo di controllo che in un centro assistenza richiede pochi minuti ed evita di lasciare in rete un apparecchio con una porta d'accesso così ampia.
