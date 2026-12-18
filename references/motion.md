# Motion principles for interfaces

## Why animate (if none apply, don't)

1. **Orientation** — show where something came from/went (a panel slides from the edge it lives on).
2. **Feedback** — confirm an action (press, success, error shake).
3. **Continuity** — preserve context across state changes (shared-element transitions).
4. **Attention** — draw the eye to one change (sparingly).
5. **Character** — brand personality, in moments that aren't repeated hundreds of times a day.

Don't animate high-frequency actions (keyboard shortcuts, typing, list navigation), and never
make users wait for an animation to use the UI.

## Response-time anchors (Nielsen)

0.1 s feels instantaneous; 1 s keeps the flow of thought; 10 s loses attention. UI animations
therefore mostly live in **100–500 ms**.

## Durations (starting points)

| Motion | Duration |
|---|---|
| Micro feedback (button press, toggle, checkbox) | 100–200 ms |
| Small elements (tooltip, dropdown) | 150–250 ms |
| Medium (modal, card expand, page section) | 250–400 ms |
| Large / full-screen transitions | 400–600 ms |
| Exits | ~20–30% shorter than entrances |
Material 3 tokens use short (50–200 ms), medium (250–400 ms), long (450–600 ms) and extra-long
bands. Larger distance and larger elements → longer duration; on mobile, often shorter than
desktop for the same move because the distance is smaller.

## Easing

- **Ease-out (decelerate)** for things entering or responding to the user.
- **Ease-in (accelerate)** for things leaving.
- **Ease-in-out** for things moving from one place on screen to another.
- **Linear** only for continuous loops, progress and scrubbed scroll animations.
- Material 3: standard `cubic-bezier(0.2, 0, 0, 1)`; emphasized decelerate
  `cubic-bezier(0.05, 0.7, 0.1, 1)`; emphasized accelerate `cubic-bezier(0.3, 0, 0.8, 0.15)`.
- **Springs** (stiffness/damping/mass, or Apple's response/damping-fraction) feel natural and
  are interruptible — Apple's platforms and Material 3 Expressive's motion physics system use
  springs. Critically damped (no overshoot) for UI; slight bounce for playful brands only.

## Principles (from Disney's 12, adapted for UI)

Easing (slow in/out) · anticipation (tiny pre-move for big actions) · follow-through and
overlapping action (children settle slightly after parents) · staging (one focal motion at a
time) · arcs (natural paths for large moves) · squash and stretch (very subtle, for playful
feedback) · secondary action (supporting detail, e.g. icon morph while the panel opens) ·
timing (consistent per element type) · exaggeration (only for delight moments).

## Choreography

- Stagger lists by 20–50 ms per item, capped (don't make the 20th item wait 1 s).
- Move related elements together (common fate); lead with the element the user acted on.
- Keep a single motion system: shared easing and duration tokens across the product.

## Reduced motion and accessibility

- Respect `prefers-reduced-motion: reduce`: replace movement/parallax/zoom with fades or instant
  changes; stop autoplaying loops; keep essential feedback.
- Avoid flashing more than three times per second (WCAG 2.3.1); avoid large parallax and
  zooming motion that can trigger vestibular discomfort.
- Anything that moves for more than 5 s automatically needs a pause control (WCAG 2.2.2).

## Performance

Animate `transform` and `opacity` (compositor-friendly); avoid animating layout properties
(width, height, top, left) and heavy filters/blur on large areas; use `will-change` sparingly;
test on mid-range phones at 4–6× CPU throttling.

Sources: Material Design 3 motion guidelines (and M3 Expressive, 2025), Apple HIG Motion,
IBM Carbon motion (productive vs expressive), Val Head *Designing Interface Animation*,
NN/g articles on animation duration and purpose.
