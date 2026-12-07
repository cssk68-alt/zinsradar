# Lauf-Report 2026-12-07

Erstellt: 2026-12-07T18:38:12+00:00

## Zusammenfassung

| Kennzahl | Wert |
| --- | ---: |
| Quellen gesamt | 28 |
| Quellen mit Treffer | 20 |
| Quellen durch robots.txt uebersprungen | 1 |
| Quellen ohne Treffer | 7 |
| Rohtreffer | 294 |
| Angebote nach Dedupe | 203 |
| Angebote im Ergebnis | 203 |
| davon stale | 52 |
| Laufzeit (s) | 173.3 |

### Extraktionsstufen

| Stufe | Angebote |
| --- | ---: |
| Stufe 2 | 203 |

### Welche Quelle lief auf welcher Stufe

| Quelle | Stufe | Methode | Treffer | Hinweis |
| --- | :-: | --- | ---: | --- |
| weltsparen.de | 2 | css_heuristik | 11 |  |
| check24.de | 2 | css_heuristik | 4 |  |
| biallo.de | 2 | css_heuristik | 6 |  |
| finanzfluss.de | 2 | css_heuristik | 11 |  |
| durchblicker.at | 2 | css_heuristik | 2 |  |
| bankenrechner.at | - | - | 0 | S1/json_endpoint: kein json_endpoint in sources.yaml; S1/jsonld: kein <script type=application/ld+json> gefund |
| spaarrente.nl | 2 | css_heuristik | 49 |  |
| raisin.nl | 2 | css_heuristik | 10 |  |
| moneyvox.fr | 2 | css_heuristik | 21 |  |
| raisin.fr | 2 | css_heuristik | 13 |  |
| confrontaconti.it | - | - | 0 | HTTP 403 |
| tucapital.es | 2 | css_heuristik | 2 |  |
| bankier.pl | 2 | css_heuristik | 9 |  |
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

* Land-Dopplungen im Altbestand aufgeloest: 5 Eintraege verschmolzen

## Weit ueber EZB-Landesdurchschnitt - Flag 'pruefen' (24)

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
- **Raisin RenteBoost** (NL): 3.3 % vs. EZB 0.15 % (+3.15 pp)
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
- **Ikano Bank** (DE): 3.91 % vs. EZB 0.54 % (+3.37 pp)
- **ING** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)

## Heute nicht gefunden - als stale behalten (53)

- **Skok z** (PL), stale seit 2026-11-25 (12 Tage)
- **Erste płaci** (PL), stale seit 2026-11-30 (7 Tage)
- **Joe Broker (Targobank)** (DE), stale seit 2026-12-06 (1 Tage)
- **Opel Bank** (DE), stale seit 2026-12-03 (4 Tage)
- **HVB** (DE), stale seit 2026-12-03 (4 Tage)
- **SWK Bank** (DE), stale seit 2026-11-24 (13 Tage)
- **Brocc Finance 0,05** (SE), stale seit 2026-11-30 (7 Tage)
- **J&T Direktbank** (CZ), stale seit 2026-11-24 (13 Tage)
- **Volkswagen Bank** (DE), stale seit 2026-11-30 (7 Tage)
- **Saldo Bank 2,80** (SE), stale seit 2026-11-30 (7 Tage)
- **Multitude Bank** (SE), stale seit 2026-12-06 (1 Tage)
- **Qred** (SE), stale seit 2026-12-06 (1 Tage)
- **RiverBank** (LU), stale seit 2026-11-24 (13 Tage)
- **Ikano Bank** (SE), stale seit 2026-12-06 (1 Tage)
- **Northmill Bank** (SE), stale seit 2026-12-04 (3 Tage)
- **Multitude Bank** (MT), stale seit 2026-12-06 (1 Tage)
- **Bluestep Bank** (SE), stale seit 2026-12-03 (4 Tage)
- **Nordax Bank 1,80** (SE), stale seit 2026-11-30 (7 Tage)
- **Bankaktiebolaget Nordiska 2,10** (SE), stale seit 2026-11-30 (7 Tage)
- **MIEDŹ** (PL), stale seit 2026-11-23 (14 Tage)
- **JAK Medlemsbank 1,50** (SE), stale seit 2026-11-30 (7 Tage)
- **Moank** (SE), stale seit 2026-12-06 (1 Tage)
- **Svea Bank 2,00** (SE), stale seit 2026-11-30 (7 Tage)
- **CA Savings (Crédit Agricole)** (FR), stale seit 2026-12-06 (1 Tage)
- **Aros Kapital 2,25** (SE), stale seit 2026-11-30 (7 Tage)
- **Ferratum (Multitude Bank)** (MT), stale seit 2026-12-06 (1 Tage)
- **ROPA** (PL), stale seit 2026-11-23 (14 Tage)
- **Serafim Finans 2,50** (SE), stale seit 2026-12-06 (1 Tage)
- **Trading** (DE), stale seit 2026-12-06 (1 Tage)
- **Ascory Bank** (DE), stale seit 2026-12-06 (1 Tage)
- **BluOr Bank** (LV), stale seit 2026-12-06 (1 Tage)
- **Carrefour Banque** (FR), stale seit 2026-12-02 (5 Tage)
- **Qred Bank** (SE), stale seit 2026-12-03 (4 Tage)
- **Trade Republic** (DE), stale seit 2026-12-06 (1 Tage)
- **Bank Norwegian 1,75** (SE), stale seit 2026-11-24 (13 Tage)
- **Collector Bank** (NL), stale seit 2026-11-29 (8 Tage)
- **Finvesto (FNZ Bank)** (DE), stale seit 2026-12-06 (1 Tage)
- **LEP (Livret d’Épargne Populaire)** (FR), stale seit 2026-11-23 (14 Tage)
- **LEP (sous conditions de revenus)** (FR), stale seit 2026-11-23 (14 Tage)
- **BITCOIN** (PL), stale seit 2026-11-24 (13 Tage)
- **Grenke Bank** (DE), stale seit 2026-12-02 (5 Tage)
- **YapiKredi Deutschland** (DE), stale seit 2026-12-03 (4 Tage)
- **ZŁOTO** (PL), stale seit 2026-11-24 (13 Tage)
- **Revolut** (DE), stale seit 2026-12-06 (1 Tage)
- **Advanzia** (DE), stale seit 2026-11-28 (9 Tage)
- **Advanzia Bank** (LU), stale seit 2026-12-03 (4 Tage)
- **Livret Jeune ≥** (FR), stale seit 2026-11-23 (14 Tage)
- **Bestandskundenzins (Anträge gestellt ab 05.11.2024)** (DE), stale seit 2026-12-06 (1 Tage)
- **XTB Broker** (DE), stale seit 2026-12-06 (1 Tage)
- **CHF/PLN** (PL), stale seit 2026-11-24 (13 Tage)
- **EUR/USD** (PL), stale seit 2026-11-24 (13 Tage)
- **EUR/PLN** (PL), stale seit 2026-11-24 (13 Tage)
- **USD/PLN** (PL), stale seit 2026-11-24 (13 Tage)

## Zu lange stale - entfernt (2)

- **Resurs Bank 2,35**
- **Instabank ASA**

## Neu hinzugekommen (8)

- **Advanzia Bank** (DE): 2.71 %
- **Instabank** (DE): 2.6 %
- **Carrefour Banque** (NL): 2.51 %
- **Trade Republic** (NL): 2.5 %
- **Ikano Bank** (DE): 3.91 %
- **ING** (NL): 1.25 %
- **Revolut** (NL): 1.25 %
- **Livret d'épargne Monabanq** (FR): 1.0 %

---

Angaben ohne Gewaehr. Keine Anlageberatung.
