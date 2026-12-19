---
title: Cloudflare toglierà il DNS pubblico 1.1.1.1 dal Belgio dopo un ordine del tribunale
date: 2026-12-19
description: Un tribunale di Bruxelles ha imposto il blocco di alcuni siti anche tramite i resolver DNS pubblici; Cloudflare ha scelto di spegnere il servizio nel paese piuttosto che adeguarsi.
---

Cloudflare ha annunciato sul proprio blog che dal 9 gennaio 2027 il servizio DNS pubblico e gratuito 1.1.1.1 smetterà di rispondere alle richieste provenienti da indirizzi IP geolocalizzati in Belgio. La decisione segue un'ordinanza del tribunale di commercio francofono di Bruxelles, ottenuta dai detentori dei diritti sportivi DAZN e The 12th Player, che impone a Cloudflare, Google e Cisco di bloccare l'accesso a siti che diffondono contenuti sportivi senza autorizzazione, usando anche i rispettivi resolver DNS pubblici.

## La scelta di Cloudflare

Secondo l'azienda, adattare 1.1.1.1 per bloccare selettivamente dei siti solo per gli utenti belgi richiederebbe modifiche troppo profonde al funzionamento del servizio, e per questo ha preferito sospendere l'accesso dal Belgio. Cloudflare cita come precedente simile l'uscita del resolver Quad9 dalla Francia, avvenuta per una vicenda analoga. Il tribunale ha previsto una penale di 100.000 euro al giorno in caso di inadempienza, che inizierà a maturare prima ancora che venga discusso l'appello presentato da Cloudflare.

## Cosa cambia per chi usa questi servizi

La misura riguarda solo chi ha un indirizzo IP geolocalizzato in Belgio, non il resto d'Europa, e non tocca servizi diversi come Cloudflare Zero Trust o WARP. Chi si trova in quel paese e usa 1.1.1.1, anche indirettamente tramite router o provider, può verificare la propria configurazione sulla pagina one.one.one.one/help e cambiare resolver prima della scadenza. Per chi vive in Italia la vicenda resta comunque utile da conoscere: mostra che anche i grandi servizi DNS gratuiti non sono al riparo da decisioni giudiziarie locali e possono smettere di funzionare in un paese intero da un giorno all'altro, senza un avviso individuale a ciascun utente. Sapere sempre quale DNS si sta usando, sul computer come sul router di casa, e come eventualmente cambiarlo, resta una buona abitudine anche quando tutto funziona normalmente.

Fonte: blog ufficiale Cloudflare.
