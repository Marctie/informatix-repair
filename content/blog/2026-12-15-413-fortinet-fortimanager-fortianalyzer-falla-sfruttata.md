---
title: Falla critica in FortiManager e FortiAnalyzer, Fortinet conferma attacchi in corso
date: 2026-12-15
description: Un bypass di autenticazione nei prodotti di gestione Fortinet, già inserito nel catalogo delle vulnerabilità sfruttate della CISA, riguarda soprattutto reti aziendali e va corretto subito.
---

Fortinet ha pubblicato il 9 dicembre un avviso di sicurezza, identificato come FG-IR-26-290, su una vulnerabilità critica che riguarda FortiManager e FortiAnalyzer, due prodotti usati per gestire centralmente firewall e altri apparati di rete, comprese le rispettive versioni cloud. Il problema, classificato come CVE-2026-147577 con un punteggio di gravità di 9,6 su 10, permette a un aggressore di aggirare l'autenticazione dell'interfaccia amministrativa con richieste HTTP o HTTPS appositamente costruite. Fortinet stessa dichiara di aver individuato la falla già sfruttata in attacchi reali contro FortiManager, e l'agenzia statunitense CISA l'ha inserita nel proprio catalogo delle vulnerabilità note e attivamente sfruttate.

## Chi deve preoccuparsene

Non è una minaccia che riguarda i computer di casa: FortiManager e FortiAnalyzer sono strumenti amministrativi, presenti soprattutto in reti aziendali e in alcune piccole e medie imprese che si affidano a un fornitore esterno per la gestione dei firewall Fortinet. Chi ha in azienda o in negozio un apparato Fortinet gestito da questi strumenti, direttamente o tramite un tecnico esterno, dovrebbe verificare al più presto se le versioni installate sono tra quelle vulnerabili, indicate da Fortinet come precedenti alla 8.0.3 e alla 7.6.9, e procedere con l'aggiornamento alle versioni corrette. Nello stesso periodo è stata segnalata anche una falla distinta su FortiWeb, sempre della famiglia di prodotti Fortinet, che vale la pena controllare nello stesso avviso.

## Cosa fare in pratica

Il consiglio di Fortinet, oltre ad aggiornare, è controllare i registri di accesso dell'interfaccia amministrativa alla ricerca di richieste sospette e, dove possibile, limitare l'accesso a quell'interfaccia solo da reti fidate invece di lasciarla raggiungibile da internet. Per chi non gestisce direttamente questi apparati ma si affida a un consulente o a un negozio di assistenza, la cosa più semplice è chiedere conferma che l'aggiornamento sia già stato applicato: con una vulnerabilità di questa gravità, già classificata come sfruttata, rimandare il controllo anche di pochi giorni espone l'intera rete aziendale a un rischio concreto.
