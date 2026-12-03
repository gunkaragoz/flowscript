# FlowScript Project Memory

## Architecture
- Single-file app: `index.html` contains all parser, layout (ELK), and renderer code
- Uses ELK.js 0.9.3 (CDN) with `layered` algorithm
- Eraser.io-compatible syntax with `.flow` file format

## Key Bug Fix: Cross-Group Re-entrant Flow Layout (2026-02-12)
**Problem**: When a flow chain alternates between groups (n8n -> make-products -> n8n -> make-attributes -> n8n), ELK's `INCLUDE_CHILDREN` hierarchy mode cannot properly handle this. Groups are atomic rectangles that can't be split, causing incorrect stacking.

**Solution**: Dual layout strategy in `layout()` function:
1. **`hasReentrantFlows` detection**: Checks if any group has BOTH outgoing and incoming cross-group edges
2. **`layoutHierarchical()`**: Used when no re-entrant flows (standard hierarchical ELK with `INCLUDE_CHILDREN`)
3. **`layoutFlat()`**: Used for re-entrant flows — side-by-side layout:
   - Primary group (re-entrant one) laid out independently with dummy ordering edges
   - Satellite groups laid out independently
   - Satellites positioned to the right of primary group, vertically aligned with exit nodes
   - Cross-group edges routed manually with orthogonal paths

**Key functions**: `traceReentry()`, `layoutFlat()`, `layoutHierarchical()`

## Direction Aliases
- `direction top` = `down` (top-to-bottom), `direction bottom` = `up` (bottom-to-top)
- Parser regex: `/direction\s+(down|up|left|right|top|bottom)/i`
