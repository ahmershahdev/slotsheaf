# Design, accessibility, SEO and performance

## Original visual direction

Calendar-first interface, accessible date selection and clear booking steps; mobile-first schedules and staff views.

Study at least three relevant Awwwards sites during M1 and record original design decisions, accessibility trade-offs and performance measurements. Use [Awwwards mobile excellence](https://www.awwwards.com/mobile-excellence-guidelines.pdf) for mobile navigation, visible primary actions, predictable forms, compressed assets and native browser behavior; use its [mobile performance guidance](https://www.awwwards.com/brainfood-mobile-performance-vol3.pdf) for purposeful informative imagery. Build an original component system rather than copying designs.

- Define sitemap, type scale, spacing, responsive tokens and light/dark/system themes where helpful. Ensure semantic headings, landmarks, form labels, visible focus, touch and keyboard navigation, accessible modals, error/empty/loading states and WCAG 2.2 AA. Review via axe and manual screen-reader/keyboard/zoom checks.
- Use motion only to communicate context. CSS and GSAP where useful; lazy-load Three.js for genuine interactive visualization or useful product examination, with static alternative. Lenis is optional on appropriate editorial pages; maintain native scrolling and reduced-motion support. Keep checkout, forms and admin workflows direct.
- Target LCP ≤ 2.5s, INP ≤ 200ms and CLS ≤ 0.1 on measured devices. Optimize responsive WebP/AVIF images, responsive srcset, lazy-loading, critical CSS, fonts, caching and asset budgets. Negotiate gzip/Brotli; compare cold and warm loads.
- Provide public server-rendered semantic HTML with unique titles, descriptions, canonical, social metadata, sitemap and robots, clean stable slugs/redirects and breadcrumbs. Validate JSON-LD (LocalBusiness, Service, BreadcrumbList) against visible content. Prevent indexing of private/admin/checkout pages using access controls plus applicable noindex directives. Return genuine 404/403/500 codes with accessible error pages.
- Scope page, object and HTTP caches to authorization and content; invalidate after content or stock writes. Avoid caching personal, admin or payment responses. Use ETag/Last-Modified and immutable fingerprinted assets where applicable. Test invalidation, cache leakage, stale responses and proxy variation.
- Network states: Show public services and previously viewed slots as stale; require live verification for reservation or payment. Detect failed requests and reconnect, explain what remains possible, show a retry and accessible offline page. Avoid replaying non-idempotent mutations. Service worker must exclude private, sensitive and payment responses.
- Generate public-only llms.txt and llms-full.txt from actual documentation at release. Provide real logo and consistent 2x2 or 3x3 screenshot grid with alt text and accurate summaries in README and wiki during M10.

## References

- [Awwwards mobile excellence guidelines](https://www.awwwards.com/mobile-excellence-guidelines.pdf)
- [Awwwards mobile performance](https://www.awwwards.com/brainfood-mobile-performance-vol3.pdf)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Web Vitals](https://web.dev/articles/vitals)
- [WordPress accessibility handbook](https://developer.wordpress.org/themes/functionality/accessibility/)
