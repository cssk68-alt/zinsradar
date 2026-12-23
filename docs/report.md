# Lauf-Report 2026-12-23

Erstellt: 2026-12-23T13:13:43+00:00

## Zusammenfassung

| Kennzahl | Wert |
| --- | ---: |
| Quellen gesamt | 28 |
| Quellen mit Treffer | 20 |
| Quellen durch robots.txt uebersprungen | 0 |
| Quellen ohne Treffer | 8 |
| Rohtreffer | 311 |
| Angebote nach Dedupe | 206 |
| Angebote im Ergebnis | 206 |
| davon stale | 45 |
| Laufzeit (s) | 154.3 |

### Extraktionsstufen

| Stufe | Angebote |
| --- | ---: |
| Stufe 2 | 206 |

### Welche Quelle lief auf welcher Stufe

| Quelle | Stufe | Methode | Treffer | Hinweis |
| --- | :-: | --- | ---: | --- |
| weltsparen.de | 2 | css_heuristik | 4 |  |
| check24.de | 2 | css_heuristik | 4 |  |
| biallo.de | 2 | css_heuristik | 5 |  |
| finanzfluss.de | 2 | css_heuristik | 34 |  |
| durchblicker.at | 2 | css_heuristik | 2 |  |
| bankenrechner.at | - | - | 0 | S1/json_endpoint: kein json_endpoint in sources.yaml; S1/jsonld: kein <script type=application/ld+json> gefund |
| spaarrente.nl | 2 | css_heuristik | 51 |  |
| raisin.nl | - | - | 0 | S1/json_endpoint: HTTP 404; S1/jsonld: ld+json vorhanden, aber ohne verwertbares Zinsangebot; S2/css_konfiguri |
| moneyvox.fr | 2 | css_heuristik | 21 |  |
| raisin.fr | 2 | css_heuristik | 8 |  |
| confrontaconti.it | - | - | 0 | HTTP 403 |
| tucapital.es | 2 | css_heuristik | 2 |  |
| bankier.pl | 2 | css_heuristik | 7 |  |
| compricer.se | 2 | css_heuristik | 47 |  |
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
| verivox.de | 2 | css_heuristik | 18 |  |
| finanztip.de | 2 | css_heuristik | 10 |  |
| spaarrente.nl | 2 | css_heuristik | 51 |  |
| compricer.se | 2 | css_heuristik | 47 |  |


## Nachbereinigung des Altbestands

Uebernommene Vortagseintraege durchlaufen dieselben Qualitaetsfilter
wie frische Treffer. Was dabei aufgefallen ist:

* Land-Dopplungen im Altbestand aufgeloest: 10 Eintraege verschmolzen

## Sprung zum Vortag groesser als erlaubt - Vortagswert behalten (1)

- **BITCOIN** (PL): 0.44 % -> 2.89 % (+2.45 pp) [Quelle: bankier.pl]

## Weit ueber EZB-Landesdurchschnitt - Flag 'pruefen' (35)

- **Joe Broker (Targobank)** (DE): 4.2 % vs. EZB 0.54 % (+3.66 pp)
- **Opel Direktbank** (DE): 4.01 % vs. EZB 0.54 % (+3.47 pp)
- **Stellantis N.V** (DE): 4.01 % vs. EZB 0.54 % (+3.47 pp)
- **GEFA Bank** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **DISTINGO Bank** (DE): 3.95 % vs. EZB 0.54 % (+3.41 pp)
- **pbb direkt** (DE): 3.8 % vs. EZB 0.54 % (+3.26 pp)
- **HVB** (DE): 3.76 % vs. EZB 0.54 % (+3.22 pp)
- **Comdirect-Bank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Consorsbank** (FR): 3.8 % vs. EZB 0.05 % (+3.75 pp)
- **Kommunalkredit Invest** (AT): 3.7 % vs. EZB 0.5 % (+3.2 pp)
- **TARGOBANK** (DE): 3.65 % vs. EZB 0.54 % (+3.11 pp)
- **SIGNAL IDUNA** (DE): 3.63 % vs. EZB 0.54 % (+3.09 pp)
- **MyInvestor** (ES): 3.25 % vs. EZB 0.17 % (+3.08 pp)
- **Revolut** (DE): 4.25 % vs. EZB 0.54 % (+3.71 pp)
- **Crédit Agricole Savings** (DE): 4.1 % vs. EZB 0.54 % (+3.56 pp)
- **BBVA** (DE): 4.25 % vs. EZB 0.54 % (+3.71 pp)
- **CA Savings (Crédit Agricole)** (FR): 4.1 % vs. EZB 0.05 % (+4.05 pp)
- **Distingo** (DE): 3.95 % vs. EZB 0.54 % (+3.41 pp)
- **Chase** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Bigbank** (DE): 3.9 % vs. EZB 0.54 % (+3.36 pp)
- **Renault Bank** (DE): 3.8 % vs. EZB 0.54 % (+3.26 pp)
- **Trade Republic** (DE): 5.0 % vs. EZB 0.54 % (+4.46 pp)
- **Leaseplan Bank** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Openbank** (DE): 4.0 % vs. EZB 0.54 % (+3.46 pp)
- **Grenke Bank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Openbank** (ES): 4.0 % vs. EZB 0.17 % (+3.83 pp)
- **Bank11** (DE): 4.11 % vs. EZB 0.54 % (+3.57 pp)
- **Comdirect** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Commerzbank** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **Stellantis Direktbank** (DE): 4.01 % vs. EZB 0.54 % (+3.47 pp)
- **Ikano Bank** (DE): 3.91 % vs. EZB 0.54 % (+3.37 pp)
- **Opel Bank** (DE): 4.01 % vs. EZB 0.54 % (+3.47 pp)
- **xtb** (DE): 4.5 % vs. EZB 0.54 % (+3.96 pp)
- **ING** (DE): 3.75 % vs. EZB 0.54 % (+3.21 pp)
- **XTB Broker** (DE): 4.5 % vs. EZB 0.54 % (+3.96 pp)

## Heute nicht gefunden - als stale behalten (44)

- **Aż 7 kont oszczędnościowych daje** (PL), stale seit 2026-12-15 (8 Tage)
- **Hamburg Direct Bank** (DE), stale seit 2026-12-15 (8 Tage)
- **Klarna** (SE), stale seit 2026-12-11 (12 Tage)
- **Northmill Bank 2,46** (SE), stale seit 2026-12-15 (8 Tage)
- **Northmill Bank 2,60** (SE), stale seit 2026-12-17 (6 Tage)
- **Ikano Bank** (SE), stale seit 2026-12-18 (5 Tage)
- **Aros Kapital 2,25** (SE), stale seit 2026-12-13 (10 Tage)
- **Raisin RenteBoost** (NL), stale seit 2026-12-22 (1 Tage)
- **Nordax Bank** (SE), stale seit 2026-12-11 (12 Tage)
- **Resurs Bank 2,35** (SE), stale seit 2026-12-20 (3 Tage)
- **Serafim Finans 2,50** (SE), stale seit 2026-12-20 (3 Tage)
- **Coeli** (SE), stale seit 2026-12-18 (5 Tage)
- **bunq Free** (NL), stale seit 2026-12-17 (6 Tage)
- **JAK Medlemsbank** (SE), stale seit 2026-12-10 (13 Tage)
- **Plus** (SE), stale seit 2026-12-19 (4 Tage)
- **Altersvorsorge StartVorteil** (DE), stale seit 2026-12-22 (1 Tage)
- **Gute Bonität oder besser** (DE), stale seit 2026-12-22 (1 Tage)
- **Heder Bank** (NO), stale seit 2026-12-22 (1 Tage)
- **Northmill Bank AB** (SE), stale seit 2026-12-22 (1 Tage)
- **Qred Bank AB** (SE), stale seit 2026-12-22 (1 Tage)
- **Distingo Bank** (FR), stale seit 2026-12-22 (1 Tage)
- **0TO9** (SE), stale seit 2026-12-17 (6 Tage)
- **Creditplus Bank** (DE), stale seit 2026-12-16 (7 Tage)
- **FIMBank** (MT), stale seit 2026-12-22 (1 Tage)
- **Découvrir les livrets européens disponibles** (FR), stale seit 2026-12-22 (1 Tage)
- **Obtenez jusqu'à** (FR), stale seit 2026-12-22 (1 Tage)
- **NIBC Weltsparwochen** (DE), stale seit 2026-12-18 (5 Tage)
- **Avida** (SE), stale seit 2026-12-17 (6 Tage)
- **Morrow Bank 2,20** (SE), stale seit 2026-12-09 (14 Tage)
- **ViViBanca** (IT), stale seit 2026-12-22 (1 Tage)
- **Banca Sistema** (IT), stale seit 2026-12-22 (1 Tage)
- **Carrefour Banque** (NL), stale seit 2026-12-22 (1 Tage)
- **imprebanca** (IT), stale seit 2026-12-10 (13 Tage)
- **Banca Progetto** (IT), stale seit 2026-12-10 (13 Tage)
- **Alisa Bank Plc** (FI), stale seit 2026-12-22 (1 Tage)
- **SimpleSave** (IE), stale seit 2026-12-22 (1 Tage)
- **Les taux des livrets réglementés** (FR), stale seit 2026-12-22 (1 Tage)
- **EuroExtra** (DE), stale seit 2026-12-22 (1 Tage)
- **Klarna Bank AB** (SE), stale seit 2026-12-22 (1 Tage)
- **Hypovereinsbank** (DE), stale seit 2026-12-15 (8 Tage)
- **obtenir jusqu'à** (FR), stale seit 2026-12-22 (1 Tage)
- **Izola Bank** (FR), stale seit 2026-12-22 (1 Tage)
- **Postbank** (DE), stale seit 2026-12-21 (2 Tage)
- **MIEDŹ** (PL), stale seit 2026-12-22 (1 Tage)

## Zu lange stale - entfernt (1)

- **Compte épargne Revolut**

## Neu hinzugekommen (11)

- **DISTINGO Bank** (DE): 3.95 %
- **Banca Sistema** (NL): 2.8 %
- **Imprebanca** (NL): 2.8 %
- **Banca Progetto** (NL): 2.75 %
- **Distingo Bank** (NL): 2.56 %
- **Nordax Bank** (NL): 2.55 %
- **Avida Bank** (NL): 2.53 %
- **Alisa Bank** (NL): 2.5 %
- **EuroExtra** (NL): 2.45 %
- **Klarna** (NL): 2.2 %
- **Ikano Bank** (DE): 3.91 %

---

Angaben ohne Gewaehr. Keine Anlageberatung.
