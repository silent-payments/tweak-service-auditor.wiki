# Storage Requirements

```
# mainnet (blocks 0-910952) 8.20.2025
## Core 352 Index
5.1G    bitcoin/indexes/bip352 # sjors->macgyver13/location-index_bip352-index [407b5fa3a6]
1.7G    bitcoin/indexes/bip352ct # sjors->macgyver13/location-index_bip352-index [407b5fa3a6]
12G     bitcoin/indexes/blockfilter
2.6G    bitcoin/indexes/locations # romanz->macgyver13/location-index_bip352-index [407b5fa3a6]
59G     bitcoin/indexes/txindex

## Blindbit v1
380M    blindbit-oracle/data/filters # setavenger v1 [a6a5e87]
8.6M    blindbit-oracle/data/headers
14M     blindbit-oracle/data/headers-inv
605M    blindbit-oracle/data/spent-filter
1.8G    blindbit-oracle/data/spent-index
24K     blindbit-oracle/data/tweak-index
5.1G    blindbit-oracle/data/tweak-index-dust
4.3G    blindbit-oracle/data/tweaks
5.2G    blindbit-oracle/data/utxos 

## Blindbit v2 ~3 hours 20 minutes 
blindbit-static sync from 709000 to 912904 
54G     pebbledb/db/*

## Frigate (blocks 800000-910952) ~56 hours (~1,976 blocks/hour)
11G db/frigate.duckdb
```