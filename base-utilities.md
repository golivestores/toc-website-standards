# Base Utilities — Shared CSS & JS Patterns

These patterns are shared across all blocks. Include them once at project level. Block files assume these exist.

## CSS Reset & Base
Same as ToB:
```css
*, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  font-family: var(--font-body);
  color: var(--color-text-primary);
  background: var(--color-bg-white);
  line-height: 1.7;
  font-size: 16px;
  overflow-x: hidden;
}
img { max-width: 100%; height: auto; display: block; }
a { text-decoration: none; color: inherit; }
ul { list-style: none; }
```

## Container
```css
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}
```

## Section Header
Same as ToB but note that ToC blocks may use left-aligned or center-aligned headers. The default is centered:
```css
.section-header {
  text-align: center;
  margin-bottom: 48px;
}
.section-tag {
  display: inline-block;
  font-family: var(--font-body);
  font-size: 12px;
  font-weight: 600;
  color: var(--color-accent);
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-bottom: 12px;
}
.section-title {
  font-family: var(--font-heading);
  font-size: clamp(28px, 3.5vw, 44px);
  font-weight: 700;
  color: var(--color-text-primary);
  line-height: 1.15;
}
.section-subtitle {
  font-size: 16px;
  color: var(--color-text-secondary);
  margin-top: 12px;
  max-width: 560px;
  margin-left: auto;
  margin-right: auto;
}
```

Note: Unlike ToB, section-tag does NOT have ::before/::after decorative lines by default (consumer sites typically don't use that industrial pattern). Individual blocks can add decorations as needed.

## Reveal Animation
Same as ToB:
```css
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

## Button Primitives
Adapted for DTC — buttons use --radius-button token and are softer:

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: var(--color-accent);
  color: var(--color-bg-white);
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  padding: 14px 32px;
  border: 2px solid var(--color-accent);
  border-radius: var(--radius-button);
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-primary:hover {
  background: var(--color-accent-hover);
  border-color: var(--color-accent-hover);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.btn-outline {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: transparent;
  color: var(--color-text-primary);
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  padding: 14px 32px;
  border: 2px solid var(--color-text-primary);
  border-radius: var(--radius-button);
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-outline:hover {
  background: var(--color-text-primary);
  color: var(--color-bg-white);
  transform: translateY(-2px);
}

.btn-white {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: var(--color-bg-white);
  color: var(--color-text-primary);
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  padding: 14px 32px;
  border: 2px solid var(--color-bg-white);
  border-radius: var(--radius-button);
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-white:hover {
  background: transparent;
  color: var(--color-bg-white);
  transform: translateY(-2px);
}

.btn-ghost-white {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: transparent;
  color: var(--color-bg-white);
  font-family: var(--font-body);
  font-size: 15px;
  font-weight: 600;
  padding: 14px 32px;
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: var(--radius-button);
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-ghost-white:hover {
  border-color: var(--color-bg-white);
  background: rgba(255,255,255,0.1);
  transform: translateY(-2px);
}

.btn-cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  background: var(--color-accent);
  color: var(--color-bg-white);
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 600;
  padding: 10px 24px;
  border: none;
  border-radius: var(--radius-button);
  cursor: pointer;
  transition: all var(--transition-base);
}
.btn-cta:hover {
  background: var(--color-accent-hover);
  transform: translateY(-1px);
  box-shadow: var(--shadow-sm);
}

.learn-more {
  font-family: var(--font-body);
  font-size: 14px;
  font-weight: 600;
  color: var(--color-accent);
  display: inline-flex;
  align-items: center;
  gap: 6px;
  transition: gap var(--transition-base);
}
.learn-more:hover { gap: 12px; }
.learn-more svg { width: 16px; height: 16px; }
```

## Star Rating (ToC-specific)
```css
.star-rating {
  display: inline-flex;
  gap: 2px;
}
.star-rating .star-filled {
  color: var(--color-star);
}
.star-rating .star-empty {
  color: var(--color-star-empty);
}
```

## Product Badge (ToC-specific)
```css
.product-badge {
  display: inline-block;
  background: var(--color-badge-bg);
  color: var(--color-badge-text);
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  padding: 4px 10px;
  border-radius: 4px;
}
```

## Price Display (ToC-specific)
```css
.price {
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 18px;
  color: var(--color-text-primary);
}
.price-compare {
  font-size: 14px;
  color: var(--color-text-muted);
  text-decoration: line-through;
  margin-left: 8px;
}
.price-sale {
  color: var(--color-sale);
}
```

## Marquee Animation (ToC-specific — used by announcement bars and trust bars)
```css
.marquee-track {
  display: flex;
  animation: marquee-scroll var(--marquee-duration, 30s) linear infinite;
  width: max-content;
}
@keyframes marquee-scroll {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
```

## JavaScript Utilities

### Reveal Observer (same as ToB)
```js
(function() {
  const observerOptions = { threshold: 0.15, rootMargin: '0px 0px -40px 0px' };
  const revealObserver = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry) {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        revealObserver.unobserve(entry.target);
      }
    });
  }, observerOptions);
  document.querySelectorAll('.reveal').forEach(function(el) {
    revealObserver.observe(el);
  });
})();
```

### Staggered Grid Reveal
```js
document.querySelectorAll('[data-stagger-reveal]').forEach(function(grid) {
  grid.querySelectorAll('.reveal').forEach(function(el, i) {
    el.style.transitionDelay = (i * 0.1) + 's';
  });
});
```

### Smooth Scroll for Anchor Links
```js
document.querySelectorAll('a[href^="#"]').forEach(function(anchor) {
  anchor.addEventListener('click', function(e) {
    const href = this.getAttribute('href');
    if (href === '#') return;
    e.preventDefault();
    const target = document.querySelector(href);
    if (target) {
      const navHeight = document.querySelector('[class*="nav"]')?.offsetHeight || 0;
      const pos = target.getBoundingClientRect().top + window.scrollY - navHeight;
      window.scrollTo({ top: pos, behavior: 'smooth' });
    }
  });
});
```

## Responsive Breakpoints
| Breakpoint | Target |
|-----------|--------|
| `max-width: 1200px` | Tablet landscape / small desktop |
| `max-width: 768px` | Tablet portrait / mobile |

Standard responsive patterns:
- 4-col grid → 2-col at 1200px → 1-col at 768px
- 3-col grid → 2-col at 1200px → 1-col at 768px
- 2-col split → 1-col stack at 768px
- Hide secondary nav elements, simplify mega menus on mobile
- Product grids: 4-col → 2-col at 1200px → 2-col at 768px (keep 2-col for products on mobile for better UX)
