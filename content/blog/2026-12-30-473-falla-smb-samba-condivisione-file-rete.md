---
title: Una falla in Windows e Samba espone le cartelle condivise in rete, sfruttata da giorni
date: 2026-12-30
description: Una vulnerabilità nella firma delle sessioni SMB permette di manomettere i file condivisi su una rete locale; il CSIRT Italia segnala attacchi attivi dal 26 dicembre.
---

Il CSIRT Italia ha segnalato che una vulnerabilità nel protocollo di condivisione file SMB, usato sia da Windows sia dal software open source Samba, viene sfruttata attivamente dal 26 dicembre. Il problema, identificato come CVE-2026-126983, riguarda la versione 3.1.1 del protocollo e in particolare il modo in cui vengono firmate le sessioni con l'algoritmo AES-GMAC.

## Cosa rischia chi condivide file in rete

Chi si trova sulla stessa rete della vittima, ad esempio intercettando il traffico su una rete Wi-Fi condivisa o aziendale, può sfruttare un riutilizzo del codice usato per firmare i pacchetti e ricavare la chiave con cui vengono generate le firme valide. Da quel momento può falsificare le richieste scambiate durante una sessione SMB attiva, leggendo, modificando o cancellando file con gli stessi permessi dell'utente collegato. Non serve violare una password: basta trovarsi in una posizione intermedia sulla rete al momento giusto. Il rischio riguarda soprattutto reti aziendali o condivise con più dispositivi, non il normale uso di internet da casa con un solo computer.

## Cosa fare

Il progetto Samba ha già rilasciato le versioni corrette 4.25.3, 4.24.10 e 4.23.14, che rimuovono l'algoritmo vulnerabile dalla lista di quelli accettati. Per chi usa un server Samba non ancora aggiornabile, è possibile disattivare manualmente l'algoritmo problematico nella configurazione. Per Windows, che al momento non ha una patch dedicata, Microsoft indica solo una mitigazione tramite un'impostazione avanzata del sistema, che richiede un riavvio e può rallentare leggermente il trasferimento dei file.

Per chi ha un NAS, un server di backup o cartelle condivise tra più computer in ufficio, la cosa più semplice è verificare che il firmware o il sistema operativo del dispositivo di condivisione sia aggiornato all'ultima versione disponibile, e farsi aiutare da un tecnico a controllare la configurazione se non si è sicuri di come intervenire sulle impostazioni di sicurezza della rete.
