# Mappe stradali per PaceNote

Strade guidabili e abitati di Toscana, Umbria, Marche, Lazio, Abruzzo, Molise, Campania, Puglia, Basilicata, Calabria, Sicilia e Sardegna, divisi in riquadri da 0,05 gradi. L'app PaceNote ne scarica solo la zona che serve.

## Licenza

Contiene informazioni di [OpenStreetMap](https://www.openstreetmap.org/copyright), © i contributori di OpenStreetMap, rese disponibili con licenza [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Questo database ne è derivato ed è distribuito con la stessa licenza.

## Fonte

Planet ufficiale di OpenStreetMap (copia su AWS Open Data, `osm-pds`). Si tengono le vie con questi `highway`: motorway, trunk, primary, secondary, tertiary, unclassified, residential, living_street e gli svincoli `_link`; e le aree con `landuse` residential, retail, commercial, industrial. Restano i tag highway, ref, name, junction, oneway, landuse.

## Formato

`italia.json` dice la cartella in uso, i byte totali, i byte di ogni file (`parte`) e i riquadri di ogni regione come strisce `[iy, primo ix, ultimo ix]`. I file `00.pnm`, `01.pnm`... messi in fila sono una mappa sola, little endian:

- `PNMA`, versione u32 (2), numero dei riquadri u32;
- per ogni riquadro, ordinati per (ix, iy): ix i32, iy i32, posizione u64, lunghezza u32;
- i blocchi, ciascuno compresso con deflate senza intestazione. Il riquadro (ix, iy) va da `ix * 0,05` a `(ix + 1) * 0,05` gradi di longitudine, e lo stesso per la latitudine con iy.

Un blocco aperto contiene `PNT1`, ix i32, iy i32, poi due elenchi, strade e abitati: numero di elementi u32 e gli elementi, con coordinate in unità da 1e-7 gradi. In coda c'è di nuovo `PNT1`.

Un elemento: relazione u8 (0 via, 1 relazione), id OSM i64; numero di tag u8 e per ciascuno indice u8 (0 highway, 1 ref, 2 name, 3 junction, 4 oneway, 5 landuse), lunghezza u16 e testo UTF-8; numero di punti u32 e per ciascuno lat i32, lon i32; un byte che dice se seguono gli id dei nodi (i64, uno per punto); numero di membri u32 e per ciascuno un byte (1 interno, 0 esterno) e i suoi punti.
