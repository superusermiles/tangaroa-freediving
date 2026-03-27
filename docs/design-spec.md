# Tangaroa Freediving — Design Spec

## Creative Direction
Tangaroa Freediving should feel like the moment just before a dive: heart rate lowered, breath controlled, attention sharpened. The visual language is restrained, atmospheric, and deeply water-led. Nothing should feel loud, sporty, or over-designed. The site needs to signal earned expertise, safety-first discipline, and a deep respect for the lake and ocean environment.

## Color Palette
```css
--primary: #1B2A4A;     /* deep navy / primary brand field, header, dark sections */
--secondary: #2A7B88;   /* ocean teal / supporting panels, cards, dividers */
--accent: #40C4AA;      /* bright aqua / CTAs, focus states, booking highlights */
--background: #F5F5F0;  /* foam white / main page background */
--text: #3A3A3A;        /* volcanic charcoal / primary text */
--muted: #D4B896;       /* warm sand / subtle highlights, badges, separators */
```

### Palette Use Notes
- Use **deep navy** as the emotional anchor. It carries the underwater mood.
- Use **foam white** generously for breathing room and readability.
- Use **ocean teal** for layered surfaces and information sections.
- Use **bright aqua** sparingly so primary buttons feel precise and high-value.
- Use **warm sand** to soften the palette and reference pumice shorelines, rope, skin, and natural equipment materials.

## Typography
- **Heading font:** Oswald 500/600
- **Body font:** Cormorant Garamond 400/500/600

### Font Personality
Oswald gives the brand a compressed, upright confidence that feels disciplined rather than flashy. Cormorant Garamond adds breath, texture, and a grounded editorial quality that keeps the experience from feeling corporate or technical.

### Font Scale
- **h1:** 64px / 1.0 / 600
- **h2:** 44px / 1.05 / 600
- **h3:** 32px / 1.1 / 500
- **h4:** 24px / 1.2 / 500
- **body-lg:** 22px / 1.5 / 500
- **body:** 19px / 1.65 / 400
- **small:** 16px / 1.5 / 500
- **caption:** 13px / 1.4 / 500 / letter-spacing 0.08em

### Mobile Font Scale
- **h1:** 42px
- **h2:** 34px
- **h3:** 26px
- **h4:** 21px
- **body-lg:** 20px
- **body:** 18px
- **small:** 15px
- **caption:** 12px

## Spacing & Tokens
### Border Radius
- **--radius-sm:** 6px
- **--radius-md:** 12px
- **--radius-lg:** 20px
- **--radius-xl:** 32px
- **--radius-pill:** 999px

### Shadow System
- **shadow-soft:** `0 10px 30px rgba(27, 42, 74, 0.08)`
- **shadow-medium:** `0 18px 50px rgba(27, 42, 74, 0.14)`
- **shadow-hard:** `0 24px 80px rgba(10, 16, 28, 0.24)`

### Section Padding Rhythm
- **Desktop sections:** `py-20 md:py-28`
- **Large hero:** `pt-32 pb-24 md:pt-40 md:pb-32`
- **Compact bands:** `py-12 md:py-16`
- **Container width:** `max-w-6xl`

## Layout Architecture
### Hero Style
Full-bleed underwater hero with a dark navy gradient wash over photography. Copy sits left-of-center in a narrow text column, with a floating course-stat card overlapping the bottom edge. This creates a sense of descent and measured confidence.

### Navigation
Transparent overlay navigation over the hero. It solidifies into deep navy with slight blur on scroll. Desktop uses spaced wordmark left and pill-outline links right. Mobile collapses to a slide-down panel with generous touch targets.

### Section Rhythm
The site alternates between foam-white editorial sections and dark, image-rich bands. Layouts use split grids, staggered card rows, and occasional offset images to avoid template repetition. The rhythm should feel like breath cycles: compression, release, stillness, movement.

### Footer
Dark contrasting footer band in deep navy with centered logo, quick links, contact details, and a concise closing line.

### Overall Density
Airy but not sparse. There is deliberate breathing room, though information remains practical and booking-focused. White space should feel intentional, like pause and control.

## Page-by-Page Layout

## Home
### Section Order
Hero → Offerings cards → Why train here → Testimonials → Newsletter signup → Footer

### Hero
- Two-column composition inside a full-bleed image section.
- Left column: eyebrow, H1, supporting paragraph, primary and secondary CTA.
- Right/lower overlap: compact stat card with lines like “Lake Taupō training”, “Pool + open water”, “Safety-first instruction”.
- Mobile: text becomes a single stacked column; stat card drops below CTAs.
- **Image:** https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1600&h=1100&fit=crop

### Offerings Cards
- Three equal cards in a row: Intro Freediving, Ocean Safety & Rescue, Spearfishing Breath & Technique.
- Each card has title, short summary, duration marker, and CTA.
- Mobile: vertical stack with full-width buttons.
- **Images:**
  - https://images.unsplash.com/photo-1524704654690-b56c05c78a00?w=900&h=1100&fit=crop
  - https://images.unsplash.com/photo-1551244072-5d12893278ab?w=900&h=1100&fit=crop
  - https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=900&h=1100&fit=crop

### Why Train Here
- Split asymmetric layout: image left 5 columns, text right 7 columns.
- Includes three principles: controlled technique, local conditions, safety under pressure.
- Mobile: image first, then stacked text blocks.
- **Image:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1200&h=900&fit=crop

### Testimonials
- Dark band with three quote cards in a staggered grid.
- Quotes emphasize calm instruction and confidence in open water.
- Mobile: horizontal stack becomes vertical list.
- Background uses subtle water-surface texture.
- **Image accent:** https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200&h=800&fit=crop

### Newsletter Signup
- Centered, narrow CTA block with sand-toned divider line.
- Includes one field for email and a short promise around seasonal course dates and conditions updates.
- Mobile remains centered.
- **Image support:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=700&fit=crop

## Courses
### Section Order
Page intro hero → Course grid → Training scenarios gallery → FAQ → Booking CTA

### Intro Hero
- Interior page hero with 60/40 split: text left, lake-surface image right.
- Includes sentence framing the pathway from first breath-hold skills to safety and performance refinement.
- Mobile stacks vertically.
- **Image:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1200&h=1000&fit=crop

### Course Grid
- Three large stacked cards with details: who it’s for, duration, outcomes, included gear/support.
- Card interiors use two-column layout on desktop and single-column on mobile.
- Each includes a small badge row.
- **Images:**
  - https://images.unsplash.com/photo-1524704654690-b56c05c78a00?w=1200&h=900&fit=crop
  - https://images.unsplash.com/photo-1551244072-5d12893278ab?w=1200&h=900&fit=crop
  - https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1200&h=900&fit=crop

### Training Scenarios Gallery
- Bento-style gallery: one large image, two medium, two small.
- Captions describe equalisation practice, buddy procedures, finning mechanics, recovery breathing, and surface awareness.
- Mobile converts to single-column image stack.
- **Images:**
  - https://images.unsplash.com/photo-1551244072-5d12893278ab?w=1000&h=800&fit=crop
  - https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=1000&h=800&fit=crop
  - https://images.unsplash.com/photo-1540206395-68808572332f?w=1000&h=800&fit=crop

### FAQ
- Accordion list on foam background.
- Questions cover swimming ability, first-timer suitability, equipment, weather conditions, and lake temperature.
- Mobile preserves full-width accordions.

### Booking CTA
- Dark navy band with short copy and button to Contact.
- Optional supporting small print for private group requests.

## About
### Section Order
Intro hero → Instructor story → Safety philosophy → Location and conditions → Certifications/affiliations → Footer

### Intro Hero
- Editorial two-column layout with portrait-style water image on one side and text on the other.
- Includes statement about training people to enter the water with skill, composure, and respect.
- Mobile stacks image beneath intro copy.
- **Image:** https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=1200&h=1000&fit=crop

### Instructor Story
- Left text column with timeline markers; right tall image.
- Mentions local knowledge, long-term water practice, and teaching philosophy.
- Mobile: timeline becomes simple stacked paragraphs.
- **Image:** https://images.unsplash.com/photo-1540206395-68808572332f?w=900&h=1200&fit=crop

### Safety Philosophy
- Three-column principles grid over deep navy background.
- Principles: stillness before performance, process over ego, rescue competence matters.
- Mobile: single-column stack with icons.
- **Image accent:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=800&fit=crop

### Location and Conditions
- Split layout with text, practical bullets, and wide panoramic image.
- References Tūrangi, Lake Taupō access, and changing conditions.
- Mobile places image below copy.
- **Image:** https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1400&h=900&fit=crop

### Certifications / Affiliations
- Clean logo-row style section with short explanatory text.
- Use muted sand separators and understated icons instead of loud badges.

## Contact
### Section Order
Intro hero → Contact details + form → Map/hours strip → Final CTA/footer

### Intro Hero
- Compact dark hero with headline and short booking paragraph.
- Includes phone and email inline for fast action.
- **Image:** https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1400&h=800&fit=crop

### Contact Details + Form
- Two-column layout.
- Left: phone, email, location, expected reply time, best fit enquiries.
- Right: card-style form with fields for name, email, phone, course interest, experience level, preferred dates, message.
- Mobile: contact details above form.
- **Image support:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1000&h=1200&fit=crop

### Map / Hours Strip
- Horizontal section with placeholder map card on left and opening hours / training availability on right.
- Mobile stacks map above hours.
- **Image accent:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=700&fit=crop

## Logo Design
### Concept
Abstract mark plus wordmark. The icon combines a downward diver silhouette with a matau/fish-hook sweep in one continuous line. It should feel balanced, sacred, and controlled rather than decorative.

### SVG Code
```svg
<svg width="220" height="64" viewBox="0 0 220 64" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Tangaroa Freediving logo">
  <path d="M30 10C20 10 12 18 12 28C12 39 20 48 31 48C38 48 44 44 47 38C41 40 34 37 32 31C29 23 36 17 42 20C41 15 37 10 30 10Z" stroke="#1B2A4A" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M31 16C30 24 31 31 35 39" stroke="#1B2A4A" stroke-width="3" stroke-linecap="round"/>
  <circle cx="30" cy="14" r="2.5" fill="#40C4AA"/>
  <text x="64" y="29" fill="#1B2A4A" font-family="Oswald, Arial, sans-serif" font-size="24" font-weight="600" letter-spacing="1.2">TANGAROA</text>
  <text x="64" y="49" fill="#2A7B88" font-family="Cormorant Garamond, Georgia, serif" font-size="18" font-weight="500" letter-spacing="1.8">FREEDIVING</text>
</svg>
```

### Color Variants
- **Primary:** navy icon and wordmark with aqua eye detail on light background.
- **Reversed:** foam white linework and text on deep navy background, eye detail in bright aqua.
- **Monochrome:** full single-color navy or white.

### Usage
- **Minimum size:** 32px tall for icon-only, 120px wide for full lockup.
- **Clear space:** minimum clear space equals the diver head circle diameter on all sides.
- Avoid placing the logo over busy photography without a dark overlay.

## Favicon Design
### Concept
Use the matau/diver mark alone. Remove wordmark. Keep the hook arc and diver line readable at tiny sizes.

### SVG Code
```svg
<svg width="64" height="64" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect width="64" height="64" rx="14" fill="none"/>
  <path d="M31 10C21 10 13 18 13 28C13 39 21 48 32 48C39 48 45 44 48 38C42 40 35 37 33 31C30 23 37 17 43 20C42 15 38 10 31 10Z" stroke="#1B2A4A" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M32 16C31 24 32 31 36 39" stroke="#40C4AA" stroke-width="4" stroke-linecap="round"/>
  <circle cx="31" cy="14" r="3" fill="#40C4AA"/>
</svg>
```

### Colors
Brand primary navy with aqua diver detail on transparent background.

## Image Plan
All images should lean moody, cool-toned, and cinematic. Prioritize cohesive blue-green grading, low-angle water shots, and quiet human moments rather than loud action imagery.

### Home
- **Hero:** https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1600&h=1100&fit=crop  
  Alt: Freediver suspended underwater in deep blue light.  
  Mood: Quiet, weightless, controlled.
- **Offerings 1:** https://images.unsplash.com/photo-1524704654690-b56c05c78a00?w=900&h=1100&fit=crop  
  Alt: Diver underwater near the surface with soft natural light.  
  Mood: Introductory, open, exploratory.
- **Offerings 2:** https://images.unsplash.com/photo-1551244072-5d12893278ab?w=900&h=1100&fit=crop  
  Alt: Swimmer underwater in a pool during breath or form practice.  
  Mood: Technical, focused, training-led.
- **Offerings 3:** https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=900&h=1100&fit=crop  
  Alt: Low sun over open water with textured surface.  
  Mood: Open-water readiness.
- **Why train here:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1200&h=900&fit=crop  
  Alt: Dawn light over rippling water and distant shoreline.  
  Mood: Local, elemental, calm.
- **Testimonials accent:** https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200&h=800&fit=crop  
  Alt: Water surface at dusk with reflective texture.  
  Mood: Atmospheric, contemplative.
- **Newsletter:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=700&fit=crop  
  Alt: Pale dawn sky reflected on still water.  
  Mood: Gentle, spacious.

### Courses
- **Hero:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1200&h=1000&fit=crop  
  Alt: Wide lake water at sunrise with moody sky.  
  Mood: Place-based and restrained.
- **Course card:** https://images.unsplash.com/photo-1524704654690-b56c05c78a00?w=1200&h=900&fit=crop  
  Alt: Freediver underwater in clear blue water.  
  Mood: Capability and flow.
- **Course card:** https://images.unsplash.com/photo-1551244072-5d12893278ab?w=1200&h=900&fit=crop  
  Alt: Pool swimmer in underwater training environment.  
  Mood: Controlled practice.
- **Course card:** https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1200&h=900&fit=crop  
  Alt: Deep-water freediver descending calmly.  
  Mood: Focus and confidence.
- **Gallery:** https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=1000&h=800&fit=crop  
  Alt: Person emerging from water in low light.  
  Mood: Recovery and composure.
- **Gallery:** https://images.unsplash.com/photo-1540206395-68808572332f?w=1000&h=800&fit=crop  
  Alt: Water athlete preparing near the shoreline.  
  Mood: Preparation and ritual.

### About
- **Intro:** https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=1200&h=1000&fit=crop  
  Alt: Swimmer at water level in soft natural light.  
  Mood: Human and grounded.
- **Instructor story:** https://images.unsplash.com/photo-1540206395-68808572332f?w=900&h=1200&fit=crop  
  Alt: Person preparing gear near water at dawn.  
  Mood: Experience and ritual.
- **Safety philosophy accent:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=800&fit=crop  
  Alt: Calm reflective water under early light.  
  Mood: Stillness and clarity.
- **Location:** https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1400&h=900&fit=crop  
  Alt: Expansive water surface with warm horizon light.  
  Mood: Exposure, distance, conditions.

### Contact
- **Hero:** https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1400&h=800&fit=crop  
  Alt: Dark water surface with evening reflections.  
  Mood: Quiet invitation.
- **Form support:** https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1000&h=1200&fit=crop  
  Alt: Morning water surface with subtle shoreline in distance.  
  Mood: Clean and place-led.
- **Map/hours accent:** https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=700&fit=crop  
  Alt: Still lake at first light.  
  Mood: Calm and dependable.

## Interaction & Motion
- Buttons shift from aqua to slightly deeper teal on hover with a 150ms ease and a 2px upward lift.
- Outline buttons invert to deep navy fill on hover.
- Navigation links use a subtle sand underline reveal.
- Cards gain shadow-medium and a 6px upward translate on hover.
- Scroll reveals should be soft fade-and-rise only, with stagger under 120ms between items.
- No aggressive parallax. Any image movement should be minimal and smooth.
- Newsletter and enquiry form fields glow with aqua focus ring.
- Page transitions should be quick opacity fades, under 200ms.
- Loading states use muted skeleton blocks with gentle shimmer, not spinners.
- Micro-interaction: testimonial cards can slightly tilt or deepen shadow on hover on desktop only.
