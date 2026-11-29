---
title: Falsa verifica Cloudflare su un sito di scuola diffonde il nuovo malware Olympic
date: 2026-11-29
description: Il CERT-AgID ha scoperto una pagina trappola ospitata su un istituto scolastico italiano che, con la tecnica ClickFix, installa un trojan di accesso remoto mai osservato prima.
---

Il 27 novembre il CERT-AgID, il centro di sicurezza informatica dell'Agenzia per l'Italia Digitale, ha segnalato una nuova campagna che sfrutta il sito web di un istituto scolastico italiano per diffondere malware. I criminali hanno compromesso un sottodominio della scuola, ma l'agenzia non ha chiarito come: potrebbe trattarsi di una password debole, di un plugin non aggiornato o di una falla del gestore del sito.

## Come funziona la truffa ClickFix

La pagina mostra una finta verifica di sicurezza, identica nell'aspetto al controllo CAPTCHA di Cloudflare, e chiede di dimostrare di non essere un robot. Per farlo invita ad aprire PowerShell su Windows, incollare un contenuto con CTRL+V e premere Invio. Il comando da eseguire non va digitato: viene copiato in automatico negli appunti del computer non appena la pagina si carica, grazie a un codice nascosto nell'HTML. Chi segue le istruzioni scarica ed esegue senza saperlo un file chiamato Beautifull.exe.

## Un malware mai visto prima

Quel file avvia una catena di programmi che installano un trojan di accesso remoto battezzato Olympic, nella versione 0.1.0. Il CERT-AgID non aveva riscontri precedenti su questo malware, quindi lo considera una novità assoluta. Una volta attivo, permette ai criminali di raccogliere informazioni sul dispositivo e sui browser installati, catturare schermate, agire sui file salvati e, se necessario, disinstallarsi per non lasciare traccia, tutto tramite un server di comando remoto.

Le verifiche di sicurezza reali, quelle di Cloudflare comprese, non richiedono mai di aprire il terminale o PowerShell: si risolvono con un clic sulla pagina stessa. Se un sito, anche se sembra affidabile come quello di una scuola o di un ente, chiede di eseguire un comando per proseguire, la cosa più sicura è chiudere la pagina. Chi vuole capire cosa conteneva il testo copiato può incollarlo in un semplice file di testo invece che nel terminale, senza alcun rischio.
