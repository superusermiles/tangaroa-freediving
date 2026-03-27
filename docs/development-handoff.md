# Tangaroa Freediving — Development Handoff

## Tech Setup
### Google Fonts
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&family=Oswald:wght@500;600&display=swap" rel="stylesheet">
```

### Tailwind Config Tokens
```ts
colors: {
  primary: '#1B2A4A',
  secondary: '#2A7B88',
  accent: '#40C4AA',
  background: '#F5F5F0',
  text: '#3A3A3A',
  muted: '#D4B896',
},
fontFamily: {
  heading: ['Oswald', 'Arial', 'sans-serif'],
  body: ['Cormorant Garamond', 'Georgia', 'serif'],
},
borderRadius: {
  sm: '6px',
  md: '12px',
  lg: '20px',
  xl: '32px',
  pill: '999px',
},
boxShadow: {
  soft: '0 10px 30px rgba(27, 42, 74, 0.08)',
  medium: '0 18px 50px rgba(27, 42, 74, 0.14)',
  hard: '0 24px 80px rgba(10, 16, 28, 0.24)',
},
maxWidth: {
  content: '72rem',
},
```

### Recommended Packages
- `clsx`
- `lucide-react`
- `framer-motion` for restrained fade/slide reveals

## Component Breakdown
### 1. `SiteHeader`
- **Purpose:** Global navigation over hero and interior pages.
- **Props:** `transparent?: boolean`
- **Layout:** Left logo, center/right nav links, primary CTA button.
- **Responsive:** Desktop horizontal nav. Mobile collapses to menu button with slide-down panel.

### 2. `HeroUnderwater`
- **Purpose:** Homepage hero.
- **Props:** `eyebrow`, `title`, `body`, `primaryCta`, `secondaryCta`, `image`, `stats`
- **Layout:** Full-bleed image background with left text column and overlapping stat card.
- **Responsive:** Stat card drops below copy on mobile.

### 3. `SectionIntro`
- **Purpose:** Reusable intro block for internal sections.
- **Props:** `eyebrow`, `title`, `body`, `align?`
- **Layout:** Narrow editorial text block.
- **Responsive:** Always full width on mobile.

### 4. `OfferingCard`
- **Purpose:** Highlight homepage offerings.
- **Props:** `title`, `summary`, `duration`, `href`, `image`, `alt`
- **Layout:** Image top, content middle, CTA bottom.
- **Responsive:** Stack in one column on mobile.

### 5. `PrincipleList`
- **Purpose:** Explain training differentiators.
- **Props:** `items: {title, body}[]`
- **Layout:** Text block with three principle rows.
- **Responsive:** Single column.

### 6. `TestimonialCard`
- **Purpose:** Social proof.
- **Props:** `quote`, `name`, `context`
- **Layout:** Dark quote cards with serif quote and small attribution.
- **Responsive:** Vertical stack on mobile.

### 7. `NewsletterSignup`
- **Purpose:** Email capture.
- **Props:** none or `onSubmit`
- **Layout:** Heading, body, single email field, button.
- **Responsive:** Vertical form on mobile.

### 8. `InteriorHeroSplit`
- **Purpose:** Courses and About page hero.
- **Props:** `title`, `body`, `image`, `alt`, `eyebrow`
- **Layout:** 60/40 split with text and image.
- **Responsive:** Stacked with text first.

### 9. `CourseDetailCard`
- **Purpose:** Full course breakdown.
- **Props:** `title`, `subtitle`, `forWhom`, `duration`, `outcomes[]`, `includes[]`, `image`, `alt`
- **Layout:** Two-column card with image and content.
- **Responsive:** Single-column card.

### 10. `ScenarioGallery`
- **Purpose:** Image-led explanation of training contexts.
- **Props:** `items: {image, alt, caption}[]`
- **Layout:** Bento grid.
- **Responsive:** Single-column image stack.

### 11. `FaqAccordion`
- **Purpose:** Courses page FAQ.
- **Props:** `items: {question, answer}[]`
- **Layout:** Vertical accordion.
- **Responsive:** Same on mobile.

### 12. `TimelineStory`
- **Purpose:** Instructor story content.
- **Props:** `items: {year?, title, body}[]`
- **Layout:** Left timeline text.
- **Responsive:** Remove decorative line and stack.

### 13. `PhilosophyGrid`
- **Purpose:** Safety philosophy on About.
- **Props:** `items: {title, body, icon}[]`
- **Layout:** Three columns on dark background.
- **Responsive:** Single-column stack.

### 14. `AffiliationsStrip`
- **Purpose:** Certifications/affiliations area.
- **Props:** `items: {name, note}[]`
- **Layout:** Clean logo or badge placeholders with explanatory copy.
- **Responsive:** 2-column then 1-column.

### 15. `ContactInfoPanel`
- **Purpose:** Key contact details.
- **Props:** `phone`, `email`, `location`, `hours[]`, `replyTime`
- **Layout:** Stacked text blocks.
- **Responsive:** Appears above form on mobile.

### 16. `BookingEnquiryForm`
- **Purpose:** Main enquiry capture.
- **Props:** none or submit handler.
- **Layout:** Card with labeled fields and submit button.
- **Responsive:** Single-column fields across all sizes.

### 17. `MapPlaceholderCard`
- **Purpose:** Future embed placeholder.
- **Props:** `label`, `address`
- **Layout:** Stylized box with pin icon and note.
- **Responsive:** Full width.

### 18. `SiteFooter`
- **Purpose:** Footer navigation and contact summary.
- **Props:** none
- **Layout:** Centered logo, nav links, contact details, copyright.
- **Responsive:** Vertical stack.

## Page Routes
### `/`
- **Title:** Tangaroa Freediving | Breathe. Descend. Return.
- **Meta description:** Freediving and ocean safety training in Tūrangi on the shores of Lake Taupō. Calm, safety-first instruction for capable open-water people.
- **Sections:** Header, HeroUnderwater, Offerings cards, Why train here, Testimonials, NewsletterSignup, Footer.

### `/courses`
- **Title:** Courses | Tangaroa Freediving
- **Meta description:** Explore freediving, ocean safety, and technique courses designed for capable water people training in pool and open-water conditions.
- **Sections:** Header, InteriorHeroSplit, CourseDetailCards, ScenarioGallery, FaqAccordion, Booking CTA, Footer.

### `/about`
- **Title:** About | Tangaroa Freediving
- **Meta description:** Meet the instructor behind Tangaroa Freediving and learn the school’s philosophy around stillness, control, and respect for the water.
- **Sections:** Header, InteriorHeroSplit, TimelineStory, PhilosophyGrid, Location section, AffiliationsStrip, Footer.

### `/contact`
- **Title:** Contact | Tangaroa Freediving
- **Meta description:** Book a freediving or ocean safety course in Tūrangi. Send an enquiry, call, or email Tangaroa Freediving.
- **Sections:** Header, compact Contact hero, ContactInfoPanel + BookingEnquiryForm, MapPlaceholderCard + hours strip, Footer.

## Content

## Global Navigation
- **Logo text:** Tangaroa Freediving
- **Links:** Home / Courses / About / Contact
- **Primary CTA:** Book an enquiry

## Home Page Copy
### Hero
- **Eyebrow:** Freediving & ocean safety school · Tūrangi, Lake Taupō
- **Heading:** Breathe deeper. Move calmer. Return with control.
- **Body:** Tangaroa Freediving teaches capable water people how to descend with skill, stay composed under pressure, and read changing conditions with respect. Training is grounded, safety-first, and built for the realities of open water.
- **Primary button:** View courses
- **Secondary button:** Meet the instructor
- **Stat card lines:**
  - Lake Taupō-based training
  - Pool + open-water sessions
  - Safety-first coaching

### Offerings Intro
- **Eyebrow:** What we teach
- **Heading:** Training for people who want more than a thrill.
- **Body:** Each course is designed to build calm capability: breath discipline, efficient technique, stronger rescue habits, and better decisions in the water.

### Offering Cards
1. **Title:** Intro to Freediving
   - **Summary:** A clear first step into breath-hold diving, equalisation, finning, buddy systems, and recovery breathing.
   - **Duration:** 1 day + optional follow-up session
   - **CTA:** Explore the course
2. **Title:** Ocean Safety & Rescue
   - **Summary:** Practical rescue awareness, buddy procedures, surface management, and composure when conditions shift.
   - **Duration:** Half day or private team format
   - **CTA:** Learn more
3. **Title:** Spearfishing Breath & Technique
   - **Summary:** Refine your bottom time, duck dives, efficiency, and safer habits for time spent below the surface.
   - **Duration:** Private coaching blocks
   - **CTA:** See details

### Why Train Here
- **Eyebrow:** Why Tangaroa
- **Heading:** Calm instruction. Real conditions. No ego.
- **Body intro:** The goal is not to collect a dramatic experience. The goal is to become measurably more capable in the water.
- **Principle 1 title:** Controlled technique
- **Principle 1 body:** Build efficient movement patterns that conserve oxygen and create confidence below the surface.
- **Principle 2 title:** Local knowledge
- **Principle 2 body:** Train with an instructor who understands inland conditions, visibility shifts, temperature, and access around the Taupō region.
- **Principle 3 title:** Safety under pressure
- **Principle 3 body:** Learn the procedures that matter when you are responsible for yourself and the person beside you.

### Testimonials
- **Eyebrow:** Student feedback
- **Heading:** Quiet confidence is what people remember.
- **Testimonial 1 quote:** “I came for better breath-hold technique and left with a completely different level of respect for process and safety.”
- **Testimonial 1 name:** Hana R.
- **Testimonial 1 context:** Open-water swimmer, Taupō
- **Testimonial 2 quote:** “The teaching style was calm, direct, and incredibly reassuring. Nothing felt rushed. Everything felt intentional.”
- **Testimonial 2 name:** Tom W.
- **Testimonial 2 context:** Spearfisher, Bay of Plenty
- **Testimonial 3 quote:** “I’ve done action-heavy courses before. This felt different—in a good way. More depth, more control, more useful skills.”
- **Testimonial 3 name:** Jess M.
- **Testimonial 3 context:** Trail runner and surfer, Wellington

### Newsletter
- **Eyebrow:** Seasonal updates
- **Heading:** Get course dates and water-condition notes.
- **Body:** Occasional emails with upcoming course blocks, private coaching availability, and seasonal training windows around Lake Taupō.
- **Field label:** Email address
- **Placeholder:** you@example.com
- **Button:** Join the list
- **Small print:** No noise. Just useful updates.

## Courses Page Copy
### Hero
- **Eyebrow:** Courses
- **Heading:** Structured training for stillness, technique, and safer decisions.
- **Body:** Whether you are starting from scratch or refining what you already do in the water, each Tangaroa course is built around calm repetition, useful correction, and safety that holds under pressure.

### Course 1
- **Title:** Intro to Freediving
- **Subtitle:** Foundations for first-time and early-stage divers
- **For whom label:** Best for
- **For whom text:** Confident swimmers, open-water curious beginners, and people wanting disciplined entry into breath-hold diving.
- **Duration label:** Format
- **Duration text:** 1 day with optional coached follow-up.
- **Outcomes heading:** You’ll work on
  - Breath-up basics and recovery breathing
  - Duck dives and streamlining
  - Equalisation principles
  - Buddy awareness and surface protocols
- **Includes heading:** Includes
  - Pre-course information pack
  - Pool or sheltered water skills session
  - Open-water progression where conditions suit
  - Debrief and next-step guidance
- **Button:** Enquire about this course

### Course 2
- **Title:** Ocean Safety & Rescue
- **Subtitle:** Practical safety for people who spend real time in open water
- **For whom text:** Spearfishers, open-water swimmers, surf and boat crew, and anyone wanting stronger rescue habits.
- **Duration text:** Half day group block or private format.
- **Outcomes heading:** You’ll work on
  - Buddy positioning and observation
  - Surface recovery support
  - Rescue sequencing
  - Reading fatigue, cold, and conditions
- **Includes heading:** Includes
  - Scenario-based drills
  - Equipment and setup discussion
  - Rescue sequence practice
  - Group or private debrief
- **Button:** Ask about availability

### Course 3
- **Title:** Spearfishing Breath & Technique
- **Subtitle:** Private coaching for efficiency and cleaner water time
- **For whom text:** Water-confident spearfishers wanting better economy, calmer descents, and safer breath-hold habits.
- **Duration text:** Private coaching blocks tailored to conditions and goals.
- **Outcomes heading:** You’ll work on
  - Relaxed pre-dive routines
  - Efficient duck dives and descents
  - Finning economy
  - Bottom-time habits and recovery discipline
- **Includes heading:** Includes
  - Goal-setting consult
  - Technique observation
  - In-water corrections
  - Session notes and next-step recommendations
- **Button:** Book private coaching

### Training Scenarios Intro
- **Eyebrow:** How training looks
- **Heading:** Repetition in the right conditions.
- **Body:** Sessions are built around practical drills, direct feedback, and the kind of calm patterning that stays with you after the course is over.
- **Captions:**
  - Equalisation and descent setup
  - Pool-based breath and form drills
  - Surface recovery and communication
  - Pre-dive routine and gear checks
  - Open-water awareness and line discipline

### FAQ
1. **Question:** Do I need prior freediving experience?
   **Answer:** No. The intro course is designed for capable swimmers who are new to structured freediving.
2. **Question:** Do I need to be an elite swimmer?
   **Answer:** No. You need basic water confidence, comfort putting your face in the water, and a willingness to learn carefully.
3. **Question:** Do you provide equipment?
   **Answer:** Basic training equipment can be discussed at booking. If you already own gear, bring it so technique can be coached in your actual setup.
4. **Question:** What happens if conditions change?
   **Answer:** Safety drives the format. Sessions may shift between pool, sheltered water, theory, or rescheduled open-water components depending on weather and visibility.
5. **Question:** Is Lake Taupō cold?
   **Answer:** Parts of the year, yes. Temperature, suit guidance, and session planning will be covered before your course.

### Booking CTA
- **Heading:** Ready to train with more control?
- **Body:** Tell us your experience level, goals, and preferred dates. We’ll point you toward the best-fit course or private session.
- **Button:** Send an enquiry
- **Small print:** Private group bookings available on request.

## About Page Copy
### Hero
- **Eyebrow:** About Tangaroa Freediving
- **Heading:** Teaching stillness, skill, and respect for the water.
- **Body:** Tangaroa Freediving exists for people who want their time in the water to be calmer, safer, and more deliberate. Training is shaped by local conditions, practical experience, and a belief that control matters more than bravado.

### Instructor Story
- **Heading:** Instructor story
- **Intro paragraph:** The school is built around long-term water practice, patient teaching, and a deep respect for what changing conditions can expose in people.
- **Timeline item 1 title:** Water first
- **Timeline item 1 body:** Years spent around open water created the foundation: observation, rhythm, and humility before performance.
- **Timeline item 2 title:** Technique over tension
- **Timeline item 2 body:** Freediving became a way to train composure, not just breath-hold numbers. Good technique began with less effort, not more force.
- **Timeline item 3 title:** Teaching with clarity
- **Timeline item 3 body:** Tangaroa Freediving was shaped to give capable adults a quieter, more trustworthy way into the discipline.

### Safety Philosophy
- **Eyebrow:** Philosophy
- **Heading:** Three things come first.
- **Principle 1 title:** Stillness before performance
- **Principle 1 body:** Better dives start with lower noise—physically and mentally.
- **Principle 2 title:** Process over ego
- **Principle 2 body:** The right sequence, repeated well, beats forced progression every time.
- **Principle 3 title:** Rescue competence matters
- **Principle 3 body:** If you dive with others, you carry responsibility. Safety skills are not optional extras.

### Location Section
- **Eyebrow:** Based in Tūrangi
- **Heading:** Lake access, changing conditions, grounded local knowledge.
- **Body:** Training from Tūrangi puts Tangaroa close to Lake Taupō’s varied conditions while staying connected to the wider water community of the central North Island. Sessions are planned with weather, visibility, temperature, and student readiness in mind.
- **Bullet 1:** Based near southern Lake Taupō access points
- **Bullet 2:** Pool and open-water training options
- **Bullet 3:** Best suited to domestic travellers and central North Island locals

### Certifications / Affiliations
- **Eyebrow:** Standards
- **Heading:** Training held to recognized standards.
- **Body:** Add current certifications, first-aid credentials, and relevant freediving or water-safety affiliations here. Present them cleanly and quietly.
- **Placeholder items:**
  - Freediving certification body
  - First aid / rescue qualification
  - Water safety or boating affiliation

## Contact Page Copy
### Hero
- **Eyebrow:** Contact
- **Heading:** Book an enquiry.
- **Body:** Tell us what kind of water experience you have, what you want to improve, and when you’re looking to train.
- **Inline phone label:** Phone
- **Inline phone:** 027 555 0184
- **Inline email label:** Email
- **Inline email:** hello@tangaroafreediving.co.nz

### Contact Details Panel
- **Heading:** Get in touch
- **Location label:** Based in
- **Location value:** Tūrangi, Lake Taupō region
- **Reply time label:** Typical reply time
- **Reply time value:** Within 1–2 business days
- **Best for label:** Best for
- **Best for value:** Course enquiries, private coaching requests, local collaborations, and small group bookings
- **Phone label:** Phone
- **Phone value:** 027 555 0184
- **Email label:** Email
- **Email value:** hello@tangaroafreediving.co.nz

### Booking Form Labels
- Name
- Email
- Phone
- Course interest
- Experience level
- Preferred dates
- Message
- **Course select options:** Intro to Freediving / Ocean Safety & Rescue / Spearfishing Breath & Technique / Not sure yet
- **Experience select options:** New to freediving / Comfortable swimmer / Open-water experienced / Spearfisher / Other
- **Submit button:** Send enquiry
- **Success message placeholder:** Thanks. Your enquiry has been received and we’ll be in touch soon.

### Hours / Availability
- **Heading:** Training availability
- **Body:** Sessions are scheduled around conditions, season, and group size.
- **Hours list:**
  - Monday–Friday: Enquiries open
  - Saturday: Course and private session days
  - Sunday: Selected private bookings
- **Map placeholder label:** Map coming soon
- **Map placeholder note:** Exact meeting points are confirmed after booking based on course format and conditions.

## Footer Copy
- **Closing line:** Breathe. Descend. Return.
- **Links:** Home / Courses / About / Contact
- **Contact line:** Tūrangi, Lake Taupō region · 027 555 0184 · hello@tangaroafreediving.co.nz
- **Copyright:** © Tangaroa Freediving

## Image References
1. **Home hero**  
   URL: https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=1600&h=1100&fit=crop  
   Alt: Freediver suspended underwater in deep blue light.  
   Placement: Home hero background.
2. **Home offering 1**  
   URL: https://images.unsplash.com/photo-1524704654690-b56c05c78a00?w=900&h=1100&fit=crop  
   Alt: Diver underwater near the surface with soft natural light.  
   Placement: Intro to Freediving card.
3. **Home offering 2**  
   URL: https://images.unsplash.com/photo-1551244072-5d12893278ab?w=900&h=1100&fit=crop  
   Alt: Swimmer underwater in a pool during breath or form practice.  
   Placement: Ocean Safety & Rescue card or training image.
4. **Home offering 3 / About location**  
   URL: https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1400&h=900&fit=crop  
   Alt: Expansive water surface with warm horizon light.  
   Placement: Spearfishing card or About location section.
5. **Why train / Courses hero / Contact support**  
   URL: https://images.unsplash.com/photo-1500375592092-40eb2168fd21?w=1200&h=900&fit=crop  
   Alt: Dawn light over rippling water and distant shoreline.  
   Placement: Home split section, Courses hero, Contact support image.
6. **Testimonials / Contact hero**  
   URL: https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1400&h=800&fit=crop  
   Alt: Water surface at dusk with reflective texture.  
   Placement: Home testimonial band accent, Contact hero.
7. **Newsletter / Safety philosophy / Map accent**  
   URL: https://images.unsplash.com/photo-1473116763249-2faaef81ccda?w=1200&h=700&fit=crop  
   Alt: Pale dawn sky reflected on still water.  
   Placement: Home newsletter, About philosophy accent, Contact map/hours accent.
8. **Courses gallery / About hero**  
   URL: https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=1200&h=1000&fit=crop  
   Alt: Person emerging from water in low light.  
   Placement: Courses gallery, About intro.
9. **About story / Courses gallery**  
   URL: https://images.unsplash.com/photo-1540206395-68808572332f?w=900&h=1200&fit=crop  
   Alt: Water athlete preparing near the shoreline.  
   Placement: About instructor story, Courses gallery.

## Logo & Favicon SVG
### Logo
```svg
<svg width="220" height="64" viewBox="0 0 220 64" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Tangaroa Freediving logo">
  <path d="M30 10C20 10 12 18 12 28C12 39 20 48 31 48C38 48 44 44 47 38C41 40 34 37 32 31C29 23 36 17 42 20C41 15 37 10 30 10Z" stroke="#1B2A4A" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M31 16C30 24 31 31 35 39" stroke="#1B2A4A" stroke-width="3" stroke-linecap="round"/>
  <circle cx="30" cy="14" r="2.5" fill="#40C4AA"/>
  <text x="64" y="29" fill="#1B2A4A" font-family="Oswald, Arial, sans-serif" font-size="24" font-weight="600" letter-spacing="1.2">TANGAROA</text>
  <text x="64" y="49" fill="#2A7B88" font-family="Cormorant Garamond, Georgia, serif" font-size="18" font-weight="500" letter-spacing="1.8">FREEDIVING</text>
</svg>
```

### Favicon
```svg
<svg width="64" height="64" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect width="64" height="64" rx="14" fill="none"/>
  <path d="M31 10C21 10 13 18 13 28C13 39 21 48 32 48C39 48 45 44 48 38C42 40 35 37 33 31C30 23 37 17 43 20C42 15 38 10 31 10Z" stroke="#1B2A4A" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M32 16C31 24 32 31 36 39" stroke="#40C4AA" stroke-width="4" stroke-linecap="round"/>
  <circle cx="31" cy="14" r="3" fill="#40C4AA"/>
</svg>
```

## Responsive Notes
### Mobile `<640px`
- Header collapses to menu button.
- Hero text and CTA stack.
- Overlapping stat card becomes standard block below hero copy.
- All multi-column sections collapse to one column.
- Bento gallery becomes single image stack.
- Form remains one field per row.

### Tablet `640px–1023px`
- Two-column splits remain where spacing allows, but reduce image height.
- Offerings can display as 2 + 1 layout or full stack depending on implementation.
- Footer content can remain centered or split into two rows.

### Desktop `1024px+`
- Maintain overlapping hero card.
- Use staggered testimonial layout.
- Keep imagery large and atmospheric.
- Preserve generous section padding and max-width content rhythm.

## Interaction Notes
- Primary buttons: aqua background, navy text, hover darkens slightly and lifts 2px.
- Secondary buttons: transparent with navy border, hover to navy fill and foam text.
- Cards: shadow-medium on hover with small translateY.
- FAQ: smooth height animation, clear plus/minus state.
- Form fields: 2px aqua focus ring with accessible contrast.
- Avoid heavy animation or autoplay video. Motion should support calmness.

## SEO Requirements
- Unique title and meta description for each route.
- Use one H1 per page.
- Include location keywords: Tūrangi, Lake Taupō, New Zealand.
- Add descriptive alt text for every image.
- Include Organization/LocalBusiness schema if possible.

## Accessibility Requirements
- Meet WCAG AA color contrast.
- Keyboard-accessible nav and accordions.
- Labels always visible for form fields.
- Focus states must be obvious and on-brand.
- Decorative images should be marked accordingly; content images need meaningful alt text.
