# [Tēzaura ieteikumu perēkļa](https://github.com/kenryhraval/tezaurs-suggestion-review) izvietošana

## Lokālā vide

Compose fails palaiž tikai datubāzi. Lietotni palaiž atsevišķi ar Maven un Vite.

```bash
cd local && docker compose up -d
```


## Testēšanas vide

Izvietošanai personīgā serverī. Compose fails palaiž backend, frontend, datubāzi un proxy.

```bash
cd standalone && docker compose up -d --pull always
```

## Produkcijas vide

Izvietošanai esošajā infrastruktūrā ar eksistējošo datubāzi un proxy. Compose fails palaiž backend un frontend konteinerus.

```bash
cd production && docker compose up -d --pull always
```
