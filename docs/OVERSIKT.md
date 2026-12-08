# AI-Stock-Trading-Bot-2026 – oversikt

> **Status: tidlig prototype / plassholderkode.** Repoet inneholder ikke et fungerende produkt ennå.
> Denne filen er lagt til 2026-12-08 som standarddokumentasjon. Den beskriver hva som faktisk finnes i koden, ikke hva README-en lover.

> **Ikke finansiell rådgivning.** All data i koden er faste eksempler. Ingenting her er et investeringsgrunnlag, og ingen ekte handel utføres.

## Hva repoet er ment å bli

AI-Powered Stock Trading Bot - Smart stock market analysis and automated trading for 2026

Se `README.md` for den opprinnelige produktbeskrivelsen. Funksjonene og prisene der er planer.

## Hva koden gjør i dag

`stock_bot.py` har `get_stock_signal(symbol)` som alltid returnerer et fast kjøpssignal (BUY, 82 % sikkerhet, kursmål 245,50) uansett aksje. Det finnes ingen dataanalyse og ingen handel.

## Kjente mangler

- Signalet er et fast eksempel og har ingen verdi som investeringsgrunnlag.
- Ingen megler-integrasjon, risikostyring eller backtesting finnes.
- Ingen testdekning av logikk (bare syntakssjekk, se under).

## Slik kjører du

```bash
python3 -m venv .venv && source .venv/bin/activate
python stock_bot.py
```

Nåværende kode importerer ingen eksterne pakker, så `pip install -r requirements.txt` er ikke nødvendig for å kjøre den. Pakkene er listet for planlagt videreutvikling.

## Struktur

```
├── requirements.txt
├── stock_bot.py
│
├── .github/workflows/ci.yml   (ny, standardfil)
├── docs/OVERSIKT.md   (ny, standardfil)
├── tests/test_smoke.py   (ny, standardfil)
├── .gitignore   (ny, standardfil)
└── LICENSE   (ny, standardfil)
```

## Tester og CI

Røyktesten sjekker bare at filene har gyldig syntaks. Den kjører ikke koden.

```bash
python -m pip install pytest
python -m pytest -q tests
```

GitHub Actions kjører det samme ved hver push og pull request (`.github/workflows/ci.yml`).

## Veikart

- [ ] Hent ekte kursdata med yfinance
- [ ] Lag én enkel, dokumentert strategi og backtest den
- [ ] Legg inn papirhandel (simulering) før noe ekte
- [ ] Legg til tester og risikogrenser

## Lisens

MIT. Se `LICENSE`.
