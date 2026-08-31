# Consensus Convergence

A production-oriented loading spinner concept for the GenLayer Portal.

## Concept

**Consensus Convergence** visualizes independent validators communicating, synchronizing, and reaching a shared consensus around an intelligent-contract core.

The spinner is designed as a reusable loading asset rather than a decorative animation.

## Visual language

The animation contains four distinct visual elements.

### Validators

Six independent nodes surround the central core. They activate at slightly different moments to represent independent participants evaluating a state.

### Communication

Fine network lines connect the validators to the central core. Animated information pulses provide a visual indication of communication.

### Intelligent-contract core

The geometric center represents the shared intelligent-contract execution point. Its pulse acknowledges incoming validator activity.

### Consensus ring

A rotating segmented ring provides the persistent loading affordance while also representing the eventual convergence of independent participants.

## Motion sequence

The animation follows a continuous four-stage cycle:

1. **Independent** — validators activate independently.
2. **Communicate** — signals move through the network.
3. **Converge** — validator activity synchronizes.
4. **Consensus** — the central core acknowledges the synchronized state.

The cycle then repeats for continuous loading states.

## Portal-ready characteristics

- Native SVG
- No JavaScript dependency
- No external animation library
- Scalable from 16px to large loading states
- Transparent background
- Lightweight CSS/SVG animation
- Works on light and dark surfaces
- Accessible SVG labeling
- `prefers-reduced-motion` support
- Self-contained reusable asset

## Files

- `spinner.svg` — reusable production spinner
- `index.html` — visual demonstration and size testing
- `style.css` — demo presentation styles
- `README.md` — concept and implementation documentation

## Design goal

A loading indicator should communicate more than "something is happening."

This spinner uses the loading state itself to communicate a core idea:

**independent validators working toward shared consensus.**

## License

Created as a GenLayer Community Builder submission concept.
