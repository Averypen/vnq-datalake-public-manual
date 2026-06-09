# Global Expansion Plan

The public roadmap expands from a US equity data lake into a global equity research foundation.

## Suggested Expansion Order

1. US equities
2. Australia
3. Developed Asia
4. Developed Europe
5. A-share market
6. Emerging markets

## Why Not Add Every Market At Once

Global markets differ in:

- trading calendars
- currencies
- corporate actions
- ticker formats
- holidays
- market microstructure
- liquidity regimes
- listing and delisting conventions

## A-Share Special Handling

A-share integration should not be treated as a simple country suffix extension. It needs market-specific fields:

- limit-up and limit-down
- suspension
- ST classification
- board classification
- T+1 execution assumptions
- auction/liquidity constraints

## Research Expansion Principle

Each new market should be added with:

1. schema extension
2. validation extension
3. universe snapshot process
4. calendar integration
5. synthetic public example
6. documented failure modes
