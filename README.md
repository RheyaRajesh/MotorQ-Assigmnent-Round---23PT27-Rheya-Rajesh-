
🔍 Discovered Schemas & Data Issues

1. Telemetry (TLM) provides continuous snapshots but contains:
    Repeated states (e.g., ignition status, battery level) 
    Missing or sparse values 
    Non-monotonic odometer readings due to noise or resets 

2. Trigger data (TRG) is event-driven but:
    Multiple PNIDs (sensors) may report the same vehicle event 
    Rapid duplicate emissions occur within short intervals 
    Ignition and battery signals are interleaved 

3. Vehicle–PNID mapping is required to resolve sensor-level signals to vehicles 

4. Synthetic overrides (SYN) provide authoritative ignition-off timestamps and must override inferred events 🛑

These issues reflect real-world telemetry systems, requiring careful time-aware logic instead of naive filtering.


🛠️ Design Choices

1. Treated events as state transitions, not continuous values 
2. Applied vehicle-level de-duplication with a 5-minute window to suppress sensor noise.
3. Preferred battery behavior over charging flags to detect charging sessions.
4. Allowed small battery dips (noise tolerance) to avoid false session splits.
5. Used nearest battery association (±300s) with a clear tie-breaker.
6. Normalized all timestamps to a single timezone to ensure safe time comparisons.
7. Avoided aggressive row deletion to preserve real-world signal variability.


🚀 What I’d Improve Next

1. Adaptive Thresholds
    Replace fixed thresholds (5-minute de-duplication, 2% noise tolerance) with data-driven or vehicle-specific thresholds.

2. Ignition-Aware Charging Validation
    Apply stricter charging detection when ignition is ON to reduce false positives from regenerative effects.

3. Session Confidence Scoring
    Assign confidence scores to charging sessions based on duration, battery delta, and data density.

4. Event Consistency Checks
    Cross-validate battery-derived charging sessions against trigger-based charging signals.

5. Scalability Improvements
    Replace row-wise logic with window-based or vectorized operations for production-scale datasets.

6. Visualization Dashboard
    Build an interactive Plotly dashboard for timeline inspection and QA validation.