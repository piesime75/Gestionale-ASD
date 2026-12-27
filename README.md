UN NODO ALLA VOLTA ASD - VERSIONE 7

AVVIO
1. Estrai lo ZIP.
2. Per la prova locale apri index.html in Chrome o Edge.
3. Per Google Drive pubblica index.html su GitHub Pages tramite HTTPS.
4. Non inserire dati personali reali prima di aver verificato autorizzazioni e protezioni.

NUOVA SEZIONE RICEVUTE
- Registra pagamenti di quote, tessere, corsi, attivita' e altre causali.
- La numerazione e' proposta per anno e va verificata prima dell'emissione.
- Stato Emessa: genera una entrata contabile collegata, senza duplicarla in successive modifiche.
- Stato Annullata: conserva la ricevuta nel registro e rimuove l'entrata collegata.
- Pulsante PDF: apre la stampa del browser; scegli Salva come PDF.
- Le ricevute non sono automaticamente fatture. Verifica il corretto documento fiscale.
- I dati ASD nei documenti sono: C.F. 96615700588, Via Vittorio Caprioli 92, 00139 Roma (RM).

GOOGLE DRIVE (CONFIGURAZIONE NECESSARIA)
1. In Google Cloud Console crea un progetto e abilita Google Drive API.
2. Configura la schermata di consenso OAuth e aggiungi i due utenti di test
   se l'app e' in modalita' Testing.
3. Crea un client OAuth 2.0 di tipo Applicazione web.
4. Tra le origini JavaScript autorizzate aggiungi l'origine HTTPS di GitHub Pages,
   per esempio https://NOMEUTENTE.github.io (senza il percorso del repository).
5. Nella sezione Google Drive della web app incolla il Client ID (NON il client secret).
6. Clicca Accedi con Google e autorizza l'accesso.
7. Clicca Crea archivio su Drive, copia l'ID file e condividi il file dal sito Google Drive
   con il tesoriere (accesso limitato, non pubblico).
8. Il tesoriere deve autorizzare l'app con il proprio account e usare lo stesso ID file.
9. Ad ogni nuova sessione, autorizza Google e CARICA prima l'archivio dal Drive.
10. Durante la sessione autorizzata le modifiche vengono salvate dopo circa 2 secondi.
    Se il token scade, l'app segnala l'errore e occorre riconnettersi.

IMPORTANTI LIMITAZIONI
- L'integrazione Google Drive e' predisposta ma non e' stata collaudata con
  credenziali OAuth reali: serve la tua configurazione Google Cloud.
- La sincronizzazione e' basata su un unico file JSON e NON e' multiutente simultanea.
- Il controllo della data di modifica riduce i rischi di sovrascrittura, ma non offre
  blocco transazionale o risoluzione automatica dei conflitti.
- Mantieni backup JSON manuali e controlla sempre lo stato del salvataggio.
- Non condividere pubblicamente l'archivio JSON: contiene dati personali in chiaro.
- La stampa PDF usa il browser, non genera automaticamente un file PDF sul Drive.
- La contabilità e' un riepilogo gestionale, da riconciliare con le registrazioni effettive.
