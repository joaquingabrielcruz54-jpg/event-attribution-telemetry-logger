# Event Attribution & Telemetry Logger

A diagnostic observability tool written in Luau that correlates asynchronous animation streams with state-change triggers (health deltas) to identify causal entities in multi-agent environments.

### Key Engineering Features
- **Ring-Buffer Event Streaming:** Captures timestamped entity animation events alongside spatial distance and facing-angle metadata.
- **Weighted Heuristic Scoring:** Evaluates candidate events within a 2-second lookback window using a linear scoring model (`dt * 10 + dist * 0.15 - 3 * isFacing`) to rank probable sources.
- **Automated Registry & UI Diagnostics:** Builds a persistent `animationId → entity` lookup table and provides a draggable debug interface with pause, clear, and clipboard export controls.
