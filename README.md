# LS029 · Ricerca corse

**Strumento digitale per la consultazione delle corse della linea LS029 e la visualizzazione dei relativi percorsi su mappa.**

---

## Descrizione del progetto

**LS029 · Ricerca corse** è un'applicazione web sviluppata per facilitare la consultazione degli orari e dei percorsi delle corse appartenenti alla linea extraurbana LS029, operante nell'area di Brescia, Gussago, Rodengo Saiano, Ome e Monticelli Brusati.

Il progetto nasce con l'obiettivo di rendere più immediata la ricerca delle corse, consentendo di individuare rapidamente le partenze da una determinata fermata e di visualizzare graficamente il percorso associato a ciascun servizio.

L'interfaccia integra un sistema di ricerca degli orari con una cartografia interattiva, offrendo in un'unica pagina le principali informazioni relative alle corse.

## Funzionalità principali

### Ricerca delle corse

L'applicazione permette di consultare le corse attraverso tre criteri di selezione:

- **Direzione:** selezione della direzione di viaggio.
- **Fermata di partenza:** scelta della fermata dalla quale si desidera consultare le partenze.
- **Tipo di giornata:** distinzione tra lunedì–venerdì, sabato e giorni festivi.

I risultati vengono filtrati automaticamente in base ai criteri selezionati e ordinati cronologicamente.

### Informazioni sulle corse

Per ogni servizio vengono visualizzate le seguenti informazioni:

| Campo | Descrizione |
|---|---|
| Linea | Identificativo della linea LS029 |
| Fermata di partenza | Fermata dalla quale ha origine la corsa selezionata |
| Orario | Orario di partenza |
| Destinazione | Destinazione finale del servizio |
| Tipo corsa | Classificazione del servizio (SCO, VSCO, FER, FEST) |
| Veletta | Codice identificativo visualizzato sul veicolo |

### Visualizzazione cartografica

Ogni corsa può essere associata a una specifica variante di percorso, rappresentata attraverso una mappa interattiva.

La cartografia consente di:

- Visualizzare il tracciato della corsa selezionata.
- Individuare geograficamente il percorso effettuato.
- Esplorare la mappa attraverso le normali funzionalità di navigazione e ingrandimento.
- Confrontare visivamente le diverse varianti di percorso.

La selezione di una corsa nella tabella determina automaticamente il caricamento del relativo tracciato.

## Tecnologie utilizzate

Il progetto è stato realizzato utilizzando tecnologie web standard, senza necessità di un backend o di un database remoto.

| Tecnologia | Utilizzo |
|---|---|
| HTML5 | Struttura e organizzazione della pagina |
| CSS3 | Impaginazione, grafica e adattamento ai dispositivi |
| JavaScript | Gestione dei dati, filtri e interazioni |
| Leaflet | Visualizzazione della cartografia interattiva |
| OpenStreetMap | Cartografia di base |
| JSZip | Lettura ed estrazione dei file KMZ |
| toGeoJSON | Conversione dei dati KML in GeoJSON |

I percorsi sono archiviati localmente nel repository in formato KMZ e vengono caricati dinamicamente in funzione della corsa selezionata.

Per evitare download ripetuti, i percorsi già caricati vengono conservati in una cache durante la sessione di utilizzo.

## Struttura del repository

Il progetto è organizzato secondo la seguente struttura:

```text
LS029-ricerca-corse/
│
├── index.html
│
├── mappe/
│   ├── percorso_1.kmz
│   ├── percorso_2.kmz
│   ├── percorso_3.kmz
│   └── ...
│
└── README.md
```

- `index.html`: contiene l'interfaccia, la logica applicativa e i dati relativi alle corse.
- `mappe/`: raccoglie i file KMZ contenenti le geometrie dei percorsi.
- `README.md`: documentazione del progetto.

## Organizzazione dei dati

Gli orari sono organizzati all'interno del codice JavaScript in tre sezioni distinte:

- `weekday`: corse dal lunedì al venerdì;
- `saturday`: corse del sabato;
- `holiday`: corse dei giorni festivi.

Ogni corsa è rappresentata da un oggetto contenente le principali informazioni del servizio e il riferimento al relativo file KMZ.

La struttura dei dati è stata progettata per consentire l'aggiornamento degli orari e l'aggiunta di nuove corse senza dover intervenire sulla logica generale dell'applicazione.

## Pubblicazione e accessibilità

L'applicazione è pubblicata tramite **GitHub Pages**, servizio di hosting statico che permette di rendere disponibile la pagina attraverso un indirizzo web pubblico.

Non è richiesta alcuna installazione da parte dell'utente: il servizio è consultabile direttamente tramite un browser web, sia da computer sia da dispositivi mobili.

La pagina utilizza risorse cartografiche e librerie esterne; per il corretto funzionamento è pertanto necessaria una connessione a Internet.

## Aggiornamenti e manutenzione

La struttura del progetto permette di aggiornare separatamente i dati delle corse e i relativi percorsi.

In particolare:

1. Gli orari possono essere modificati nelle rispettive sezioni del codice JavaScript.
2. I nuovi percorsi possono essere aggiunti nella cartella `mappe/`.
3. Il riferimento al file KMZ deve corrispondere esattamente al nome del file presente nella cartella.
4. Le modifiche pubblicate sul repository vengono successivamente recepite da GitHub Pages.

Questa organizzazione consente di mantenere aggiornato il progetto senza dover ricostruire l'intera applicazione.

## Note

Il progetto è uno strumento indipendente di consultazione e visualizzazione dei servizi della linea LS029.

Non costituisce un servizio ufficiale di informazione all'utenza e non sostituisce gli orari, gli avvisi e le comunicazioni pubblicati dal gestore del servizio.

I dati e le rappresentazioni dei percorsi sono soggetti ad aggiornamento e verifica. Per informazioni ufficiali relative al servizio, si invita a fare riferimento ai canali istituzionali del gestore.

---

**Progetto:** LS029 · Ricerca corse  
**Tipologia:** Applicazione web statica  
**Tecnologie:** HTML, CSS, JavaScript, Leaflet  
**Hosting:** GitHub Pages
