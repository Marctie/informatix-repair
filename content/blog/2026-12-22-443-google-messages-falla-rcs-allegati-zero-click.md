---
title: Google Messages, scoperta una catena di falle negli allegati RCS: Google ha già corretto l'app
date: 2026-12-22
description: Un ricercatore ha dimostrato come un allegato RCS dal nome malevolo potesse portare all'esecuzione di codice sul telefono senza alcuna interazione della vittima; Google ha chiuso il punto di accesso con un aggiornamento dell'app.
---

Il ricercatore di sicurezza Gabriele Digregorio ha pubblicato i dettagli di una catena di vulnerabilità in Google Messages, l'app di messaggistica predefinita su gran parte degli smartphone Android, legata al modo in cui l'app gestisce gli allegati ricevuti via RCS, lo standard che ha sostituito gli SMS tradizionali per foto, video e altri file.

## Come funzionava l'attacco

Il problema di partenza è nel nome del file: inviando un allegato con un nome contenente il percorso "../", l'app lo salvava fuori dalla cartella prevista invece di bloccarlo. Combinando questo difetto con altre debolezze interne, tra cui un vecchio interprete di linguaggio incorporato nell'app e un bug di corruzione della memoria, chi inviava il messaggio poteva arrivare a eseguire codice sul telefono della vittima senza che questa aprisse nulla: bastava che l'allegato venisse scaricato automaticamente in background, come avviene di default, e che arrivasse in seguito anche un normale messaggio da un numero sconosciuto. Il ricercatore stesso precisa che l'exploit non è affidabile al cento per cento e può richiedere più tentativi, e che la dimostrazione è stata condotta su un Pixel 9 Pro XL.

## Non risulta sfruttata, ma Google ha già corretto

Non ci sono segnalazioni di un uso reale di questa catena contro utenti comuni: resta una ricerca tecnica, premiata da Google con un bonus di 5.000 dollari nell'ambito del suo programma di segnalazione vulnerabilità. Google ha comunque modificato l'app per impedire che un nome di file possa far uscire il salvataggio dalla cartella corretta, e ha rimosso il componente più vecchio sfruttato nella catena. Non è stato assegnato un codice CVE, perché la correzione è arrivata tramite un semplice aggiornamento dell'app e non del sistema Android.

Chi ha gli aggiornamenti automatici attivi sul Play Store dovrebbe avere già la versione corretta di Google Messages. In caso di dubbio, conviene aprire il Play Store, cercare l'app e controllare che non ci sia un aggiornamento in sospeso: un controllo di un minuto che vale la pena di ripetere ogni tanto anche per le altre app di messaggistica installate sul telefono.
