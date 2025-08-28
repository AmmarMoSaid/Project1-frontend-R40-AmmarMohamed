# Styles and Customization

This guide summarizes key CSS classes, states, and how to customize the appearance using `CSS/stylesheet1.css`.

## Global

- Body: sets `background-color: aliceblue`, resets padding and margin.
- Fonts: Font Awesome is available via `CSS/all.css`. Project uses system sans-serif in links by default.

## Header

- `.header`: fixed top bar, rounded, semi-transparent. Adjust height, `background-color`, and `opacity` here.
- `.header-contant`: positions children absolutely (icons, search, nav).
- `.header-img`: logo sizing and border radius.
- `.header-links` and `li`: inline navigation layout.
- `.head-a`: link underline animation via `::after`; color via `.head-a`.
- `.list-dropdown .drop`: hidden by default, shown on hover via `.list-dropdown:hover .drop` with transitions.
- `.icon1`: large left icon positioning; adjust `top/left` to move.
- `.header-search`: absolute positioned search field.

Customization tips:
- To change the hover underline color, edit `.head-a::after { background-color: ... }`.
- To disable fixed header, remove `position: fixed;` from `.header`.

## Hero/Agency

- `.agency-container`: full-height hero with background image set to `../images/p3.jpg`. Replace image or override with another selector.
- `.agency-overlay`: dark overlay using `rgba(0,0,0,.5)`.
- `.agency-content`: centered content with transform.
- `.agency-title1`, `.agency-title2`: typography and text-shadow.
- `.agency-btn` with `#btn1`, `#btn2`: primary/secondary background colors.

Customization tips:
- Swap background: `.agency-container { background-image: url(../images/your.jpg) }`.
- Adjust hero height by changing `height: 100vh` to a fixed value.

## Welcome/Features

- `.welcome`: full viewport section; adjust `height` as needed.
- `.welcome-title`, `.welcome-line`: section heading style.
- `.welcome-div`: card layout classes `div1|div2|div3` for variants.
- `.icon`: Font Awesome icon sizing and color controlled globally/in-card.

## Featured Works

- `.works`: section wrapper.
- `.works-div`: grid items with image `.works-img` and overlay content `.contain-text`.
- `.w-icons .w-icon`: action icons; `.wi1`, `.wi2` variants.

## Offer/Services

- `.offer`: section wrapper.
- `.offer-div`: service cards with `.offer-icon`, `.offer-text`, `.offer-details`.

## Stats (Section 6)

- `.sec6-parent` and `.sec6-overlay`: background and overlay.
- `.sec6-items` and `.sec6item`: stats layout.
- `.sec6-icon`, `.sec6-text`: icon and text styles.

## Pricing

- `.pricing`: wrapper with `.pricing-title` and `.pricing-line`.
- `.pricing-divs`: pricing cards `sec7-div1..3` with `.pricing-month`, `.pricing-p`, `.pricing-h2`, `.pricing-btn`.

## Testimonials (Section 8)

- `.sec8-parent`, `.sec8-container`, `.sec8-overlay` for layout.
- `.sec8item`, `.sec8-img`, `.sec8-text*` for content.

## Team

- `.Team` section with `.team-title`, `.team-line`.
- `.team-divs`, `.team-image`, `.team-img`, `.team-icons`, `.team-text`.

## News

- `.news`, `.news-divs`, `.news-image`, `.news-img`, `.contain-news`, `.new-icon`, `.news-t1`, `.news-t2`, `.news-link`.

## Footer

- `.footer`, `.footer-img`, `.f-icon`, `.footer-h2`.

## Responsive Considerations

The current stylesheet lacks explicit media queries in the sampled lines. To add responsiveness, create breakpoints in `CSS/stylesheet1.css`, for example:

```css
@media (max-width: 768px) {
	.header { height: 60px; }
	.header-links { font-size: 22px; }
	.agency-title1 { font-size: 42px; }
}
```

## Theming

Define CSS variables at the root and use them across components to simplify theming:

```css
:root {
	--brand: #35bcff;
	--text: #000;
	--bg: aliceblue;
}
.header { background-color: var(--brand); }
body { color: var(--text); background-color: var(--bg); }
```

Apply variables gradually to existing rules to centralize color control.

## Utility Patterns

- Use modifier classes like `.is-active`, `.is-hovered`, `.is-disabled` alongside component classes to indicate state.
- Example:

```html
<button class="agency-btn is-active" id="btn2">Get Started</button>
```

And in CSS:

```css
.agency-btn.is-active { box-shadow: 0 0 0 3px rgba(53,188,255,.3); }
.agency-btn.is-disabled { opacity: .5; pointer-events: none; }
```