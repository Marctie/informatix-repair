---
title: Falla nel driver touchpad di 239 portatili ASUS, niente patch ma uno strumento per rimuoverlo
date: 2026-12-31
description: ASUS segnala una vulnerabilità nel componente ASGCoInstaller, ormai fuori supporto, e mette a disposizione un tool per eliminare i file a rischio.
---

ASUS ha aggiornato il 30 dicembre le indicazioni su una vulnerabilità, identificata come CVE-2026-137719 e con gravità 7,3 su 10, che riguarda ASGCoInstaller, il componente che installa il driver del touchpad su 239 modelli di portatili ormai fuori dal ciclo di supporto. Il produttore ha chiarito che il driver non riceverà più aggiornamenti: la soluzione proposta non è una patch, ma la rimozione dei file interessati.

## Il problema

ASGCoInstaller carica una libreria da una cartella che può essere modificata anche da un account utente con permessi limitati. Un programma dannoso già presente sul computer potrebbe sostituire quel file con una versione alterata, che verrebbe poi eseguita con privilegi SYSTEM, il livello di accesso più alto in Windows. Va precisato che la falla da sola non permette un attacco dall'esterno: serve che l'aggressore abbia già un modo per eseguire codice sul PC, e in quel caso userebbe questa vulnerabilità per ottenere il controllo completo della macchina.

## Come verificare il proprio portatile

L'elenco dei 239 modelli coinvolti è pubblicato sul sito del NIST. Per controllare il proprio PC si può premere Windows più R, digitare msinfo32 e leggere la voce Modello sistema, poi cercare quella sigla nell'elenco con Ctrl più F. Se il modello compare nella lista, ASUS mette a disposizione sulla propria pagina di supporto un file chiamato ASGCoInstallerRemediation.zip, da circa 730 KB: una volta estratto, basta avviare l'eseguibile e seguire le istruzioni per eliminare i componenti vulnerabili.

Il produttore non ha ancora chiarito se la rimozione comporti la perdita di alcune funzioni avanzate del touchpad o se Windows installi automaticamente un driver generico al posto di quello eliminato. Per chi usa quotidianamente un portatile ASUS di quella fascia d'età, conviene comunque eseguire la verifica: l'operazione richiede pochi minuti e riduce una strada che un eventuale malware potrebbe sfruttare per prendere il controllo del sistema.
