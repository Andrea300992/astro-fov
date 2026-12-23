# Astro-FOV · Simulatore Campo Inquadrato Universale

Web app single-file (`index.html`) per simulare il campo inquadrato (FOV), confrontare due setup astrofotografici e pianificare riprese deep-sky.
https://andrea300992.github.io/astro-fov/

## Funzionalità
- **Setup universale:** database di telescopi e camere raggruppati per brand, supporto a valori personalizzati, riduttori/barlow e salvataggio automatico nel browser.
- **Singolo o confronto:** analisi Crop equivalente, traduttore FWHM/HFR e simulazione PSF su griglia pixel.
- **Mappa celeste interattiva:** survey reali CDS HiPS (DSS2, PanSTARRS, SDSS9, Hα) con pan, zoom, pinch-to-zoom mobile, stretch, riquadri FOV trasparenti, schermo intero (anche con `Esc`, fino a 1400 px) e pillola verde toggleabile con nome dell'oggetto (salvata in `localStorage`).
- **Riconoscimento oggetti sulla mappa:** click/tap con ricerca locale e SIMBAD TAP (arricchimento nome comune da `ident`), mirino con stato, legenda fissa e popup multi-candidato.
- **Target predefinito e link:** `M31` di default, salvataggio/ripristino dell'oggetto predefinito nel browser e supporto URL `#target=` / `?target=` (anche con `#setup=`).
- **Telemetria & Pianificatore:** calcolo Suitability (`px/FWHM`), stima ore di integrazione SNR, seeing automatico da SQM/Bortle, effemeridi notturne multi-mese, evidenziazione e scroll automatico della riga attiva, fissaggio in cima per oggetti fuori filtro/SIMBAD e ricerca live (locale + SIMBAD) nella barra cataloghi.
- **Utility:** Modalità Notte (filtro rosso), lingua IT/EN e condivisione del setup via link.


