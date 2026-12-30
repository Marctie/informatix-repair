---
title: SPID da riattivare, la finta email nasconde un kit di phishing che clona sei banche
date: 2026-12-30
description: Il CERT-AgID segnala una campagna che finge la riattivazione dello SPID per rubare le credenziali di home banking, con un operatore che segue la vittima in tempo reale.
---

Il CERT-AgID ha segnalato il 29 dicembre una nuova campagna di phishing che sfrutta lo SPID per arrivare dritti ai conti bancari. L'email, con oggetto "SPID - Sistema Pubblico di Identità Digitale", viene inviata attraverso la piattaforma SurveyMonkey e invita a cliccare un link per "riattivare" la propria identità digitale. Il link passa per una catena di reindirizzamenti, tra cui un accorciatore di URL, fino ad arrivare a una pagina ospitata su Wasmer e camuffata da sito WordPress.

## Come funziona la truffa

La vittima compila prima un modulo con i propri dati anagrafici, poi arriva a una pagina che chiede di "collegare la propria banca" tra sei istituti: Banca Sella, Hype, Inbank, ING, Intesa Sanpaolo e Mooney. Dopo aver scelto l'istituto si apre una copia identica della pagina di accesso originale, con i campi specifici di ciascuna banca: codice cliente e data di nascita per ING, codice titolare e PIN per Intesa Sanpaolo, email e password per Hype e Mooney, codice utente e password per Banca Sella e Inbank.

Il dettaglio più insidioso è la pagina di attesa che segue l'inserimento delle credenziali. Dietro c'è un operatore reale che osserva quello che la vittima sta facendo e decide, schermata dopo schermata, cosa chiedere ancora: un codice ricevuto via SMS, i dati della carta di credito, oppure un codice per autorizzare un bonifico vero e proprio verso un conto dei truffatori. Il modulo per Hype risulta il più elaborato, con un sistema che riconosce alcuni indirizzi IP sospetti e li reindirizza verso il sito legittimo per sfuggire ai controlli automatici.

## Come difendersi

Lo SPID non si riattiva mai tramite un link ricevuto via email. Il CERT-AgID consiglia di accedere a identità digitale e home banking solo dalle app ufficiali o digitando l'indirizzo a mano, di controllare sempre il dominio prima di inserire qualsiasi dato e di non comunicare mai un codice OTP a un presunto operatore, anche se dice di chiamare per conto della banca. Chi ha già inserito le proprie credenziali deve contattare subito la banca dai canali ufficiali, cambiare le password e verificare i movimenti recenti sul conto.
