# Strategie-Labor v2: Ergebnis

Kurse bis 2026-12-16. **9449 Varianten**, 7989 davon mit Auswahl-Zeitraum A+B, 665 nur mit B+C (kurze Historie).

SPY halten im Test (2020-heute): 13.2 % p.a., Sharpe 0.58, max. Verlust -34.0 %.

## Top 10 robust (Rang = min(Sharpe A, Sharpe B), geprueft im Test C)

| # | Strategie | Markt | Parameter | Sharpe A | Sharpe B | Sharpe C | Rendite C | Max. Verlust C | Sharpe C teuer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VAA (Keller) | TAA | set=G4, top=2, breite=1 | 0.96 | 0.99 | **0.25** | 5.2 % | -20.5 % | 0.17 |
| 2 | Risk-Parity | MULTI | n=126, trend=200 | 0.90 | 0.92 | **0.35** | 4.8 % | -10.1 % | 0.32 |
| 3 | Hebel + Trendfilter | HEBEL-QQQ | L=1.0, regel=vola-regime, ausweich=IEF | 0.89 | 1.15 | **1.02** | 21.3 % | -21.6 % | 0.97 |
| 4 | DAA (Keller) | TAA | top=6, breite=1 | 0.84 | 0.91 | **0.41** | 6.7 % | -17.7 % | 0.32 |
| 5 | Williams-%R | AKTIEN | n=5, x=-95, trend=0 | 0.84 | 0.85 | **0.39** | 6.0 % | -19.4 % | 0.26 |
| 6 | Dual-Momentum GEM | MULTI | L=63, risk=SPY/QQQ/EFA | 0.81 | 0.91 | **0.45** | 10.1 % | -29.1 % | 0.42 |
| 7 | Williams-%R | SPY | n=10, x=-90, trend=200 | 0.92 | 0.81 | **0.23** | 5.1 % | -31.1 % | 0.16 |
| 8 | PAA (Keller) | TAA | L=126, schutz=1, top=6, anleihe=IEF | 0.91 | 0.81 | **0.45** | 7.1 % | -21.0 % | 0.40 |
| 9 | Niedrige-Vola-Auswahl | AKTIEN | n=21, N=15, filt=spy200 | 0.80 | 0.85 | **0.42** | 7.1 % | -15.0 % | 0.36 |
| 10 | Niedrige-Vola-Auswahl | MULTI | n=126, N=5, filt=keiner | 0.83 | 0.80 | **-0.01** | 2.6 % | -19.4 % | -0.02 |

## Top 10 Rendite (Rang = min(Rendite A, Rendite B), mind. 30 % investiert)

| # | Strategie | Markt | Parameter | Rendite A | Rendite B | Rendite C | Max. Verlust C | Sharpe C |
|---|---|---|---|---|---|---|---|---|
| 1 | Hebel + Trendfilter | HEBEL-QQQ | L=3.0, regel=vola-regime, ausweich=IEF | 32.2 % | 41.3 % | **55.2 %** | -56.9 % | 1.06 |
| 2 | Hebel + Trendfilter | HEBEL-SPY | L=3.0, regel=sma200-band, ausweich=IEF | 17.0 % | 28.7 % | **15.1 %** | -61.8 % | 0.48 |
| 3 | Kurzfrist-Umkehr | AKTIEN | L=5, N=15, reb=W, filt=keiner | 16.7 % | 14.5 % | **14.1 %** | -44.6 % | 0.55 |
| 4 | Vola-Regime | QQQ | k=1.2 | 13.0 % | 14.4 % | **21.9 %** | -21.6 % | 1.08 |
| 5 | Dual-Momentum GEM | MULTI | L=63, risk=SPY/QQQ/EFA | 14.1 % | 13.0 % | **10.1 %** | -29.1 % | 0.45 |
| 6 | Dividende + niedrige Vola | AKTIEN | N=5 | 13.0 % | 14.3 % | **4.5 %** | -43.6 % | 0.18 |
| 7 | Januar-Barometer | QQQ | - | 12.8 % | 13.1 % | **21.1 %** | -29.1 % | 0.89 |
| 8 | Kurzfrist-Umkehr | SEKTOREN | L=5, N=1, reb=M, filt=keiner | 12.3 % | 12.7 % | **-3.6 %** | -57.6 % | -0.07 |
| 9 | VIX-Filter | QQQ | regel=vix<vix3m, f=0.95 | 10.7 % | 10.8 % | **12.3 %** | -33.6 % | 0.56 |
| 10 | Momentum-Rotation | AKTIEN | L=189, skip=21, N=5, reb=M, filt=spy200 | 10.7 % | 11.3 % | **6.0 %** | -26.0 % | 0.24 |

## Beste je Gruppe

| Gruppe | Varianten | Beste | Markt | Sharpe C | Rendite C | Max. Verlust C | schlagen SPY (Sharpe C) |
|---|---|---|---|---|---|---|---|
| Dividenden | 27 | Dividende + niedrige Vola | AKTIEN | 0.18 | 4.5 % | -43.6 % | 11 |
| Hebel + Trend | 176 | Hebel + Trendfilter | HEBEL-QQQ | 1.02 | 21.3 % | -21.6 % | 118 |
| Kalender & Saison | 245 | Monatswechsel | AKTIEN | 0.49 | 7.6 % | -12.8 % | 60 |
| Long-Short | 646 | Momentum marktneutral | ALLE-KLASSEN | 0.30 | 7.7 % | -61.9 % | 5 |
| Maschinelles Lernen | 120 | ML: lineares Modell | SEKTOREN | 0.31 | 6.5 % | -27.5 % | 6 |
| Paarhandel | 72 | Paarhandel | PAARE | 0.70 | 6.9 % | -11.5 % | 24 |
| Quartalszahlen | 33 | Vor Quartalszahlen | AKTIEN | 0.68 | 4.1 % | -2.8 % | 12 |
| Rotation & Faktoren | 1858 | Risk-Parity | MULTI | 0.35 | 4.8 % | -10.1 % | 251 |
| Rücksetzer kaufen | 3900 | Williams-%R | AKTIEN | 0.39 | 6.0 % | -19.4 % | 380 |
| Tageshandel & Overnight | 510 | Gap-Momentum (Tageshandel) | QQQ | -0.06 | 2.1 % | -10.6 % | 19 |
| Taktische Asset-Allokation | 78 | VAA (Keller) | TAA | 0.25 | 5.2 % | -20.5 % | 16 |
| Trendfolge | 1228 | SMA-Kreuz | MULTI | 0.38 | 6.0 % | -20.8 % | 317 |
| Volatilität & VIX | 537 | VIX-Filter | QQQ | 0.56 | 12.3 % | -33.6 % | 88 |

## Verlaesslichkeit

- Zusammenhang Auswahl-Rang <-> Test (Spearman): **0.52**
- Von den 50 besten der Auswahl schlagen im Test 15 die Sharpe von SPY (0.58).
- Alle Varianten: 1307 von 9430 schlagen SPY im Test (Sharpe).
- Median-Sharpe im Test: Top-50 der Auswahl 0.45, alle 0.28.
- Gluecks-Schwelle: bei 7989 Varianten waere die beste Sharpe ueber 15 Jahre allein durch Zufall etwa 0.95.

## Intraday (Stundenkurse, ~2 Jahre)

- Noise-Area (1h) QQQ (n=21, mult=1.5, seite=long-short, exit=tagesende): Sharpe Auswahl 0.76, Test 0.20, Rendite Test 1.7 %
- Noise-Area (1h) QQQ (n=21, mult=1.25, seite=long-short, exit=tagesende): Sharpe Auswahl 0.59, Test -0.06, Rendite Test -1.1 %
- Noise-Area (1h) QQQ (n=21, mult=1.25, seite=nur-long, exit=tagesende): Sharpe Auswahl 0.55, Test -0.35, Rendite Test -2.4 %
- Noise-Area (1h) QQQ (n=14, mult=1.25, seite=long-short, exit=tagesende): Sharpe Auswahl 0.53, Test -0.12, Rendite Test -1.7 %
- Noise-Area (1h) QQQ (n=7, mult=1.5, seite=long-short, exit=band-zurueck): Sharpe Auswahl 0.50, Test -0.86, Rendite Test -7.3 %
- Kaufen & Halten SPY: Rendite Test 11.4 %
- Kaufen & Halten QQQ: Rendite Test 14.9 %
- Kaufen & Halten IWM: Rendite Test 16.0 %
- Kaufen & Halten DIA: Rendite Test 7.0 %
