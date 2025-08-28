# Icons Guide (Font Awesome)

This project uses Font Awesome Free 5.15.4 via `CSS/all.css` and the `webfonts/` directory.

## How it works

- Font Awesome CSS defines families like `.fas` (solid), `.far` (regular), and `.fab` (brands).
- Icons are added by combining a style class with an icon name class, e.g. `.fas fa-lightbulb`.
- Icons are sized and styled by CSS classes or inline styles.

## Examples

Header icon:
```html
<i class="fas fa-laptop-code icon1"></i>
```

Welcome cards:
```html
<i class="fas fa-lightbulb icon"></i>
<i class="far fa-gem icon"></i>
<i class="far fa-eye icon"></i>
```

Featured works actions:
```html
<i class="far fa-heart w-icon wi1"></i>
<i class="fab fa-pinterest-square w-icon wi2"></i>
```

Stats icons:
```html
<i class="fas fa-users sec6-icon"></i>
<i class="fas fa-shield-alt sec6-icon"></i>
<i class="fas fa-trophy sec6-icon"></i>
<i class="fas fa-layer-group sec6-icon"></i>
```

Team and footer social icons (brands):
```html
<i class="fab fa-facebook-square li1"></i>
<i class="fab fa-linkedin li2"></i>
<i class="fab fa-instagram-square li3"></i>
```

## Sizing and Colors

- Use Font Awesome utilities: `.fa-xs`, `.fa-sm`, `.fa-lg`, `.fa-2x` ... `.fa-10x`.
- Customize with project classes:
  - `.icon1`, `.w-icon`, `.sec6-icon`, `.f-icon` define position/size/color.
- Or override inline:
```html
<i class="fas fa-magic" style="font-size: 28px; color: #35bcff;"></i>
```

## Performance Notes

- The CSS references `webfonts` files (`.woff2`, `.woff`, `.ttf`, `.eot`). Keep the directory structure intact.
- Prefer `.woff2` for modern browsers.

## Adding New Icons

1. Find an icon name at Font Awesome (Free) matching 5.15.
2. Use the corresponding style prefix (`fas`, `far`, or `fab`).
3. Include in HTML with existing component classes for consistent sizing.

Example:
```html
<i class="fas fa-star sec6-icon"></i>
```