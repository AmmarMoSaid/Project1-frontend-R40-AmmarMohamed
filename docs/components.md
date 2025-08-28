# Components Guide

This document lists public components and their CSS interfaces (classes to apply, structure to follow). Copy the minimal HTML skeletons into `index.html` or new pages to reuse.

## Header

- Container: `.header`
- Content wrapper: `.header-contant`
- Logo image: `.header-img`
- Nav list: `.header-links` with `.head-a` links
- Dropdown: `.list-dropdown > .drop` with `.s1` items
- Search: `.header-search` and optional icon `.icon1`

Example:
```html
<div class="header">
  <div class="header-contant">
    <img src="images/h5.jpg" alt="" class="header-img">
    <a href="#"><i class="fas fa-laptop-code icon1"></i></a>
    <input type="search" class="header-search" placeholder="Search...">
    <ul class="header-links">
      <li><a href="#" class="head-a">Home</a></li>
      <li class="list-dropdown">
        <a href="#" class="head-a">Blog</a>
        <ul class="drop">
          <li class="s1"><a href="#" class="header-link head-a">Scents History</a></li>
        </ul>
      </li>
      <li><a href="#" class="head-a h1">Contact Us</a></li>
    </ul>
  </div>
</div>
```

## Hero/Agency Section

- Container: `.agency-container`
- Overlay: `.agency-overlay`
- Content: `.agency-content`
- Title: `.agency-title1`, subtitle: `.agency-title2`
- Buttons: `.agency-btn` with ids `#btn1`, `#btn2`

Example:
```html
<div class="agency-container">
  <div class="agency-overlay">
    <div class="agency-content">
      <h2 class="agency-title1">we are creative agency</h2>
      <p class="agency-title2">Discover a world of luxury fragrances...</p>
      <button class="agency-btn" id="btn1">Learn More</button>
      <button class="agency-btn" id="btn2">Get Started</button>
    </div>
  </div>
</div>
```

## Welcome/Features

- Section: `.welcome`
- Container: `.welcome-container`
- Title and line: `.welcome-title`, `.welcome-line`
- Cards container: `.welcome-divs`
- Card: `.welcome-div` with `div1|div2|div3`
- Icon: `.icon` (Font Awesome), text: `.welcome-h2`, `.welcome-p`, link `.welcome-h3`

Example card:
```html
<div class="welcome-div div1">
  <i class="fas fa-lightbulb icon"></i>
  <h2 class="welcome-h2">fully customizible</h2>
  <p class="welcome-p">Perfume with floral aroma burst</p>
  <a href="#"><h3 class="welcome-h3">read more</h3></a>
</div>
```

## Featured Works Grid

- Section: `.works`
- Title and line: `.works-title`, `.works-line`
- Item: `.works-div` with `d1..d6`
- Image: `.works-img`
- Text overlay container: `.contain-text` with `.w-text1`, `.w-text2`, icons `.w-icons` and `.w-icon` (`.wi1`, `.wi2`)

Example item:
```html
<div class="works-div d1">
  <div class="contain-text">
    <h3 class="w-text1">Category</h3>
    <h5 class="w-text2">New Technology</h5>
    <div class="w-icons">
      <i class="far fa-heart w-icon wi1"></i>
      <i class="fab fa-pinterest-square w-icon wi2"></i>
    </div>
  </div>
  <img src="images/product6.jpg" alt="" class="works-img">
</div>
```

## Offer/Services

- Section: `.offer`
- Title and line: `.offer-title`, `.offer-line`
- Card: `.offer-div` with `d1..d6`
- Icon: `.offer-icon`, heading `.offer-text`, text `.offer-details`

Example:
```html
<div class="offer-div d2">
  <i class="fas fa-magic offer-icon"></i>
  <h2 class="offer-text">Exclusive and Unique Fragrances</h2>
  <p class="offer-details">Discover rare and exclusive perfumes...</p>
</div>
```

## Stats (Section 6)

- Parent: `.sec6-parent` with `.sec6-overlay`
- Container: `.sec6-container`
- Items wrapper: `.sec6-items`
- Item: `.sec6item`
- Icon: `.sec6-icon`, value/text `.sec6-text`

Example:
```html
<div class="sec6item">
  <i class="fas fa-users sec6-icon"></i>
  <h3 class="sec6-text">150K</h3>
  <span class="sec6-text">happy clients</span>
</div>
```

## Pricing

- Section: `.pricing`
- Title and line: `.pricing-title`, `.pricing-line`
- Card: `.pricing-divs` with `sec7-div1..3`
- Price container: `.pricing-month`, price `.pricing-p`, feature `.pricing-h2`, button `.pricing-btn`

Example:
```html
<div class="pricing-divs sec7-div1">
  <h3 class="pricing-title1">Basic</h3>
  <div class="pricing-month">
    <p class="pricing-p">9$</p>
    <p class="pricing-p">/month</p>
  </div>
  <h2 class="pricing-h2">1GB Diskspace</h2>
  <button class="pricing-btn">Subscribe Now</button>
</div>
```

## Testimonials (Section 8)

- Parent: `.sec8-parent`
- Container: `.sec8-container` with `.sec8-overlay`
- Items: `.sec8-items`
- Card: `.sec8item`
- Image: `.sec8-img`, name `.sec8-text`, role `.sec8-text2`, blurb `.sec8-text3`

## Team

- Section: `.Team`
- Title and line: `.team-title`, `.team-line`
- Card: `.team-divs` with `sec9-div1..3`
- Image wrapper: `.team-image`, image `.team-img`
- Socials: `.team-icons` with Font Awesome brand icons
- Text: `.team-text`

## News/Blog

- Section: `.news`
- Title and line: `.news-title`, `.news-line`
- Card: `.news-divs` with `sec10-div1..3`
- Image wrapper: `.news-image`, image `.news-img`
- Meta: `.contain-news` with `new-icon`
- Title `.news-t1`, text `.news-t2`, link `.news-link`

## Footer

- Section: `.footer`
- Background image: `.footer-img`
- Social icons: `.f-icon`
- Copyright: `.footer-h2`

---

All components are presentational; modify styles in `CSS/stylesheet1.css` if you need layout changes or responsive behavior.