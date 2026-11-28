# UMAN flush process

Interactive view of how the UMAN supply-chain flush turns available resources (AR) into domestic material consumption (DMC), round by round, for Sweden, Portugal and Italy at several geographic scales (latest year of each area).

**Open the page:** https://makijota.github.io/uman-flush/

## What it shows

1. **Flows**: IN (domestic extraction + imports + national inflows), OUT (exports + national outflows), and AR = IN − OUT.
2. **Split**: products with AR > 0 are available resources. Products with AR < 0 are export deficits (they left the area in larger amounts than they entered).
3. **Production rounds**: available resources go to final use or to products with no industrial user (both into the DMC bag), or into industries. Industries consume part of what they receive and turn the rest into products. The output either stays (same CN4 as the input), covers export deficits, or moves on to the next round.
4. **End**: what is still circulating is counted as consumed. Remaining deficits are netted against similar products (CN6/CN4), and what is left are **unbalanced exports**. DMC − unbalanced exports = AR.

Use the material-group filter to follow biomass, chemicals, fossil, metals, non-metallic minerals or other materials. Products are split into materials with PRODCAT shares.

## Data

All values are aggregates by material group and production round. Sweden: UMAN pipeline on SCB statistics, computed at CN8. Portugal and Italy: rebuilt from national statistics (INE, ISTAT), computed at CN4. The page is a static snapshot, rebuilt when the model changes.
