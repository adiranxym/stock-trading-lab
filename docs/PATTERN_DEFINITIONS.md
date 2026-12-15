# Initial Pattern Definitions

This document defines the deliberately limited v0.1 catalog. It is a research and implementation specification, not a claim that every pattern can be reliably inferred from every screenshot.

## General requirements

Every detector must return:
- Pattern/structure identifier and rule version.
- Candidate status: detected, possible, rejected, or uncertain.
- Supporting evidence.
- Counter-evidence and missing inputs.
- Invalidation conditions.
- Numeric measurements and their source/precision, if any.
- A clear distinction between recognition confidence and future outcome probability.

Return uncertain when required pivots, scale, timeframe, or candle information cannot be established. Never invent hidden OHLC values.

## 1. Trend and market structure

### Uptrend
A sequence of identifiable swing highs and lows that generally progresses to higher highs and higher lows over the visible interval.

Evidence:
- At least two meaningful swing-high points and two swing-low points where visible.
- Later pivots are higher than preceding corresponding pivots.
- No clear contradictory lower-low breakdown in the visible structure.

Limitations: cropping may hide earlier pivots; moving-average slope alone is insufficient proof.

### Downtrend
A sequence of identifiable swing highs and lows that generally progresses to lower highs and lower lows. Apply the corresponding evidence and limitations used for uptrend.

### Range-bound structure
Price repeatedly oscillates between identifiable upper and lower zones without a sustained sequence of higher highs/higher lows or lower highs/lower lows.

Evidence includes multiple reactions near both boundaries and no confirmed sustained acceptance outside the range in the visible interval. Do not force exact boundaries if the price axis is unreadable.

## 2. Double top and double bottom

### Double top candidate
Two distinct swing highs near a similar price zone, separated by a visible intervening reaction low.

Evidence: two identifiable peaks, a visible intervening trough, and approximate peak similarity judged with respect to chart scale and volatility.

Confirmation should require a break of the intervening neckline/low zone. Before confirmation, label it a candidate rather than a completed reversal.

Weakening evidence: sustained acceptance above the peak zone, non-distinct peaks, or insufficient intervening reaction.

### Double bottom candidate
Two distinct swing lows near a similar price zone, separated by a visible intervening reaction high.

Confirmation should require a break of the intervening neckline/high zone. Before confirmation, label it a candidate.

Weakening evidence: sustained acceptance below the trough zone, non-distinct lows, or insufficient intervening reaction.

## 3. Ascending and descending triangles

### Ascending triangle candidate
A relatively flat upper resistance zone with rising reaction lows converging toward it.

Evidence: at least two meaningful reactions near the upper zone, rising intervening lows, and visible convergence. A breakout is a separate event and must not be assumed.

### Descending triangle candidate
A relatively flat lower support zone with falling reaction highs converging toward it.

Evidence: at least two meaningful reactions near the lower zone, falling intervening highs, and visible convergence. A breakdown is a separate event and must not be assumed.

## 4. Candlestick engulfing patterns

### Bullish engulfing candidate
A bearish candle followed by a bullish candle whose real body visibly engulfs the prior real body, subject to the implementation's documented treatment of equal boundaries and gaps.

Both bodies must be sufficiently visible; direction and body boundaries must be distinguishable. If comparison is unreliable, return uncertain. Trend/location context is reported separately from the candle definition.

### Bearish engulfing candidate
A bullish candle followed by a bearish candle whose real body visibly engulfs the prior real body, subject to the same boundary conventions and visibility requirements.

## 5. Breakout and breakout-retest context

### Breakout candidate
Price moves beyond an identified support/resistance or range boundary. Distinguish a boundary test, intrabar excursion, candle close beyond the boundary (only if reliably visible), and follow-through/acceptance if later candles are visible.

Do not call a wick-only excursion a confirmed closing breakout.

### Breakout retest candidate
After a visible breakout, price returns toward the broken boundary and shows evidence of holding or rejecting it. State whether the retest is confirmed, possible, or not observable. A successful retest is not guaranteed.

## 6. General exclusions for v0.1

Not required in the initial implementation:
- Head-and-shoulders and inverse head-and-shoulders.
- Cup-and-handle.
- Flags and pennants.
- Complex harmonic patterns.
- Elliott Wave counts.
- Pattern-derived price targets requiring precise measurements unavailable from the screenshot.

These may be considered later after data representation and validation methods are defined.

## 7. Validation requirements

- Use synthetic or licensed fixtures with documented expected labels.
- Include negative and ambiguous examples.
- Test that insufficient visual evidence returns uncertain.
- Test counter-evidence and invalidation behavior.
- Report precision/recall only against a documented labeled evaluation set.
- Do not claim predictive edge from pattern-recognition accuracy.
