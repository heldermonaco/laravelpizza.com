# Manuale Utente – LaravelPizza.com

Guida pratica per chi usa la piattaforma meetup (partecipanti e organizzatori).

## Per i partecipanti

### 1. Esplorare gli eventi
- Vai sulla homepage o sulla sezione **Eventi**.
- Filtra per data, città o tag.
- Apri la scheda di un evento per vedere descrizione, orario, luogo e posti disponibili.

### 2. Registrarsi e accedere
- Clicca su **Registrati** / **Accedi** (in alto a destra).
- Puoi usare email + password oppure login social se configurato (Google, GitHub, ecc.).
- Dopo il login puoi gestire il tuo profilo e le iscrizioni.

### 3. Iscriverti a un evento (RSVP)
- Nella pagina dell’evento clicca **Partecipa** o **Iscriviti**.
- Conferma i dettagli e ricevi la conferma via email (se le notifiche sono attive).
- Puoi cancellare l’iscrizione dalla tua area personale o dalla scheda evento.

### 4. Area personale
- Visualizza gli eventi a cui sei iscritto.
- Modifica i dati del profilo e le preferenze di notifica.
- Gestisci le preferenze sulla privacy (GDPR).

## Per gli organizzatori

### 1. Accesso al pannello di amministrazione
- Accedi con un account che ha i permessi di organizzatore/admin.
- Vai su `/admin` (Filament).

### 2. Creare e gestire eventi
- Dal menu **Meetup → Events** crea un nuovo evento.
- Compila titolo, descrizione, data/ora, luogo, capacità e immagini.
- Pubblica l’evento quando è pronto.

### 3. Gestire le iscrizioni
- Visualizza l’elenco dei partecipanti per ogni evento.
- Esporta le liste se necessario.
- Invia comunicazioni di gruppo (se il modulo Notify è attivo).

### 4. Configurare il tema e i contenuti
- Il frontend pubblico è gestito dal **Meetup Theme** (Folio + Volt).
- Modifica testi, sezioni e layout dalle risorse del tema e dai blocchi CMS.
- Dopo ogni modifica CSS/JS esegui `npm run build` nella cartella del tema.

## Domande frequenti

**Non ricevo le email di conferma**  
Controlla lo spam e verifica che le code/queue e il mailer siano configurati correttamente nell’ambiente.

**Come cambio lingua?**  
Usa il selettore lingua presente nell’header (se attivo). La localizzazione è gestita dal modulo Lang.

**Posso contribuire al codice?**  
Sì! Leggi il [README principale](../README.md) e [CONTRIBUTING.md](../.github/CONTRIBUTING.md). Apri una PR dal tuo fork.

---

Questo manuale è un punto di partenza. Se trovi parti poco chiare o mancanti, apri una issue o una PR migliorando questo file.
