# Methodology & Source-Reliability Framework

This topic is politically contested. Official El Salvador statistics (especially
homicides and prison data under the state of exception) are disputed by
independent monitors, and the government has restricted access to public data.
Therefore every claim is tagged by **source tier** and **confidence**, and where
sources disagree, the disagreement itself is reported.

## Source tiers

- **T1 — Official / primary**: Gobierno de El Salvador, Policía Nacional Civil (PNC),
  Dirección General de Centros Penales (DGCP), Banco Central de Reserva (BCR),
  Fiscalía General (FGR), Asamblea Legislativa, official gazette (Diario Oficial).
- **T2 — International / independent institutions**: UNODC, World Bank, IMF, IDB/BID,
  ECLAC/CEPAL, InSight Crime, Human Rights Watch, Amnesty International, WOLA,
  Cristosal, ICG (Crisis Group), academic peer-reviewed work.
- **T3 — Media / estimates**: reputable press (Reuters, AP, BBC, El Faro, AFP) and
  analyst estimates where no T1/T2 figure exists.

When citing, prefer T1 for official counts and T2 for independent verification.
Flag clearly when a number exists **only** at T3.

## Confidence levels

- **High** — corroborated by ≥2 independent tiers, recent, consistent.
- **Medium** — single reputable source, or sources roughly agree but with caveats.
- **Low** — single T3 estimate, outdated, or sources materially disagree.

## Claim recording format (used in every per-topic file)

Each data point MUST be recorded as a row:

| Claim | Value / figure | Date / period | Source (name) | URL | Tier | Confidence | Notes |
|-------|----------------|---------------|---------------|-----|------|-----------|-------|

## Anti-hallucination rules (enforced by the evaluator)

1. No figure without a real, resolvable source URL. If unknown → write "not found".
2. Distinguish **reported/official** vs **independent/estimated** numbers explicitly.
3. Note contested figures (e.g., homicide definitions that exclude killings of
   alleged gang members, or deaths in custody).
4. Prefer the most recent data and always state the period.
5. Never interpolate or "round to a plausible number." Quote the source figure.
