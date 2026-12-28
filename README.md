# Tēzaura ieteikumu perēkļa izvietošana

Compose faili [Tēzaura ieteikumu perēkļa](https://github.com/kenryhraval/tezaurs-suggestion-review) palaišanai. Lietotnes konteineru attēlus publicē lietotnes repozitorija CI.

Katrai videi ir sava mape ar `compose.yml` un `.env.example`. Videi atbilstošajā mapē izveidojiet un aizpildiet `.env` pēc parauga un palaidiet komandas tajā. Lietotne sagaida eksistējošas `dict` un `incubator` shēmas izmantotajā datubāzē. Lietotnes migrācija tām līdzās izveido `review` shēmu. **Lokālajai videi un atsevišķam serverim nepieciešamas datu kopijas**, kuras pieejamas [tēzaurs.lv repozitorijā](https://github.com/LUMII-AILab/Tezaurs_platform). Pirms palaišanas lejuplādējiet `.pgsql.gz` failus un iekš `.env` norādiet to ceļus.

<details>
<summary>Lokālā vide</summary>

Compose fails palaiž tikai datubāzi. Lietotni palaiž atsevišķi ar Maven un Vite, kā aprakstīts lietotnes repozitorijā.

```bash
cd local && docker compose up -d
```
</details>

<details>
<summary>Testēšanas vide</summary>

Izvietošanai personīgā serverī. Compose fails palaiž backend, frontend, datubāzi un proxy ([Caddyfile](standalone/Caddyfile)).

```bash
cd standalone && docker compose up -d --pull always
```
</details>

<details>
<summary>Produkcijas vide</summary>

Izvietošanai esošajā tēzaurs.lv infrastruktūrā. Compose fails palaiž backend un frontend konteinerus. Izmanto eksistējošo datubāzi un proxy.

```bash
cd production && docker compose up -d --pull always
```
</details>
