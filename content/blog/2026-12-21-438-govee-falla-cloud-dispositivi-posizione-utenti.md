---
title: Falla nel cloud Govee, posizione e controllo dei dispositivi esposti a chiunque
date: 2026-12-21
description: Un ricercatore indipendente ha mostrato come accendere luci, bollitori e irrigatori altrui a distanza, sfruttando una chiave di sicurezza troppo debole nel cloud del marchio di casa intelligente.
---

Il ricercatore Sammy Azdoufal ha scoperto che il cloud di Govee, il marchio noto soprattutto per strisce LED e luci smart, si basava su una chiave di sicurezza facile da indovinare per stabilire chi potesse comandare un dispositivo. Secondo quanto riportato da The Verge, che ha fatto testare la falla ai propri giornalisti, il ricercatore è riuscito a spegnere luci esterne, accendere un bollitore (fermato solo da una protezione contro il funzionamento a secco) e attivare da remoto un rubinetto da giardino collegato a un timer smart.

## Come si ricavava anche l'indirizzo di casa

Il punto più delicato riguarda la posizione. Il cloud Govee registra latitudine e longitudine di ogni dispositivo per calcolare automaticamente gli orari di alba e tramonto, usati per accendere e spegnere le luci da soli. Incrociando questi dati, il ricercatore ha ricavato l'indirizzo di casa di una delle giornaliste coinvolte nel test. Per prendere il controllo di un dispositivo altrui bastava condividerlo con il proprio account: l'operazione non genera alcuna notifica all'utente proprietario, anche se resta visibile nell'app a chi controlla la sezione giusta.

## La dimensione del problema

Secondo i dati citati nell'inchiesta, risultavano potenzialmente esposti fino a 37 milioni di dispositivi Govee e circa 14,7 milioni di indirizzi email di clienti. Govee ha dichiarato di non aver trovato prove di accessi non autorizzati ai dati, ha corretto la causa principale pochi giorni dopo la segnalazione e prevede di chiudere le criticità residue entro la fine del primo trimestre del 2027.

Chi possiede dispositivi Govee, o altri apparecchi smart collegati a un cloud, farebbe bene a controllare ogni tanto nell'app l'elenco delle condivisioni attive: resta l'unico modo per accorgersi se qualcun altro ha accesso ai propri dispositivi, dato che nessun avviso arriva da solo.
