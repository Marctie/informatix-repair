---
title: Falsa email a nome di Aquila Logistica diffonde il malware Overlord RAT
date: 2026-12-22
description: Il CERT-AgID segnala una campagna che finge comunicazioni di spedizione per far scaricare un file da 172 megabyte con un trojan di accesso remoto.
---

Il CERT-AgID ha pubblicato il 21 dicembre l'analisi di una nuova campagna che sfrutta il nome di Aquila Logistica, azienda reale del settore dei trasporti, per diffondere un malware chiamato Overlord RAT. Il messaggio avvisa che una spedizione ha lasciato il magazzino e invita a consultare una presunta lettera di vettura, citando persino l'indirizzo email del destinatario per apparire più credibile.

## Un finto portale e un file enorme

Il link contenuto nell'email porta a una pagina ospitata su Google Sites, già segnalata al colosso di Mountain View per la rimozione, che imita un portale documentale con tanto di lucchetti e badge di sicurezza. Solo chi visita la pagina da un computer Windows può scaricare il file proposto, un'immagine disco virtuale chiamata "Invoice 653.vhdx" da ben 172 megabyte. Secondo il CERT-AgID le dimensioni così generose servono probabilmente a rendere più difficile l'analisi automatica da parte degli strumenti di sicurezza online, che spesso hanno un limite sul peso dei campioni da controllare. Chi usa altri sistemi operativi viene invece reindirizzato verso pagine pubblicitarie di investimenti finanziari.

## Cosa fa Overlord RAT

Aprendo il file si innesca una catena di passaggi che porta all'esecuzione di un programma scritto in linguaggio Go, identificato appunto come Overlord RAT: un trojan di accesso remoto che permette a chi lo controlla di muoversi nel sistema, leggere file, vedere lo schermo e intercettare la tastiera della vittima, comunicando con un server esterno. È lo stesso schema visto più volte negli ultimi mesi con false fatture o solleciti di pagamento: cambia il pretesto, ma l'obiettivo resta prendere il controllo del computer.

La regola pratica resta semplice: le comunicazioni di spedizione importanti si verificano chiamando il corriere o l'azienda ai contatti già conosciuti, non cliccando sui link ricevuti via email. E se un presunto documento richiede di scaricare un file del genere per essere aperto, la cosa più sicura è non scaricarlo affatto, qualunque sia il mittente indicato.
