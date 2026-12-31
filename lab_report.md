# Strategie-Labor v2: Ergebnis

Kurse bis 2026-12-30. **9449 Varianten**, 7989 davon mit Auswahl-Zeitraum A+B, 665 nur mit B+C (kurze Historie).

SPY halten im Test (2020-heute): 14.0 % p.a., Sharpe 0.61, max. Verlust -34.0 %.

## Top 10 robust (Rang = min(Sharpe A, Sharpe B), geprueft im Test C)

| # | Strategie | Markt | Parameter | Sharpe A | Sharpe B | Sharpe C | Rendite C | Max. Verlust C | Sharpe C teuer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | VAA (Keller) | TAA | set=G4, top=2, breite=1 | 0.96 | 0.99 | **0.25** | 5.1 % | -20.5 % | 0.16 |
| 2 | Risk-Parity | MULTI | n=126, trend=200 | 0.90 | 0.92 | **0.35** | 4.8 % | -10.1 % | 0.33 |
| 3 | Hebel + Trendfilter | HEBEL-QQQ | L=1.0, regel=vola-regime, ausweich=IEF | 0.89 | 1.15 | **1.01** | 21.0 % | -21.6 % | 0.96 |
| 4 | Williams-%R | AKTIEN | n=5, x=-95, trend=0 | 0.84 | 0.85 | **0.42** | 6.4 % | -19.4 % | 0.30 |
| 5 | DAA (Keller) | TAA | top=6, breite=1 | 0.84 | 0.91 | **0.41** | 6.6 % | -17.7 % | 0.31 |
| 6 | Dual-Momentum GEM | MULTI | L=63, risk=SPY/QQQ/EFA | 0.81 | 0.91 | **0.44** | 10.0 % | -29.1 % | 0.41 |
| 7 | Williams-%R | SPY | n=10, x=-90, trend=200 | 0.92 | 0.81 | **0.23** | 5.1 % | -31.1 % | 0.16 |
| 8 | PAA (Keller) | TAA | L=126, schutz=1, top=6, anleihe=IEF | 0.91 | 0.81 | **0.43** | 6.9 % | -21.0 % | 0.38 |
| 9 | Niedrige-Vola-Auswahl | AKTIEN | n=21, N=15, filt=spy200 | 0.80 | 0.85 | **0.47** | 7.7 % | -15.0 % | 0.41 |
| 10 | Niedrige-Vola-Auswahl | MULTI | n=126, N=5, filt=keiner | 0.83 | 0.80 | **-0.03** | 2.4 % | -19.4 % | -0.04 |

## Top 10 Rendite (Rang = min(Rendite A, Rendite B), mind. 30 % investiert)

| # | Strategie | Markt | Parameter | Rendite A | Rendite B | Rendite C | Max. Verlust C | Sharpe C |
|---|---|---|---|---|---|---|---|---|
| 1 | Hebel + Trendfilter | HEBEL-QQQ | L=3.0, regel=vola-regime, ausweich=IEF | 32.2 % | 41.3 % | **54.7 %** | -56.9 % | 1.05 |
| 2 | Hebel + Trendfilter | HEBEL-SPY | L=3.0, regel=sma200-band, ausweich=IEF | 17.0 % | 28.7 % | **14.8 %** | -61.8 % | 0.48 |
| 3 | Kurzfrist-Umkehr | AKTIEN | L=5, N=15, reb=W, filt=keiner | 16.7 % | 14.5 % | **14.8 %** | -44.6 % | 0.58 |
| 4 | Vola-Regime | QQQ | k=1.2 | 13.0 % | 14.4 % | **21.8 %** | -21.6 % | 1.08 |
| 5 | Dual-Momentum GEM | MULTI | L=63, risk=SPY/QQQ/EFA | 14.1 % | 13.0 % | **10.0 %** | -29.1 % | 0.44 |
| 6 | Dividende + niedrige Vola | AKTIEN | N=5 | 13.0 % | 14.3 % | **5.1 %** | -43.6 % | 0.21 |
| 7 | Januar-Barometer | QQQ | - | 12.8 % | 13.1 % | **21.8 %** | -29.1 % | 0.91 |
| 8 | Kurzfrist-Umkehr | SEKTOREN | L=5, N=1, reb=M, filt=keiner | 12.3 % | 12.7 % | **-3.4 %** | -57.6 % | -0.06 |
| 9 | VIX-Filter | QQQ | regel=vix<vix3m, f=0.95 | 10.7 % | 10.8 % | **12.4 %** | -33.6 % | 0.57 |
| 10 | Momentum-Rotation | AKTIEN | L=189, skip=21, N=5, reb=M, filt=spy200 | 10.7 % | 11.3 % | **7.1 %** | -26.0 % | 0.30 |

## Beste je Gruppe

| Gruppe | Varianten | Beste | Markt | Sharpe C | Rendite C | Max. Verlust C | schlagen SPY (Sharpe C) |
|---|---|---|---|---|---|---|---|
| Dividenden | 27 | Dividende + niedrige Vola | AKTIEN | 0.21 | 5.1 % | -43.6 % | 12 |
| Hebel + Trend | 176 | Hebel + Trendfilter | HEBEL-QQQ | 1.01 | 21.0 % | -21.6 % | 104 |
| Kalender & Saison | 245 | Monatswechsel | AKTIEN | 0.53 | 7.9 % | -12.8 % | 56 |
| Long-Short | 646 | Momentum marktneutral | ALLE-KLASSEN | 0.26 | 6.2 % | -61.9 % | 4 |
| Maschinelles Lernen | 120 | ML: lineares Modell | SEKTOREN | 0.34 | 7.0 % | -27.5 % | 6 |
| Paarhandel | 72 | Paarhandel | PAARE | 0.72 | 7.0 % | -11.5 % | 23 |
| Quartalszahlen | 33 | Vor Quartalszahlen | AKTIEN | 0.68 | 4.1 % | -2.8 % | 11 |
| Rotation & Faktoren | 1858 | Risk-Parity | MULTI | 0.35 | 4.8 % | -10.1 % | 194 |
| Rücksetzer kaufen | 3900 | Williams-%R | AKTIEN | 0.42 | 6.4 % | -19.4 % | 338 |
| Tageshandel & Overnight | 510 | Gap-Momentum (Tageshandel) | QQQ | -0.02 | 2.5 % | -10.6 % | 18 |
| Taktische Asset-Allokation | 78 | VAA (Keller) | TAA | 0.25 | 5.1 % | -20.5 % | 12 |
| Trendfolge | 1228 | SMA-Kreuz | MULTI | 0.38 | 5.9 % | -20.8 % | 273 |
| Volatilität & VIX | 537 | VIX-Filter | QQQ | 0.57 | 12.4 % | -33.6 % | 78 |

## Verlaesslichkeit

- Zusammenhang Auswahl-Rang <-> Test (Spearman): **0.54**
- Von den 50 besten der Auswahl schlagen im Test 13 die Sharpe von SPY (0.61).
- Alle Varianten: 1129 von 9430 schlagen SPY im Test (Sharpe).
- Median-Sharpe im Test: Top-50 der Auswahl 0.45, alle 0.29.
- Gluecks-Schwelle: bei 7989 Varianten waere die beste Sharpe ueber 15 Jahre allein durch Zufall etwa 0.95.

## Intraday (Stundenkurse, ~2 Jahre)

- Noise-Area (1h) QQQ (n=21, mult=1.5, seite=long-short, exit=tagesende): Sharpe Auswahl 0.67, Test 0.28, Rendite Test 2.5 %
- Noise-Area (1h) QQQ (n=14, mult=1.0, seite=nur-long, exit=tagesende): Sharpe Auswahl 0.52, Test -0.30, Rendite Test -2.5 %
- Noise-Area (1h) QQQ (n=21, mult=1.25, seite=nur-long, exit=tagesende): Sharpe Auswahl 0.50, Test -0.14, Rendite Test -1.1 %
- Noise-Area (1h) QQQ (n=14, mult=1.25, seite=long-short, exit=tagesende): Sharpe Auswahl 0.49, Test -0.04, Rendite Test -0.8 %
- Noise-Area (1h) QQQ (n=21, mult=1.25, seite=long-short, exit=tagesende): Sharpe Auswahl 0.49, Test 0.15, Rendite Test 1.3 %
- Kaufen & Halten SPY: Rendite Test 16.2 %
- Kaufen & Halten QQQ: Rendite Test 19.3 %
- Kaufen & Halten IWM: Rendite Test 18.1 %
- Kaufen & Halten DIA: Rendite Test 12.5 %
