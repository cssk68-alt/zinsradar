# Lauf-Report 2026-12-25

Erstellt: 2026-12-25T13:22:55+00:00

## Zusammenfassung

| Kennzahl | Wert |
| --- | ---: |
| Quellen gesamt | 28 |
| Quellen mit Treffer | 21 |
| Quellen durch robots.txt uebersprungen | 0 |
| Quellen ohne Treffer | 7 |
| Rohtreffer | 336 |
| Angebote nach Dedupe | 205 |
| Angebote im Ergebnis | 205 |
| davon stale | 25 |
| Laufzeit (s) | 875.8 |

### Extraktionsstufen

| Stufe | Angebote |
| --- | ---: |
| Stufe 2 | 205 |

### Welche Quelle lief auf welcher Stufe

| Quelle | Stufe | Methode | Treffer | Hinweis |
| --- | :-: | --- | ---: | --- |
| weltsparen.de | 2 | css_heuristik | 11 |  |
| check24.de | 2 | css_heuristik | 4 |  |
| biallo.de | 2 | css_heuristik | 5 |  |
| finanzfluss.de | 2 | css_heuristik | 33 |  |
| durchblicker.at | 2 | css_heuristik | 2 |  |
| bankenrechner.at | - | - | 0 | S1/json_endpoint: kein json_endpoint in sources.yaml; S1/jsonld: kein <script type=application/ld+json> gefund |
| spaarrente.nl | 2 | css_heuristik | 51 |  |
| raisin.nl | 2 | css_heuristik | 10 |  |
| moneyvox.fr | 2 | css_heuristik | 21 |  |
| raisin.fr | 2 | css_heuristik | 13 |  |
| confrontaconti.it | - | - | 0 | HTTP 403 |
| tucapital.es | 2 | css_heuristik | 2 |  |
| bankier.pl | 2 | css_heuristik | 8 |  |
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
| verivox.de | 2 | css_heuristik | 18 |  |
| finanztip.de | 2 | css_heuristik | 10 |  |
| spaarrente.nl | 2 | css_heuristik | 51 |  |
| compricer.se | 2 | css_heuristik | 46 |  |


## Nachbereinigung des Altbestands

Uebernommene Vortagseintraege durchlaufen dieselben Qualitaetsfilter
wie frische Treffer. Was dabei aufgefallen ist:

* Land-Dopplungen im Altbestand aufgeloest: 4 Eintraege verschmolzen

## Sprung zum Vortag groesser als erlaubt - Vortagswert behalten (2)

- **BITCOIN** (PL): 0.44 % -> 4.55 % (+4.11 pp) [Quelle: bankier.pl]
- **ROPA** (PL): 2.59 % -> 0.52 % (-2.07 pp) [Quelle: bankier.pl]

## Heute nicht gefunden - als stale behalten (23)

- **Aż 7 kont oszczędnościowych daje** (PL), stale seit 2026-12-15 (10 Tage)
- **Hamburg Direct Bank** (DE), stale seit 2026-12-15 (10 Tage)
- **Klarna** (SE), stale seit 2026-12-11 (14 Tage)
- **Northmill Bank 2,70** (SE), stale seit 2026-12-24 (1 Tage)
- **Northmill Bank 2,60** (SE), stale seit 2026-12-17 (8 Tage)
- **Ikano Bank** (SE), stale seit 2026-12-18 (7 Tage)
- **Aros Kapital 2,25** (SE), stale seit 2026-12-13 (12 Tage)
- **Nordax Bank** (SE), stale seit 2026-12-11 (14 Tage)
- **Resurs Bank 2,35** (SE), stale seit 2026-12-20 (5 Tage)
- **Serafim Finans** (SE), stale seit 2026-12-23 (2 Tage)
- **Coeli** (SE), stale seit 2026-12-18 (7 Tage)
- **bunq Free** (NL), stale seit 2026-12-17 (8 Tage)
- **Plus** (SE), stale seit 2026-12-19 (6 Tage)
- **0TO9** (SE), stale seit 2026-12-17 (8 Tage)
- **Creditplus Bank** (DE), stale seit 2026-12-16 (9 Tage)
- **NIBC Weltsparwochen** (DE), stale seit 2026-12-18 (7 Tage)
- **Avida** (SE), stale seit 2026-12-17 (8 Tage)
- **Banca Sistema** (IT), stale seit 2026-12-22 (3 Tage)
- **LEP (Livret d’Épargne Populaire)** (FR), stale seit 2026-12-23 (2 Tage)
- **LEP (sous conditions de revenus)** (FR), stale seit 2026-12-23 (2 Tage)
- **Hypovereinsbank** (DE), stale seit 2026-12-15 (10 Tage)
- **Livret Jeune ≥** (FR), stale seit 2026-12-23 (2 Tage)
- **Postbank** (DE), stale seit 2026-12-21 (4 Tage)

## Zu lange stale - entfernt (3)

- **JAK Medlemsbank**
- **imprebanca**
- **Banca Progetto**

## Neu hinzugekommen (6)

- **Banca Sistema** (NL): 2.8 %
- **Imprebanca** (NL): 2.8 %
- **Banca Progetto** (NL): 2.75 %
- **Nordax Bank** (NL): 2.55 %
- **Klarna** (NL): 2.2 %
- **Ikano Bank** (DE): 3.91 %

---

Angaben ohne Gewaehr. Keine Anlageberatung.
