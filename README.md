# ApPadelTour — Pagine legali GitHub Pages

Repository: `appadeltour-legal` (Pubblico)
Utente GitHub: `Peppema15-arch`

## URL attesi, dopo pubblicazione
- Home: https://peppema15-arch.github.io/appadeltour-legal/
- Privacy Policy: https://peppema15-arch.github.io/appadeltour-legal/privacy/
- Eliminazione account: https://peppema15-arch.github.io/appadeltour-legal/elimina-account/

## Pubblicazione
1. Crea il repository **pubblico** `appadeltour-legal` su GitHub, senza inizializzarlo con README.
2. Carica **il contenuto** di questo ZIP nella root del repository (index.html, style.css, privacy/, elimina-account/, .nojekyll); non una cartella contenitore e non il file ZIP.
3. Vai in Settings > Pages > Build and deployment.
4. Seleziona Source: **Deploy from a branch**, Branch: `main`, Folder: `/(root)`, poi Save.
5. Apri i tre URL e verifica che siano accessibili senza login, incluso il pulsante email.
6. In Google Play Console, inserisci i due URL nei campi Privacy Policy e Richiesta eliminazione account.

## Attenzione — revisione necessaria PRIMA di pubblicare come informativa definitiva
La Privacy Policy è una BOZZA basata sulle funzioni riscontrate nel progetto; non equivale ad audit GDPR completo.
Verificare:
- eventuale indirizzo fisico/altre informazioni del titolare necessarie;
- Supabase: area geografica hosting, sub-responsabili, trasferimenti e periodo conservazione log;
- fornitore email transazionale (es. Resend) e ruolo contrattuale;
- tempi di retention e backup, procedure effettive per richieste per email;
- responsabilità del gestore per i dati inseriti dei giocatori e loro informazione;
- eventuali SDK, crash analytics, telemetria o altri servizi aggiunti in futuro;
- dichiarazioni Google Play Data safety coerenti con i dati realmente trattati.

## Collegamento nell'app Flutter
La schermata `support_privacy_screen.dart` legge attualmente le variabili compile-time `PRIVACY_POLICY_URL` e `SUPPORT_EMAIL`. Aggiungile al tuo file locale `release-config.json` (da non pubblicare), insieme alle chiavi Supabase già presenti:

    "PRIVACY_POLICY_URL": "https://peppema15-arch.github.io/appadeltour-legal/privacy/",
    "SUPPORT_EMAIL": "privacy@getnesori.com"

In seguito ricompila incrementando la versione build prima del successivo caricamento su Play Console. Verifica anche che il link sia effettivamente apribile nella UI.

Non caricare password, keystore, file .env o dati personali nel repository GitHub.
