# EXTRACTION ECONOMY v13.1 - The Ledger

An educational browser-based economic simulator built as part of the ATLAS (Applied Technology for Localized Academic Sovereignty) framework.

## Overview

This single-file deployment models the tension between monopolistic rent-seeking and free-market value creation through interactive gameplay mechanics.

- **Monopoly Path**: Build "The Cage" (Cloud -> Proprietary Formats -> SaaS), enforce dependency, extract maximum revenue
- **Friedman Path**: Maintain open formats, generate macroeconomic regeneration, survive competitor threats through R&D merit
- **Fiduciary Trap**: Board demands infinite month-over-month compounding growth - miss targets and face termination

## Features

### State Machine Operations
- Monthly game loop with `next_tick()`
- Churn calculation based on user satisfaction vs dependency
- Engineer retention mechanics with Non-Compete protocols
- Memory bounds enforcement (history arrays capped at 50 entries)

### Economic Philosophy
- **Dependency/Lock-in** mechanics that trap users but drain satisfaction
- **GDP regeneration** through open standards and fair pricing
- **Market expansion** triggered by Universal Interoperability + Transparent Billing

## Technical Details

- Single-file HTML/CSS/JS deployment
- Responsive CSS Grid for iPad touch interfaces
- Vanilla JS DOM manipulation
- Fixed-viewport "Cockpit" design scaling down to 950px

## Game States

### Termination Conditions
1. **Board Termination**: Fiduciary duty failures, missed growth targets
2. **Bankruptcy**: Capital reserves depleted
3. **Host Collapse**: GDP viability ≤20% (extraction hollows economy)
4. **Market Rejection**: Users < 501 (no dependency built before cage)
5. **Antitrust Intervention**: Political capital ≤10% (regulatory capture failed)

## Development

### State Variables
- `state.ext`: Total extracted revenue
- `state.lob`: Lobbying/PR expenditures  
- `state.eng_morale`: Engineering team morale
- `state.board_patience`: Board tolerance for non-extraction paths
- `state.comp_threat`: Competitor threat level
- `state.market_expansion`: Free market expansion flag

### Protocol Logic
```javascript
// Example: Lobbying protocols update state.lob
if(protocols.inf_moat) { 
    expenses += 65000; 
    state.lob += 65000; // FIXED!
    pol_boost += 5; 
}
```

## Deployment

This application runs entirely in the browser with no server requirements.

### GitHub Pages
Deployed via GitHub Pages at: `https://theTotesmagoats.github.io/atlas-extraction-economy-v13.1/`

## License

This educational tool is provided as-is for academic and research purposes.

---

**Version**: v13.1 "The Ledger"  
**Framework**: ATLAS (Applied Technology for Localized Academic Sovereignty)  
**Last Updated**: March 2026