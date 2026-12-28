---
title: Falso sito della Regione Toscana diffonde un malware per Android via SMS
date: 2026-12-28
description: Il CERT-AgID segnala una campagna di smishing che installa il trojan BTMob RAT travestito da app Toscana Salute.
---

Il CERT-AgID, il centro di risposta agli incidenti informatici dell'Agenzia per l'Italia Digitale, ha segnalato il 23 dicembre una nuova campagna di smishing che prende di mira gli utenti Android con un falso sito della Regione Toscana. L'obiettivo è installare un trojan di accesso remoto chiamato BTMob RAT, capace di prendere il controllo del telefono.

## Come funziona la truffa

Tutto parte da un SMS con un link a una pagina che copia grafica e logo del portale regionale, con un riferimento al Fascicolo Sanitario Italiano. Aprendo la pagina parte in automatico il download di un file chiamato "Regione Toscana.apk", presentato come l'app ufficiale Toscana Salute. Trattandosi di un file esterno al Play Store, per installarlo la vittima deve attivare manualmente il permesso per le fonti sconosciute, un passaggio che dovrebbe sempre far scattare un campanello d'allarme. A quel punto compare una finta schermata di Google Play che propone un presunto aggiornamento, e con quello viene installato il malware vero e proprio.

## Cosa rischia chi lo installa

Una volta dentro, BTMob RAT sfrutta i servizi di accessibilità di Android per prendere il controllo del dispositivo: può acquisire screenshot dello schermo, intercettare e inviare SMS, con il rischio concreto di furto dei codici OTP usati per confermare pagamenti e accessi, e mostrare schermate sovrapposte false per carpire PIN e password. Nel codice sono presenti anche riferimenti a servizi VPN, usati probabilmente per rendere più difficile l'analisi del malware.

Il CERT-AgID ricorda le regole di base: scaricare le app sempre dagli store ufficiali, non installare mai file APK ricevuti tramite link, e diffidare degli SMS che segnalano documenti, aggiornamenti sanitari o pratiche da sbrigare con urgenza. L'app Toscana Salute vera è disponibile solo sul Google Play Store, e il sito ufficiale della Regione è regione.toscana.it.

Chi ha già installato il file sospetto dovrebbe disinstallarlo subito, cambiare le password usate di recente sul telefono e, in caso di dubbi su un addebito o un accesso non autorizzato, farsi dare un'occhiata al dispositivo da chi se ne intende prima di continuare a usarlo per pagamenti o home banking.
