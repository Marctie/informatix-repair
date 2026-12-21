---
title: 1Password, il furto dati di novembre era partito da un finto colloquio di lavoro
date: 2026-12-21
description: Il report pubblicato dall'azienda collega la violazione a un dipendente contattato su LinkedIn e convinto a scaricare un test di programmazione infetto.
---

L'azienda che sviluppa il gestore di password 1Password ha pubblicato il 17 dicembre il resoconto dell'indagine sull'intrusione subita a fine novembre, ricostruendo come tutto sia partito da un approccio su LinkedIn. Un dipendente era stato contattato da un sedicente recruiter che proponeva una posizione da sviluppatore backend presso una fintech europea, e nell'ambito di un finto processo di selezione gli era stato chiesto di completare una prova di programmazione. Per svolgerla, il dipendente aveva scaricato un repository che conteneva malware.

## Come si e' arrivati al codice sorgente

Una volta ottenuto l'accesso al dispositivo Linux del dipendente tramite una connessione SSH, chi ha condotto l'attacco ha sottratto il token OAuth della GitHub CLI collegata all'account aziendale, usandolo per scaricare i repository con il codice sorgente di 1Password e modificarne le impostazioni cosi' da renderli pubblici. Da li', secondo l'azienda, e' stato inserito un malware sul servizio di backend che ha permesso di sottrarre alcuni dati riguardanti utenti statunitensi; l'incidente non ha coinvolto gli utenti europei e canadesi, che si appoggiano a un'infrastruttura separata. Secondo alcune ricostruzioni di stampa comparirebbero nomi, indirizzi email e identificativi di account, un dettaglio che il resoconto ufficiale non specifica nei particolari.

## Cosa non risulta compromesso

L'azienda sostiene che i vault cifrati, cioe' l'archivio vero e proprio delle password, non sarebbero stati ne' consultati ne' scaricati, perche' protetti da una chiave che si genera combinando la password dell'account con una chiave segreta presente solo sul dispositivo dell'utente. Resta comunque il consiglio di diffidare di chiunque, nei prossimi tempi, si presenti come assistenza 1Password per chiedere via email o telefono la password o la chiave segreta dell'account: nessun supporto tecnico serio le richiede mai. Vale anche come promemoria piu' generale per chi lavora con il proprio computer: un test di selezione che chiede di scaricare ed eseguire codice sconosciuto merita sempre qualche verifica in piu' prima di essere aperto.
