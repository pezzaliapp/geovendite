# GeoVendite

PWA commerciale locale per importare file Excel di clienti, vendite e ordini, analizzare fatturato, ordinato/inevaso, trasporti addebitati, agenti, macchine e mappa clienti.

## Pubblicazione su GitHub

```bash
git clone https://github.com/pezzaliapp/geovendite.git
cd geovendite
cp -R /percorso/della/cartella/geovendite-pwa/* .
git add .
git commit -m "Prima versione PWA GeoVendite"
git push origin main
```

Poi abilita GitHub Pages da **Settings > Pages > Deploy from branch > main / root**.

## File richiesti dall'app

- ordini Excel
- vendite Excel
- clienti Excel

I dati restano nel browser. La georeferenziazione usa OpenStreetMap/Nominatim solo quando premi il pulsante dedicato.


## Aggiornamento v16
- Marker ordinato in rosso per maggiore leggibilità.
- Andamento mese su mese per cliente.
- Comparazione con anno precedente o con anno selezionato.


## v16
- Confronto mese su mese selezionabile per Venduto + Ordinato, Solo Venduto, Solo Ordinato e Trasporti.
- La comparazione può usare la selezione principale oppure una modalità dedicata nel riquadro andamento cliente.


## v16
- Corretto confronto mese su mese: venduto + ordinato, solo venduto, solo ordinato e trasporti.
- Aggiunta riga Totale anno nella comparazione.


## v18
- Vendite: le righe con Causale Magazzino **V2** (storno) vengono conteggiate in negativo su prezzo netto di vendita, importo consegnato e quantità consegnata, così venduto, pezzi e andamenti mensili risultano al netto dei resi.

## v19
- Mappa: se il file clienti non ha indirizzi (es. rubrica contatti), la provincia viene ricavata dalla zona del file vendite e ogni cliente compare sulla mappa in posizione provinciale provvisoria, leggermente distanziato dagli altri.
- Corretto il messaggio di stato dopo l'importazione (prima restava fermo su "Carica i tre Excel e importa").

## v20
- I clienti con saldo negativo o a zero (più storni V2 che vendite) non vengono più nascosti: le loro righe entrano in totali, mappa, classifica e righe analizzate.
