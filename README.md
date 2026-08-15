# Consensus Orbit — GenLayer Loading Spinner

Consensus Orbit is an original animated loading spinner designed for the GenLayer Portal community builder task.

It translates GenLayer's consensus idea into motion:

**Reason → converge → consensus → repeat**

Five validator-inspired nodes orbit a central consensus core. Their paths periodically tighten toward the center, visually representing independent reasoning resolving around shared agreement.

## Why this design

The Portal spinner needs to be seen repeatedly across loading states, so the design is intentionally:

- simple enough for frequent use;
- distinct enough to feel GenLayer-specific;
- smooth in an infinite loop;
- readable at small UI sizes;
- usable on both light and dark backgrounds;
- lightweight and dependency-free.

## GenLayer Identity

The animation uses GenLayer's Kinetic Cobalt:

`#110FFF`

The central diamond-like consensus core and orbiting validator nodes create the recognizable visual language.

## Motion Concept

The animation moves through four phases:

1. Independent orbit
2. Convergence
3. Consensus acknowledgement
4. Release back into orbit

## Included Files

- `spinner.svg` — standalone animated SVG deliverable
- `index.html` — interactive presentation page
- `style.css` — CSS implementation and responsive preview
- `README.md` — design and integration documentation

## Supported Sizes

- 16px
- 24px
- 32px
- 48px

The preferred Portal implementation size is around **24–32px**.

## Light and Dark Mode

The preview demonstrates the spinner on both light and dark Portal-style backgrounds.

## Accessibility

- accessible loading labels
- scalable SVG geometry
- `prefers-reduced-motion` support

## Technology

Built entirely with SVG, CSS animations, and HTML.

No JavaScript or animation framework is required.

## Standalone Usage

```html
<img src="./spinner.svg" width="32" height="32" alt="Loading">
```

## Local Preview

```bash
python3 -m http.server 4173
```

Then open port `4173`.

## Submission

Designed and built as a community contribution for the GenLayer Portal loading experience.
