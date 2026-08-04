# Outside In International Limited
## Website redesign report and design system

This document explains the redesigned site delivered alongside it. Every page was rebuilt on a shared premium design system. All existing content, services, company information and navigation were preserved. Wording was tightened only where it helped clarity. The proposal was the source of truth throughout.

Files delivered:

```
index.html      about.html      services.html
process.html    contact.html
css/style.css   js/main.js
```

Drop these into your existing project so they sit next to your current `images/` folder. The pages reference `images/logo.jpg`, `images/hero-lagos.jpg`, `images/about.jpg`, `images/visa.jpg`, `images/permit.jpg` and `images/business.jpg`, the same filenames you already use, so your current assets keep working. Replace them with the photography described later for the full effect.

---

## 1. Design direction

The concept is the company name itself: movement from outside, in. Immigration is crossing a threshold into a new place, so the design leans on that idea through a deep forest authority green, a heritage gold accent used sparingly, and an editorial serif for statements. The result sits closer to the advisory firms you named (Fragomen, Henley, EY) than to a generic template.

One signature carries the personality: large serif headlines with a single gold-emphasised word, set against deep forest bands. Everything else stays quiet and disciplined so that one move lands.

### Colour palette

Your two brand colours are kept and extended into a working system.

| Token | Hex | Use |
|---|---|---|
| Green | `#1F7A3F` | Primary brand, links, icons, ticks |
| Green dark | `#155C2E` | Hover states, gradients |
| Forest | `#0E3D24` | Authority bands, hero overlay, footer |
| Forest deep | `#0A2E1B` | Gradient base, deepest sections |
| Gold | `#F4B400` | Primary call to action, accents, emphasis |
| Gold deep | `#D19A00` | Gold text on light, hover |
| Champagne | `#FBEFC9` | Soft tints where a warm fill is needed |
| Ink | `#16211B` | Headings and strong text |
| Body | `#3D4842` | Paragraph text |
| Muted | `#657069` | Secondary text, labels |
| Line | `#E5E9E4` | Borders and dividers |
| Background | `#FBFBF9` | Page base |
| Background alt | `#F2F5F0` | Alternating sections |

All of these live as CSS variables at the top of `style.css`, so a global change is a one line edit.

### Typography

Three roles, each with a clear job:

- Display: Fraunces, an editorial serif, for hero and section headlines. This is the new premium note. It pairs with your brand fonts rather than replacing them.
- Structure: Poppins, for eyebrows, labels, navigation, buttons, card titles and small headings. This keeps your existing brand voice present.
- Body: Open Sans, for all reading text.

Type sizes are fluid. They scale with the viewport using `clamp()`, so headings shrink gracefully on phones without a stack of breakpoints. The scale runs from a hero size of roughly 2.5rem to 4.5rem down to 15px labels.

### Spacing and layout

A single container width of 1200px and a fluid gutter keep the site aligned. Section padding is fluid too, so vertical rhythm tightens on small screens. Cards use a 16px radius, soft shadows, and a small lift on hover.

---

## 2. Component library

These are the reusable pieces in `style.css`. Reuse the class names to extend any page.

- Header and off canvas navigation, with a scroll shadow and a highlighted Book Consultation button.
- Buttons: `.btn` gold primary, `.btn-green`, `.btn-outline`, `.btn-ghost-light` for dark backgrounds, and `.btn-lg`.
- Eyebrow label with a short gold rule, used above every section heading.
- Hero with a layered forest gradient over a photo, plus an overlapping white stat strip.
- Page hero for interior pages, with breadcrumb.
- Media service cards with image, category tag, and an arrow link.
- Feature list with icon ticks.
- Mission and vision cards, and the OUTSIDE IN values grid.
- Industries grid with gradient icon tiles.
- Vertical process timeline with responsibility columns.
- Testimonial cards.
- Trust strip of sector chips.
- FAQ accordion.
- Forest call to action band.
- Contact cards, phone and WhatsApp buttons, business hours, map embed, and a two column form.
- Footer with brand, links, contact and social icons, plus a floating WhatsApp button.

---

## 3. Motion and interaction

Handled in `js/main.js`, written in plain JavaScript with no dependencies:

- Scroll reveal using IntersectionObserver. Elements marked `data-reveal` fade and rise into view once. Use `data-reveal="left"` or `"right"` for horizontal entrances, and `data-reveal-delay="1..4"` to stagger.
- Animated counters. Any element with `data-count` counts up when it scrolls into view, with an optional `data-suffix`.
- Off canvas mobile navigation with a dimmed backdrop, close on link click, on backdrop tap, on Escape, and on resize past the breakpoint.
- Header shadow on scroll.
- Services and FAQ accordions.
- Smooth in page scrolling with an offset for the sticky header.
- Footer year set automatically.

Reduced motion is respected everywhere. If a visitor has that system preference on, reveals show instantly, counters jump to their value, and smooth scroll falls back to instant. Content is never hidden when JavaScript is off, because the hide state only applies once a `js` class is present on the page.

---

## 4. Page by page

### Home
Rebuilt into a full landing page: hero with dual call to action, an overlapping stat strip, a company overview with an image and floating badge, the three core services as media cards, the five reasons to choose you, an industries grid, a process preview on a forest band, testimonials, a sector trust strip, an FAQ, and a closing call to action. All original copy is intact. The three core services and the five feature points are word for word from your current site.

### About
Kept your mission, vision, the full OUTSIDE IN values, and the client list exactly. Added a company story section, an approach section, a milestone timeline, and an achievements band. The values now sit in a cleaner grid, and the mission and vision cards carry small icons.

### Services
All eleven services are preserved with their full scope and value bullets, still grouped under Immigration and Compliance, Business and Investor Services, and Relocation and Lifestyle. The accordion behaviour is unchanged, so your existing Learn More interaction still works. Added a category quick nav at the top and a process preview and call to action at the end.

### Process
Converted the four steps into a vertical timeline. Each step keeps its original description and now also shows what you handle, what the client provides, and an indicative timing chip. A process FAQ and a call to action close the page. The timing figures are guidance placeholders; adjust them to your real ranges.

### Contact
Split into two columns. The left holds a call button, a WhatsApp button, an address and email card, and business hours. The right holds an improved enquiry form with a service selector. Below sit a Google Map embed, a short FAQ, and an emergency call to action. All contact details are unchanged. The form still posts to `#`; wire it to your handler or a service like Formspree.

---

## 5. Image and graphics direction

Replace the current placeholders with commissioned or licensed photography. Keep a consistent treatment across the set: a slight cool green shadow tone, warm highlights, and enough darkness in the lower area of hero images for white text to sit cleanly. Aim for real people and real settings over stock cliches.

**Home hero** (`images/hero-lagos.jpg`)
Purpose: establish credibility and place in the first three seconds. Content: a wide, slightly elevated view of the Lagos skyline or Victoria Island at golden hour, or an arrivals scene at Murtala Muhammed International with a professional greeter. Placement: full bleed behind the headline. Size: 1920 by 1080 minimum, keep the lower third calm for the forest overlay. Mood: aspirational, calm, established. Grading: deep greens in shadow, warm gold highlights.

**Home overview and About story** (`images/about.jpg`)
Purpose: show the human side of the advisory work. Content: an immigration specialist across a table from two international executives reviewing documents, natural light, real office. Not a generic handshake. Placement: right column beside the story text, with the floating badge over the lower left. Size: 900 by 700. Mood: attentive, professional. Grading: neutral to warm.

**Core service cards** (`images/visa.jpg`, `images/permit.jpg`, `images/business.jpg`)
Purpose: make each service tangible. Content: for visas, a passport open to a Nigerian entry visa with a boarding pass. For permits, a close crop of official permit documents and a stamp. For business, a small foreign owned team setting up an office in Lagos. Placement: top of each card at 210px tall. Size: 700 by 500. Mood: precise, orderly. Grading: consistent across the three so the row reads as a set.

**Interior page heroes**
These use a forest gradient rather than photos, so no new images are needed. If you prefer photography, add a faint background image behind the same overlay.

**Logo**
Provide a transparent PNG or SVG version of the logo. The footer expects a version that can be shown in white; the current code inverts the JPG, which works but an SVG would be sharper.

**Open Graph image** (`images/og-cover.jpg`)
Purpose: the preview when the site is shared on WhatsApp, LinkedIn or X. Content: the logo and a short line on the forest gradient. Size: 1200 by 630.

Suggested icon style: single weight line icons at about 1.7px stroke, rounded joins, in brand green. The site already uses this style for the feature ticks, industries and contact icons, so any additions should match it.

---

## 6. SEO

Applied across every page:

- Descriptive, unique titles and meta descriptions.
- Canonical links. Update the domain if it is not `outsideinintl.com`.
- Open Graph and Twitter card tags for clean link previews.
- JSON-LD ProfessionalService schema on the home and contact pages, with address, phone and email.
- One `h1` per page, then a logical heading order.
- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`, with `aria-label` where a section needs naming.
- Descriptive `alt` text on content images.
- Internal links between home, services, process and contact.

Still to do on your side:

- Confirm the live domain and update every canonical, Open Graph and schema URL.
- Add a `sitemap.xml` and a `robots.txt`.
- Create and reference the Open Graph image.
- Register the site with Google Search Console.

---

## 7. Performance

Built in:

- `preconnect` to the font hosts and a single combined font request.
- `loading="lazy"` on below the fold images.
- No JavaScript frameworks or libraries. One small script, deferred at the end of the body.
- CSS variables and a single stylesheet, no render blocking third party CSS.

Still to do:

- Export images as WebP with JPG fallbacks and compress them. Photography is the largest weight on the page.
- Add explicit `width` and `height` attributes to images once final assets are set, to remove layout shift.
- Serve over HTTPS with gzip or brotli and a sensible cache policy.
- Self host the fonts if you want to remove the third party request entirely.

---

## 8. Accessibility

Built in:

- Skip to content link on every page.
- Visible keyboard focus outlines in gold.
- `aria-expanded` and `aria-controls` on the mobile toggle, service accordions and FAQ.
- `aria-current="page"` on the active navigation link.
- Reduced motion honoured throughout.
- Colour choices aimed at WCAG AA. The gold button uses dark text, and body text sits on light backgrounds.

Still to do on your side:

- Check contrast once real photography is in place, especially any text over images.
- Run a screen reader pass on the contact form after wiring it up, and add inline error messages.
- Confirm the map embed has a text alternative nearby, which it does through the address card.

---

## 9. Content placeholders to replace before launch

These are clearly marked in the pages. None are presented as fact.

- Home and About statistics: 500+ applications, 98% on time, and similar. Replace with your verified figures or remove the counters.
- Testimonials on the home page: three illustrative quotes with a visible note. Replace with approved client quotes, or remove the section until you have them.
- Trust strip: sector chips stand in for client logos. Swap for real logos once you have permission.
- About milestones: four generic stages. Replace with real dates and events.
- Process timings: indicative ranges. Set to your true turnaround.
- Social links in the footer point to `#`. Add your real profiles.

---

## 10. Implementation roadmap

1. Place the delivered files in the project next to your `images/` folder and preview all five pages.
2. Swap in real photography using the filenames above, following the image direction.
3. Provide an SVG logo and generate the Open Graph image.
4. Replace every placeholder listed in section 9 with real content.
5. Wire the contact form to your mail handler and test a submission.
6. Confirm the live domain and update canonical, Open Graph and schema URLs.
7. Compress and convert images, then add width and height attributes.
8. Add `sitemap.xml` and `robots.txt`, then submit to Search Console.
9. Final pass: contrast check over photos, keyboard and screen reader test, and a mobile check on a real device.
