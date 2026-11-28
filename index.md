---
title: Informativa sulla privacy — Fitness Quest
lang: it
---

# Informativa sulla privacy — Fitness Quest

**Ultimo aggiornamento: 27 novembre 2026**

Questa informativa descrive come l'applicazione **Fitness Quest** ("l'App") tratta le tue
informazioni. La riservatezza dei tuoi dati è un principio fondante del progetto: **Fitness
Quest non ha server propri, non richiede la creazione di un account e non raccoglie né
trasmette i tuoi dati personali al suo sviluppatore.**

## 1. Titolare del trattamento

Il titolare del trattamento è **Nicholas Papetti**, sviluppatore dell'App.

- **Contatto privacy:** nicholas@nettunoweb.it
- **Sito web:** https://www.nettunoweb.it

Poiché l'App non invia dati a sistemi controllati dallo sviluppatore, il titolare **non ha
accesso** ai tuoi dati personali: questi restano sul tuo dispositivo e, se attivi la
sincronizzazione, nel tuo spazio iCloud privato gestito da Apple.

## 2. In sintesi

- ❌ Nessun account, nessun login.
- ❌ Nessun server dello sviluppatore: i tuoi dati non vengono inviati a noi.
- ❌ Nessuna pubblicità, nessun tracciamento, nessuna profilazione, nessuna vendita di dati.
- ❌ Nessuno strumento di analisi (analytics) di terze parti.
- ✅ I tuoi dati restano sul tuo dispositivo e, a tua scelta, nel tuo iCloud privato.
- ✅ Connessioni esterne solo per funzioni che scegli tu: la ricerca alimenti su Open Food Facts
  e, se inserisci una tua chiave API, l'analisi di pasti e diario con Claude di Anthropic.

## 3. Dati trattati e dove restano

Tutti i dati elencati sono trattati **localmente sul dispositivo** e non sono accessibili allo
sviluppatore.

| Dato | Origine | Finalità | Dove risiede |
|---|---|---|---|
| Attività, calorie, passi, minuti di esercizio, peso, sonno | Apple Salute (HealthKit), previa tua autorizzazione | Calcolo del bilancio calorico e delle statistiche | Dispositivo / Apple Salute |
| Frequenza cardiaca e dati dell'allenamento | Apple Salute / Apple Watch | Zone cardiache in tempo reale e riepilogo | Dispositivo / Apple Salute |
| Allenamenti registrati e percorso GPS (sport all'aperto) | Sensori del dispositivo/Watch | Registrazione dell'allenamento e mappa del percorso | Dispositivo / Apple Salute |
| Profilo (età, sesso, altezza, obiettivi), pasti e diario | Inseriti da te | Personalizzazione di obiettivi e statistiche, funzioni di gioco | Dispositivo (e iCloud privato, se attivo) |
| Immagini della fotocamera | Fotocamera del dispositivo | Scansione dei codici a barre degli alimenti | Elaborate sul momento, non memorizzate |
| Foto dei pasti (facoltative) | Fotocamera o libreria foto, su tua scelta | Riconoscimento degli alimenti e stima dei valori nutrizionali | Inviate ad Anthropic per l'analisi, non memorizzate dall'App |
| Foto del corpo per il check-up corporeo (facoltative, solo maggiorenni) | Fotocamera o libreria foto, su tua scelta | Stima di massa grassa, distribuzione del grasso, tono muscolare e consigli | Inviate ad Anthropic solo quando premi *Analizza*; mai salvate né sincronizzate dall'App. Sul dispositivo resta solo il risultato testuale |
| Pasti dettati a voce (facoltativi) | Microfono, trascritti dal riconoscimento vocale di iOS | Riconoscimento degli alimenti e stima dei valori nutrizionali | L'audio non viene salvato; il testo trascritto è inviato ad Anthropic solo quando premi *Analizza* |
| Riepilogo per il coach (facoltativo) | Profilo, diario e ultimi pasti, pesate, misure, check-up e da Apple Salute calorie attive, passi e allenamenti | Valutazione e consigli personalizzati (Coach del tasto AI e Guida dimagrimento) | Inviato ad Anthropic solo quando lo chiedi; l'ultimo consiglio resta sul dispositivo |
| Chiave API Anthropic (facoltativa) | Inserita da te | Accesso alle funzioni Foto, Voce e Coach | Solo nel Portachiavi del dispositivo |

### Apple Salute (HealthKit)
L'App legge e, con il tuo permesso, scrive dati in Apple Salute. Questi dati **non lasciano il
tuo dispositivo** per essere inviati allo sviluppatore e **non vengono utilizzati per
pubblicità, marketing o data mining**, in conformità alle linee guida di Apple. Puoi revocare
in ogni momento i permessi da *Impostazioni → Salute → Accesso ai dati e dispositivi*.
Unica eccezione, su tua richiesta esplicita: quando chiedi una valutazione al *Coach* (tasto AI)
o nella Guida dimagrimento (*Analizza la mia settimana*), calorie attive, passi e allenamenti
(tipo, durata, calorie, distanza) letti da Salute sono inclusi nel riepilogo inviato ad
Anthropic per generare i consigli (vedi punto 5).

### Posizione (GPS)
Per gli allenamenti all'aperto, l'App usa la posizione per mostrare la mappa e tracciare il
percorso. Il percorso viene salvato insieme all'allenamento in Apple Salute e **non è trasmesso
allo sviluppatore**.

### Fotocamera
La fotocamera è usata per scansionare i codici a barre degli alimenti (immagini elaborate sul
dispositivo, né salvate né trasmesse) e, se usi la funzione *Foto*, per fotografare un pasto.
Le foto dei pasti vengono trasmesse ad Anthropic solo quando premi *Analizza* (vedi punto 5).
Se usi il *Check-up corporeo* (riservato ai maggiorenni), la fotocamera serve per scattare le
foto del corpo: restano solo in memoria finché la schermata è aperta, non vengono salvate nella
libreria, nell'App o su iCloud e sono inviate ad Anthropic solo quando premi *Analizza*.

### Microfono e riconoscimento vocale
Se usi la funzione *Voce*, il microfono registra ciò che detti e il riconoscimento vocale di
iOS lo trascrive in testo. Quando il dispositivo lo supporta la trascrizione avviene in locale;
altrimenti l'audio è elaborato dai server di Apple, come per la dettatura della tastiera
(informativa di Apple su apple.com/legal/privacy). L'audio non viene salvato dall'App e non
viene inviato ad Anthropic: ad Anthropic arriva solo il testo, quando premi *Analizza*.

### Profili collegati
Puoi aggiungere profili collegati (per esempio un familiare) per seguirne alimentazione, peso e
check-up dallo stesso iPhone. I loro dati restano in un archivio separato **solo su questo
dispositivo**: non vengono sincronizzati su iCloud, non vengono letti né scritti in Apple Salute e
non sono accessibili allo sviluppatore. Usa i profili collegati solo con il consenso della persona
interessata. Eliminando un profilo collegato se ne cancellano tutti i dati dall'iPhone.

## 4. Sincronizzazione tramite iCloud

Se hai iCloud attivo, l'App può sincronizzare il tuo profilo e i tuoi dati tra i tuoi
dispositivi utilizzando il **database privato di iCloud (Apple CloudKit)**. Questi dati sono
conservati nel tuo account iCloud personale, sono accessibili solo a te e sono soggetti
all'informativa sulla privacy di Apple. Lo sviluppatore **non può accedervi**. Puoi disattivare
la sincronizzazione dalle impostazioni di iCloud del dispositivo.

## 5. Servizi di terze parti

- **Open Food Facts (openfoodfacts.org):** quando cerchi un alimento o ne scansioni il codice a
  barre, l'App interroga il database pubblico e gratuito Open Food Facts inviando il **termine di
  ricerca o il codice a barre**. Non vengono trasmessi dati identificativi, di salute o del tuo
  profilo. Consulta la privacy policy di Open Food Facts sul loro sito.
- **Apple iCloud:** utilizzato come tuo spazio di archiviazione personale per la
  sincronizzazione (vedi punto 4).

- **Anthropic (anthropic.com) - funzioni facoltative "Foto", "Voce" e "Coach":** se inserisci una
  tua chiave API Anthropic, l'App invia direttamente all'API di Anthropic, e solo quando lo chiedi
  tu:
  - con *Foto* → *Analizza*: la **foto del pasto** (ridimensionata) ed eventuali **note**;
  - con *Voce* → *Analizza*: il **testo trascritto** di ciò che hai dettato;
  - con *Check-up corporeo* → *Analizza*: le **foto del corpo** (ridimensionate) insieme a sesso,
    età, altezza, peso e IMC, misure corporee, obiettivo, livello di attività ed esito del
    check-up precedente;
  - con *Coach* (tasto AI) o *Guida dimagrimento* → *Analizza la mia settimana*: un **riepilogo**
    con età, sesso, altezza, livello di attività, obiettivi, pesate degli ultimi 30 giorni, totali
    giornalieri, nomi e grammi degli alimenti degli ultimi 8 giorni, misure corporee, esito
    dell'ultimo check-up corporeo (solo testo, mai le foto) e, dal profilo principale, calorie
    attive, passi e allenamenti degli ultimi 14 giorni letti da Apple Salute.

  Non vengono mai inviati nome, cognome, email o altri identificativi. Le foto dei pasti e la voce
  non includono profilo, diario o dati di Salute. La richiesta avviene con la tua chiave personale, salvata solo
  nel Portachiavi del dispositivo, e i dati sono trattati da Anthropic secondo la sua informativa
  (anthropic.com/legal/privacy). Lo sviluppatore non riceve né conserva questi dati.
- **Apple (riconoscimento vocale):** vedi il paragrafo "Microfono e riconoscimento vocale".

Queste sono le uniche comunicazioni verso l'esterno effettuate dall'App.

## 6. Base giuridica e finalità (Reg. UE 2016/679 - GDPR)

Il trattamento dei dati avviene sul tuo dispositivo per fornirti le funzionalità dell'App
(esecuzione del servizio da te richiesto) e, per l'accesso ai dati di Salute, sulla base del
**tuo consenso** espresso tramite i permessi di sistema. Puoi revocare il consenso in qualsiasi
momento revocando i permessi o disinstallando l'App.

## 7. Conservazione e cancellazione dei dati

I dati restano sul dispositivo finché usi l'App. Per cancellarli:

- **Dati locali:** disinstalla l'App dal dispositivo.
- **Dati in iCloud:** disattiva la sincronizzazione e/o rimuovi i dati dell'App da
  *Impostazioni → [tuo nome] → iCloud → Gestisci archivio account*.
- **Dati in Apple Salute:** gestiscili o eliminali dall'app Salute; revocare i permessi non
  cancella i dati già presenti in Salute.

## 8. I tuoi diritti

In base al GDPR hai diritto di accesso, rettifica, cancellazione, limitazione, portabilità e
opposizione al trattamento. Poiché tutti i dati sono sotto il tuo esclusivo controllo sul
dispositivo e nel tuo iCloud, puoi esercitare questi diritti direttamente. Per qualsiasi domanda
puoi scrivere a **nicholas@nettunoweb.it**. Hai inoltre il diritto di proporre reclamo al
Garante per la protezione dei dati personali.

## 9. Minori

L'App non è destinata a bambini di età inferiore a 13 anni e non raccoglie consapevolmente dati
di minori. Le informazioni su calorie, allenamento e zone cardiache sono indicative e non
costituiscono un parere medico.

## 10. Sicurezza

Non trasferendo dati verso server dello sviluppatore, l'esposizione dei tuoi dati è ridotta al
minimo. La sicurezza dei dati sul dispositivo e in iCloud è garantita dai meccanismi di Apple
(crittografia del dispositivo e dell'account iCloud).

## 11. Modifiche a questa informativa

Eventuali modifiche saranno pubblicate su questa pagina con l'aggiornamento della data in alto.
L'uso continuato dell'App dopo la pubblicazione delle modifiche ne costituisce accettazione.

## 12. Contatti

Per qualsiasi richiesta relativa alla privacy: **nicholas@nettunoweb.it**
