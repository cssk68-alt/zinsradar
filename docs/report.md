# Lauf-Report 2026-12-08

Erstellt: 2026-12-08T17:55:43+00:00

## Zusammenfassung

| Kennzahl | Wert |
| --- | ---: |
| Quellen gesamt | 28 |
| Quellen mit Treffer | 19 |
| Quellen durch robots.txt uebersprungen | 1 |
| Quellen ohne Treffer | 8 |
| Rohtreffer | 272 |
| Angebote nach Dedupe | 203 |
| Angebote im Ergebnis | 203 |
| davon stale | 66 |
| Laufzeit (s) | 126.2 |

### Extraktionsstufen

| Stufe | Angebote |
| --- | ---: |
| Stufe 2 | 203 |

### Welche Quelle lief auf welcher Stufe

| Quelle | Stufe | Methode | Treffer | Hinweis |
| --- | :-: | --- | ---: | --- |
| weltsparen.de | 2 | css_heuristik | 4 |  |
| check24.de | 2 | css_heuristik | 4 |  |
| biallo.de | 2 | css_heuristik | 6 |  |
| finanzfluss.de | 2 | css_heuristik | 11 |  |
| durchblicker.at | 2 | css_heuristik | 2 |  |
| bankenrechner.at | - | - | 0 | S1/json_endpoint: kein json_endpoint in sources.yaml; S1/jsonld: kein <script type=application/ld+json> gefund |
| spaarrente.nl | 2 | css_heuristik | 49 |  |
| raisin.nl | - | - | 0 | S1/json_endpoint: HTTP 404; S1/jsonld: ld+json vorhanden, aber ohne verwertbares Zinsangebot; S2/css_konfiguri |
| moneyvox.fr | 2 | css_heuristik | 21 |  |
| raisin.fr | 2 | css_heuristik | 8 |  |
| confrontaconti.it | - | - | 0 | HTTP 403 |
| tucapital.es | 2 | css_heuristik | 2 |  |
| bankier.pl | 2 | css_heuristik | 7 |  |
| compricer.se | 2 | css_heuristik | 46 |  |
| bankinter.pt | - | - | 0 | HTTP 404 |
| ing.de | 2 | css_heuristik | 2 |  |
| consorsbank.de | 2 | css_heuristik | 1 |  |
| comdirect.de | - | - | 0 | HTTP 404 |
| traderepublic.com | - | - | 0 | S1/json_endpoint: kein json_endpoint in sources.yaml; S1/jsonld: kein <script type=application/ld+json> gefund |
| santander.de | - | - | 0 | HTTP 404 |
| openbank.de | 2 | css_heuristik | 2 |  |
| klarna.com | - | - | 0 | S1/json_endpoint: HTTP 202; S1/jsonld: kein <script type=application/ld+json> gefunden; S2/css_konfiguriert: c |
| tagesgeld.info | 2 | css_heuristik | 25 |  |
| tagesgeldvergleich.com | 2 | css_heuristik | 10 |  |
| verivox.de | - | - | 0 | robots.txt HTTP 503 (Serverfehler) |
| finanztip.de | 2 | css_heuristik | 10 |  |
| spaarrente.nl | 2 | css_heuristik | 49 |  |
| compricer.se | 2 | css_heuristik | 46 |  |


## Nachbereinigung des Altbestands

Uebernommene Vortagseintraege durchlaufen dieselben Qualitaetsfilter
wie frische Treffer. Was dabei aufgefallen ist:

* Land-Dopplungen im Altbestand aufgeloest: 8 Eintraege verschmolzen

## Sprung zum Vortag groesser als erlaubt - Vortagswert behalten (3)

- **MIEDŹ** (PL): 3.25 % -> 0.87 % (-2.38 pp) [Quelle: bankier.pl]
- **ZŁOTO** (PL): 2.39 % -> 0.31 % (-2.08 pp) [Quelle: bankier.pl]
- **ROPA** (PL): 2.96 % -> 0.07 % (-2.89 pp) [Quelle: bankier.pl]

## Weit ueber EZB-Landesdurchschnitt - Flag 'pruefen' (22)

- **GEFA Bank** (DE): 3.9 % vs. EZB 0.54 % (+3.36 pp)
- **pbb direkt** (DE): 3.8 % vs. EZB 0.54 % (+3.26 pp)
- **comdirect** (DE): 3.76 % vs. EZB 0.54 % (+3.22 pp)
- **Comdirect-Bank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Commerzbank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Consorsbank** (FR): 3.8 % vs. EZB 0.05 % (+3.75 pp)
- **ING Deutschland** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Banco do Brasil** (DE): 3.68 % vs. EZB 0.54 % (+3.14 pp)
- **Kommunalkredit Invest** (AT): 3.7 % vs. EZB 0.5 % (+3.2 pp)
- **SIGNAL IDUNA** (DE): 3.61 % vs. EZB 0.54 % (+3.07 pp)
- **MyInvestor** (ES): 3.25 % vs. EZB 0.17 % (+3.08 pp)
- **Crédit Agricole** (DE): 4.1 % vs. EZB 0.54 % (+3.56 pp)
- **Distingo** (DE): 3.95 % vs. EZB 0.54 % (+3.41 pp)
- **Chase** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Bigbank** (DE): 3.9 % vs. EZB 0.54 % (+3.36 pp)
- **Leaseplan Bank** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Openbank** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Hamburg Direct Bank** (DE): 3.81 % vs. EZB 0.54 % (+3.27 pp)
- **Openbank** (ES): 4.0 % vs. EZB 0.17 % (+3.83 pp)
- **Bank11** (DE): 4.11 % vs. EZB 0.54 % (+3.57 pp)
- **Postbank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **ING** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)

## Heute nicht gefunden - als stale behalten (63)

- **Skok z** (PL), stale seit 2026-11-25 (13 Tage)
- **Erste płaci** (PL), stale seit 2026-11-30 (8 Tage)
- **Joe Broker (Targobank)** (DE), stale seit 2026-12-06 (2 Tage)
- **Opel Bank** (DE), stale seit 2026-12-03 (5 Tage)
- **HVB** (DE), stale seit 2026-12-03 (5 Tage)
- **SWK Bank** (DE), stale seit 2026-11-24 (14 Tage)
- **Brocc Finance 0,05** (SE), stale seit 2026-11-30 (8 Tage)
- **J&T Direktbank** (CZ), stale seit 2026-11-24 (14 Tage)
- **Volkswagen Bank** (DE), stale seit 2026-11-30 (8 Tage)
- **Saldo Bank 2,80** (SE), stale seit 2026-11-30 (8 Tage)
- **Multitude Bank** (SE), stale seit 2026-12-06 (2 Tage)
- **Qred** (SE), stale seit 2026-12-06 (2 Tage)
- **RiverBank** (LU), stale seit 2026-11-24 (14 Tage)
- **Ikano Bank 1,40** (SE), stale seit 2026-12-07 (1 Tage)
- **Northmill Bank** (SE), stale seit 2026-12-04 (4 Tage)
- **Multitude Bank** (MT), stale seit 2026-12-06 (2 Tage)
- **Raisin RenteBoost** (NL), stale seit 2026-12-07 (1 Tage)
- **Bluestep Bank** (SE), stale seit 2026-12-03 (5 Tage)
- **Nordax Bank 1,80** (SE), stale seit 2026-11-30 (8 Tage)
- **Bankaktiebolaget Nordiska 2,10** (SE), stale seit 2026-11-30 (8 Tage)
- **JAK Medlemsbank 1,50** (SE), stale seit 2026-11-30 (8 Tage)
- **Moank** (SE), stale seit 2026-12-06 (2 Tage)
- **Svea Bank 2,00** (SE), stale seit 2026-11-30 (8 Tage)
- **Altersvorsorge StartVorteil** (DE), stale seit 2026-12-07 (1 Tage)
- **Gute Bonität oder besser** (DE), stale seit 2026-12-07 (1 Tage)
- **CA Savings (Crédit Agricole)** (FR), stale seit 2026-12-06 (2 Tage)
- **Aros Kapital 2,25** (SE), stale seit 2026-11-30 (8 Tage)
- **Ferratum (Multitude Bank)** (MT), stale seit 2026-12-06 (2 Tage)
- **Serafim Finans 2,50** (SE), stale seit 2026-12-06 (2 Tage)
- **Trading** (DE), stale seit 2026-12-06 (2 Tage)
- **Ascory Bank** (DE), stale seit 2026-12-06 (2 Tage)
- **BluOr Bank** (LV), stale seit 2026-12-06 (2 Tage)
- **Creditplus Bank** (DE), stale seit 2026-12-07 (1 Tage)
- **Heder Bank** (NO), stale seit 2026-12-07 (1 Tage)
- **Distingo Bank** (FR), stale seit 2026-12-07 (1 Tage)
- **Carrefour Banque** (FR), stale seit 2026-12-02 (6 Tage)
- **FIMBank** (MT), stale seit 2026-12-07 (1 Tage)
- **Qred Bank** (SE), stale seit 2026-12-03 (5 Tage)
- **ViViBanca** (IT), stale seit 2026-12-07 (1 Tage)
- **Banca Sistema** (IT), stale seit 2026-12-07 (1 Tage)
- **imprebanca** (IT), stale seit 2026-12-07 (1 Tage)
- **Découvrir les livrets européens disponibles** (FR), stale seit 2026-12-07 (1 Tage)
- **Obtenez jusqu'à** (FR), stale seit 2026-12-07 (1 Tage)
- **Banca Progetto** (IT), stale seit 2026-12-07 (1 Tage)
- **Bank Norwegian 1,75** (SE), stale seit 2026-11-24 (14 Tage)
- **Qliro** (SE), stale seit 2026-12-07 (1 Tage)
- **Alisa Bank Plc** (FI), stale seit 2026-12-07 (1 Tage)
- **Collector Bank** (NL), stale seit 2026-11-29 (9 Tage)
- **Finvesto (FNZ Bank)** (DE), stale seit 2026-12-06 (2 Tage)
- **Grenke Bank** (DE), stale seit 2026-12-02 (6 Tage)
- **SimpleSave** (IE), stale seit 2026-12-07 (1 Tage)
- **YapiKredi Deutschland** (DE), stale seit 2026-12-03 (5 Tage)
- **Les taux des livrets réglementés** (FR), stale seit 2026-12-07 (1 Tage)
- **Revolut** (DE), stale seit 2026-12-06 (2 Tage)
- **EuroExtra** (DE), stale seit 2026-12-07 (1 Tage)
- **Advanzia** (DE), stale seit 2026-11-28 (10 Tage)
- **Advanzia Bank** (LU), stale seit 2026-12-03 (5 Tage)
- **Klarna Bank AB** (SE), stale seit 2026-12-07 (1 Tage)
- **obtenir jusqu'à** (FR), stale seit 2026-12-07 (1 Tage)
- **Bestandskundenzins (Anträge gestellt ab 05.11.2024)** (DE), stale seit 2026-12-06 (2 Tage)
- **Izola Bank** (FR), stale seit 2026-12-07 (1 Tage)
- **XTB Broker** (DE), stale seit 2026-12-06 (2 Tage)
- **EUR/USD** (PL), stale seit 2026-11-24 (14 Tage)

## Neu hinzugekommen (8)

- **Banca Sistema** (NL): 2.8 %
- **Imprebanca** (NL): 2.8 %
- **Banca Progetto** (NL): 2.75 %
- **Advanzia Bank** (DE): 2.71 %
- **Distingo Bank** (NL): 2.51 %
- **Alisa Bank** (NL): 2.5 %
- **EuroExtra** (NL): 2.3 %
- **Revolut** (NL): 1.25 %

---

Angaben ohne Gewaehr. Keine Anlageberatung.
