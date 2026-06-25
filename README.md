# JRunalyser

[![Build Status](https://travis-ci.org/pfichtner/jrunalyzer.svg?branch=master)](https://travis-ci.org/pfichtner/jrunalyzer)

**Basato su [jrunalyzer](https://github.com/pfichtner/jrunalyzer) di Peter Fichtner** — versione modernizzata con traduzione italiana.

JRunalyser è un'applicazione Swing per la gestione e visualizzazione di file GPX. Permette di importare, analizzare e confrontare tracciati GPS delle proprie attività sportive.

## Download
Scarica l'ultima release dalla [pagina delle release](https://github.com/pfichtner/jrunalyzer/releases/latest).

## Come eseguirlo
Il JAR è un JAR eseguibile, basta fare doppio clic. In alternativa da riga di comando:
```
java -jar jrunalyser.jar
```

## Funzionalità
- Visualizzazione tracciati come elenco e/o come calendario
- Visualizzazione su mappa (OpenStreetMap)
- Profilo altimetrico, velocità e pendenza
- Statistiche dettagliate del tracciato e statistiche generali
- Segmentazione tracciati per distanza e/o durata
- Evidenziazione parti di tracciato (es. 400m più veloci, miglior distanza in 12 minuti)
- Sovrapposizione di più tracciati
- Rilevamento automatico di tracciati simili
- Supporto waypoint
- **Completamente tradotto in italiano**

## Lingue supportate
- Inglese (default)
- Tedesco
- Italiano (usare `-Duser.language=it` all'avvio)

## Plugin
JRunalyser è modulare. I plugin inclusi:
- **Calendario** — mostra i tracciati in un calendario
- **Mappa** — visualizza tracciati su mappa OSM
- **Profilo** — mostra altitudine, velocità e pendenza come grafico
- **Statistiche** — statistiche del tracciato caricato
- **Statistiche generali** — statistiche aggregate di tutti i tracciati
- **Elenco tracciati** — elenco completo con statistiche
- **Confronto** — confronto tra tracciati simili
- **Segmenti** — statistiche dei segmenti

## Requisiti
- Java 17 o superiore

## Licenza
Copyright 2012-2024 Peter Fichtner — [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)
