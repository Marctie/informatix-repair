---
title: Falla zero-day in Exchange Server, per ora niente patch definitiva
date: 2026-12-14
description: Microsoft conferma attacchi reali contro una vulnerabilità di Outlook Web Access sui server Exchange installati in azienda; esiste solo una mitigazione temporanea.
---

Microsoft ha reso nota il 6 dicembre una vulnerabilità critica in Outlook Web Access (OWA), l'interfaccia web di Exchange Server per le aziende che gestiscono la posta su un proprio server anziché affidarsi a Exchange Online. La falla, identificata come CVE-2026-145693 e con un punteggio di gravità di 9,3 su 10, risulta già sfruttata in attacchi reali secondo quanto riportato da più testate specializzate, tra cui BleepingComputer e HelpNetSecurity. L'agenzia statunitense CISA l'ha inserita nel proprio catalogo delle vulnerabilità note e attivamente sfruttate.

## Come avviene l'attacco

A differenza di molte falle che richiedono credenziali rubate, questa si attiva con una semplice email: basta che la vittima la apra nel browser tramite OWA perché lo script dannoso contenuto nel messaggio prenda il controllo della sessione già autenticata. Da quel momento l'attaccante può leggere la posta della vittima e inviare messaggi a suo nome, aprendo la strada a frodi e ulteriori attacchi verso colleghi e clienti. Exchange Online, la versione in cloud inclusa in Microsoft 365, non è interessata: il problema riguarda solo i server installati fisicamente in azienda.

## Nessuna correzione definitiva, solo una mitigazione

Con l'aggiornamento di dicembre Microsoft ha rilasciato una serie di correzioni per Exchange Server, ma non quella specifica per questa falla, che arriverà in un pacchetto successivo. Nel frattempo l'unica difesa è una mitigazione temporanea basata su una regola di sicurezza già usata in giugno per un problema simile, da applicare tramite lo strumento Exchange On-premises Mitigation Tool.

Chi gestisce un server di posta aziendale, direttamente o tramite un tecnico esterno, dovrebbe verificare quanto prima se la mitigazione è già attiva: molti amministratori l'avevano disattivata dopo la falla di giugno, pensando che il problema fosse chiuso, e si sono trovati di nuovo scoperti.
