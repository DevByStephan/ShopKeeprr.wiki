# SEO and accessibility

A store that search engines cannot understand and people cannot use is hard to buy from. The good news is that most improvements are plain work: clear titles, fast pages, meaningful links and a checkout that works with a keyboard.

## SEO basics

- Write a unique, descriptive title and meta description for important products and categories.
- Use a stable, readable slug. Do not change it without a redirect.
- Keep one canonical URL per product; avoid duplicate category/product paths.
- Use meaningful headings (`h1`, `h2`) instead of styling plain text to look like a heading.
- Write alt text for product images.
- Link products to their category and related products where it helps the shopper.
- Keep the sitemap and robots rules correct for the live domain.
- Remove `noindex` from production; keep it on staging.
- Use HTTPS and a fast, mobile-friendly storefront.

Do not stuff keywords into every field. Write for a customer who is deciding whether to buy.

## Product pages

A good product page answers:

- What is it?
- What does it cost?
- Is it in stock?
- What are the options?
- When will it ship?
- What does it look like?
- What happens if I need to return it?

Include shipping, returns and tax information or a clear link. A price without delivery context creates support tickets.

## Structured data

Where the storefront provides structured data, keep it accurate: product name, price, availability, currency and reviews only if they are genuine. False review markup can lead to manual actions. Do not add markup for content that is not visible on the page.

## Accessibility

Accessibility is not a separate “mode”; it is how the store works for people using keyboards, screen readers, zoom, voice control or reduced motion.

Check:

- **Keyboard:** every link, button, quantity control and checkout field can be reached and operated.
- **Focus:** a visible focus ring; no focus traps.
- **Contrast:** text and interactive states meet WCAG AA contrast.
- **Forms:** labels are associated with inputs; errors explain how to fix the problem.
- **Images:** meaningful alt text; decorative images have empty alt.
- **Motion:** carousels and countdowns respect reduced motion.
- **Zoom:** layout works at 200% without losing content.
- **Touch targets:** big enough on mobile.
- **Language:** set the page language where possible.
- **Headings:** a logical outline, not a wall of styled divs.

Test with a keyboard and at least one screen reader on the flows that matter: home, product, cart, checkout, account, password reset.

## Performance and SEO

Core Web Vitals are influenced by image size, render-blocking assets and server response. Compress images, avoid huge hero videos, cache static assets and keep the database responsive. See [Hosting and performance](Hosting-and-Performance).

## Internationalization

The 2.0 languages are UI translations, not automatic translation of your product content. If you serve multiple languages, write product and policy content in each language or clearly mark the default. Do not machine-translate legal text and publish it without review.

## Accessibility and SEO checklist

- [ ] Unique titles and descriptions on key pages.
- [ ] Stable slugs and redirects for changed URLs.
- [ ] One clear `h1` per page.
- [ ] Alt text written for product images.
- [ ] Keyboard checkout tested.
- [ ] Focus states visible.
- [ ] Form errors announced and explained.
- [ ] Reduced-motion preference respected.
- [ ] Contrast checked.
- [ ] Staging `noindex`; production indexable.
- [ ] Sitemap/robots correct.
- [ ] Mobile and 200% zoom tested.
- [ ] Page speed measured before adding scripts.

Accessibility is a continuing practice, not a one-time audit. If a customer tells you something is unusable, believe them and test the exact path.
