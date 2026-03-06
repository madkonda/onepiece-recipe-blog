# Onepiece Recipe Blog

Portfolio-ready static website for CSC 4370/6370 Project 1.

## Scope
- Track: Recipe Studio
- Extension Pack: Story Pack
- Tech: HTML5 + CSS3 only (no JavaScript)

## Pages
- `index.html` - home and featured dashboard
- `recipes.html` - card-grid recipe list
- `recipe-detail.html` - ingredients, steps, nutrition
- `about.html` - project story and design choices
- `team-intro.html` - project leader and responsibilities

## Core Implementation Highlights
- Semantic HTML structure and clear heading hierarchy
- Reusable CSS system with variables and shared components
- Flexbox + Grid usage across layouts
- 3+ animations/transitions (`fadeUp`, `pulseRing`, `shimmer`)
- Responsive reflow at tablet/mobile sizes
- Keyboard focus states and reduced-motion support

## Run Locally
Open `index.html` directly in a browser, or serve with:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Reflection (Design Trade-Offs)
- Used gradient placeholders instead of heavy images to keep fast load time.
- Prioritized maintainable reusable CSS over page-specific one-off styles.
- Balanced animation visibility with accessibility by including reduced-motion fallback.

## Testing Evidence
1. **Layout checks**: Verified no major overlap/clipping on 375px, 768px, and 1280px widths.
2. **Accessibility checks**: Keyboard navigation reviewed for all main links and CTA buttons.
3. **Motion checks**: Confirmed `prefers-reduced-motion` fallback minimizes animation effects.

## Bonus Concept Mapping (UI Simulation)
- **Recommendation Engine UI**: captain dashboard panel with "suggested next dish" card.
- **Predictive Progress Dashboard**: visual status panel and skeleton progress placeholders.
