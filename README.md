# Rooney's Restaurant — Website Redesign Pipeline

## Quick Reference
- Owner/Manager: Sandy Waters
- Contact: tkraska113@gmail.com / (321) 724-8520
- Current Site: https://rooneyspalmbay.com
- Recommended Price: $1,200
- Site Score: 1/10
- Tier: HIGH

---

## Implementation Plan

### Design Direction

**Color Palette:**
| Role | Color | Hex |
|---|---|---|
| Primary | Heritage Green | `#1A5E33` |
| Secondary | Aged Gold | `#B8972A` |
| Accent | Warm Cream | `#F5EED8` |
| Dark Base | Espresso | `#1C1612` |
| Light Base | Linen White | `#FAF8F3` |

The existing forest green and gold identity is the right foundation for a 45-year neighborhood landmark — it evokes tradition, warmth, and the kind of place that actually has history. But the hex values get refined: the green gets richer and darker (heritage, not the web-safe green of the current site), and the gold shifts from yellow-adjacent to a proper aged gold. The cream and espresso replace cold white/black to make the overall feel warm and inviting — like walking into the restaurant itself.

**Typography (Google Fonts):**
- Display/Logo: **Playfair Display** — classic serif for the restaurant name and feature headlines; conveys "established" and "neighborhood institution"
- Body: **Lato** — warm, friendly, highly readable; works for menus and event listings
- Small Caps/Labels: **Lato** Bold, uppercase, tracked — for category labels, section dividers, event tags

**Mood/Vibe:** Your favorite neighborhood bar and grill — not a chain, not a fine dining pretension. Forty-five years of Palm Bay history, fish fry on Fridays, live music on weekends, private parties for everything from birthdays to office events. The design should feel like the inside of Rooney's smells: warm wood, good beer, the smell of fried fish. Warm photography, vintage-adjacent without being kitschy. The "Since 1981" seal and the antique car motif are kept as character.

---

### Sitemap

1. **Home** — Landmark introduction, atmosphere, quick-access to menu, events, and private dining booking.
2. **Menu** — Full menu with categories; Fish Fry Friday featured prominently; mobile-friendly layout for tableside browsing.
3. **Events & Entertainment** — Live music schedule, karaoke nights, upcoming events; replaces the currently broken Events page.
4. **Private Events** — Full private dining and party room info; booking inquiry form that actually works; targets the 5–100 person event market.
5. **Happy Hour** — Dedicated page for the Mon–Sat 4–7pm deal; strong conversion driver for new regulars.
6. **About** — The 45-year story, Sandy Waters' stewardship since 2001, community roots in Palm Bay.
7. **Contact** — Working contact form, phone, hours, embedded map, parking info.

---

### Page-by-Page Breakdown

#### 1. Home Page

**Section 1 — Hero**
- Layout: Full-viewport height. Rich, warm photo of the restaurant interior — good lighting, full bar or dining room in background. If no interior photo available, a styled flat-lay of the Fish Fry Friday spread works well.
- Overlay: Semi-transparent espresso layer (40% opacity) to ensure text legibility
- Headline (Playfair Display): "A Palm Bay Landmark Since 1981"
- Sub-headline (Lato): "Your favorite neighborhood restaurant & bar — Live Music, Fish Fry Fridays, Private Events"
- CTAs: "See Our Menu" (aged gold fill) | "Book a Private Event" (cream outline)
- Address below CTAs: 2641 NE Palm Bay Road, Palm Bay | (321) 724-8520
- Mobile: Single column, CTA buttons full-width, stacked

**Section 2 — At-A-Glance Strip**
- Heritage green band, cream text, 4 items
- "Open Mon–Sat 11am" | "Happy Hour 4–7pm Daily" | "Live Music & Karaoke" | "Private Rooms for 5–100"
- Mobile: Horizontal scroll or 2×2 wrap

**Section 3 — Featured Dishes**
- Layout: 3-column photo-forward card grid
- 3 featured items: Fish Fry Friday plate | a signature cocktail | a lunch special (or 3 most photogenic items Sandy wants featured)
- Each card: Full-bleed photo, dish name, short description, "See Full Menu" link
- Mobile: Single column

**Section 4 — Fish Fry Friday Feature**
- Layout: Full-width, 2-column alternating — warm food photography left, text right
- Headline: "Fish Fry Friday — Every Week, $19.99"
- Copy: 2–3 sentences on what's included, when it starts, why it's become a ritual
- CTA: "See the Menu" | "Join Us This Friday"

**Section 5 — Private Events CTA Band**
- Heritage green background, cream text
- Headline: "Need a Space for Your Next Party?"
- Sub-copy: "From intimate dinners to 100-person events — Rooney's has a room for it."
- CTA: "Inquire About Private Dining" (aged gold button, links to Private Events page)

**Section 6 — Live Entertainment Feature**
- Layout: 2 columns — left is a photo of the bar/stage area or karaoke night; right is the upcoming events teaser
- Headline: "Live Music, Karaoke & More"
- Show next 3 upcoming events (pulled from the Events page data)
- CTA: "Full Events Calendar" link

**Section 7 — Testimonials**
- 3-card row; cream background
- Featured: "Great Casual Place — immaculate restrooms, fresh fish fry, reasonable prices." | "Delicious lunch, pleasant atmosphere." | "Great atmosphere, beautiful decorations."
- TripAdvisor attribution + Travellers' Choice badge

**Section 8 — Location & Hours**
- Full-width section, linen white background
- Left: Embedded Google Map
- Right: Hours (Mon–Wed 11am–9pm, Thu–Sat 11am–10pm, Closed Sunday), address, phone, happy hour callout
- Mobile: Map on top, details below

**Section 9 — Footer**
- Espresso background, cream text, 4 columns
- Col 1: Logo (with "Since 1981" seal) + tagline "Your favorite neighborhood restaurant and bar."
- Col 2: Navigation links
- Col 3: Hours summary
- Col 4: Address, phone, Facebook link
- Copyright: "© 2025 Rooney's Restaurant — Palm Bay, FL"
- No Google+ link. No "HOMEPAGE-2" link. No dead references.

---

#### 2. Menu Page

**Section 1 — Page Hero**
- Narrow warm food photo banner; Playfair headline: "What We're Serving"

**Section 2 — Menu Navigation Tabs**
- Sticky tab bar: Starters | Salads | Sandwiches & Burgers | Entrees | Fish Fry Friday | Drinks | Desserts
- Clicking a tab smooth-scrolls to that section
- On mobile: Horizontal scroll tabs, all accessible without zooming

**Section 3 — Menu Sections**
- Each section: Lato Bold uppercase category heading, aged gold underline accent
- Each item: Name (Lato Bold), description (Lato 14px), price right-aligned
- Fish Fry Friday section gets special visual treatment: heritage green background, cream text, star icon
- Drinks section: Beer | Wine | Cocktails | Non-Alcoholic
- Layout: 2-column on desktop (item name/desc left, price right), single column on mobile

**Section 4 — "Eat Here This Friday" Reminder**
- Inline callout box: "Fish Fry Friday — $19.99 every Friday | Dine-in only | Ask your server for details"

---

#### 3. Events & Entertainment Page

**Section 1 — Page Hero**
- Bar/stage atmosphere photo; Playfair headline: "Live Music, Karaoke & Events at Rooney's"

**Section 2 — Upcoming Events List**
- Each event: Date (clear — day, month, year — no "New Years Eve" without a year), time, performer/event name, description
- Clean list or card-grid layout
- If no events are booked: "Check back soon — or follow us on Facebook for the latest announcements" + Facebook link
- "TBA" entries replaced with actual info or removed entirely

**Section 3 — Entertainment Types**
- 3 columns: Live Musicians | Karaoke Nights | Private Events
- Each: Icon, short description of what to expect, frequency

**Section 4 — CTA**
- "Want to perform or host an event? Email us: tkraska113@gmail.com"

---

#### 4. Private Events Page

**Section 1 — Hero**
- Warm interior photo of a set-up private dining table; Playfair headline: "Host Your Next Event at Rooney's"

**Section 2 — What's Available**
- 2-column layout: Photo of each space + description
- "Intimate Dining Room" (5–25 people) | "Full Event Space" (up to 100 people)
- Include: Capacity, A/V options, catering included (full menu available), parking, alcohol service

**Section 3 — Perfect For**
- Icon grid: Birthday Parties | Anniversary Dinners | Office Parties | Rehearsal Dinners | Family Reunions | Baby Showers
- Warm copy: "We've been hosting Palm Bay celebrations for 45 years."

**Section 4 — WORKING Inquiry Form**
- Fields: Name, Phone, Email, Event Date, Estimated Guest Count, Type of Event, Special Requests
- ZERO security-image CAPTCHA (use invisible reCAPTCHA v3 or honeypot method instead)
- Submit button: Heritage green, "Send Inquiry"
- After submit: "Thank you! Sandy will be in touch within 24 hours."
- Form powered by Formspree — reliable, no broken server-side code

**Section 5 — Catering**
- Brief mention of off-site catering availability if offered; CTA to call for details

---

#### 5. Happy Hour Page

**Section 1 — Hero**
- Bar photography; headline: "Happy Hour — Monday Through Saturday, 4–7pm"

**Section 2 — Specials Display**
- Visual grid of happy hour items: drink specials, appetizer deals
- Large, easy to read — this page gets shared on social media
- Aged gold accent colors throughout

**Section 3 — The Bar**
- "Full liquor bar. Cold beer. Good people." — 2–3 sentences about the bar scene, atmosphere, regulars
- Small photo of the bar

**Section 4 — Location Reminder**
- Address, map link, "Walk-in, no reservation needed"

---

#### 6. About Page

**Section 1 — The Story**
- Headline (Playfair): "45 Years in Palm Bay — And Counting"
- Photo of the exterior or the original Rooney's (if available)
- Narrative: Founded 1981, the original vision, Sandy Waters took ownership in 2001 and has run it for 24 years, community roots, what makes it a "landmark"
- Warm, personal, uses "we" voice

**Section 2 — Sandy's Story**
- Portrait of Sandy Waters (if available)
- Short personal bio: her philosophy, what she loves about the community

**Section 3 — Community Pride**
- Any awards, recognitions (TripAdvisor Travellers' Choice badge displayed), community involvement, charity nights, etc.

**Section 4 — Come See For Yourself CTA**
- "We're open Monday through Saturday — walk-ins always welcome." + address + phone

---

#### 7. Contact Page

**Section 1 — Header**
- Headline: "Find Us, Reach Us, Feed Us a Question"

**Section 2 — Two-Column Layout**
- Left: Working contact form — Name, Email, Phone, Subject (dropdown: General Question / Private Event / Catering / Employment / Other), Message
  - Powered by Formspree; reCAPTCHA v3 invisible (no broken security images)
  - Submit: "Send Message" — heritage green button
- Right: Phone | Email | Address | Hours | Facebook link

**Section 3 — Full Map**
- Full-width embedded Google Map: 2641 NE Palm Bay Road, Palm Bay, FL 32905

---

### Component Specifications

**Navigation Bar**
- Espresso (#1C1612) background (not transparent — restaurant sites benefit from always-visible dark nav)
- Logo left (Rooney's wordmark + "Since 1981" seal)
- Links: Menu | Events | Private Events | Happy Hour | About | Contact
- Mobile: Hamburger → full overlay, espresso background

**Footer**
- Espresso background, 4 columns
- Remove all dead links: no Google+, no "HOMEPAGE-2", no year-less event references
- Copyright updated to 2025
- Facebook icon only (no defunct platforms)

**Contact/Event Inquiry Form**
- Linen white card with heritage green top border accent
- Floating labels (Lato)
- Submit button full-width on mobile
- Invisible reCAPTCHA v3 — no broken security image
- Success: inline "Thank you, we'll be in touch!" — no page reload

**CTA Buttons**
- Primary: Aged gold (#B8972A), espresso text, 3px border-radius, Lato Bold 15px
- Secondary: Heritage green (#1A5E33), cream text
- Hover: 10% lighten, 0.2s ease

**Menu Item Layout**
- 2-column on desktop: Name + Description (left) | Price (right)
- Category headers: Playfair Display SemiBold, aged gold color, 1px bottom border
- Special sections (Fish Fry Friday) have heritage green background card treatment

**Testimonial Cards**
- Linen white card, aged gold left border (4px)
- Playfair Italic for quote
- Lato for name/attribution
- TripAdvisor logo small

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS v3 + vanilla JS (tab navigation on menu page, smooth scroll, mobile nav). No WordPress — the current WordPress site is what allowed the broken Events page, broken contact form, Google+ links, and HOMEPAGE-2 dead link to persist unchecked for years.

**Menu Management Note:** If Sandy wants to update the menu herself without a developer, consider a simple JSON-driven menu (menu items stored in a JSON file she can edit, JS renders the list). This is still static, deployable to Netlify/Vercel, but Sandy could update prices by editing a text file. If that's too technical, $75/month maintenance covers menu updates.

**Responsive Breakpoints:**
- 375px: Single column, large CTAs, hamburger nav, horizontal-scroll menu tabs
- 768px: 2-column layouts, side-by-side menu
- 1280px: Full layouts, sticky tab navigation on menu page

**SEO Basics:**
- Title tags: `[Page] | Rooney's Restaurant — Palm Bay, FL Since 1981`
- Target keywords: "restaurant Palm Bay FL," "fish fry Friday Palm Bay," "private dining Palm Bay," "live music Palm Bay restaurant"
- Schema: Restaurant, LocalBusiness, Event (for live music/karaoke entries), AggregateRating
- Meta description: "Rooney's Restaurant — Palm Bay's favorite neighborhood bar and grill since 1981. Fish Fry Fridays, live music, happy hour, and private event rooms for up to 100 guests."
- Update copyright to 2025 everywhere

**Performance Targets:**
- LCP < 2.5s (hero food photo served as WebP, lazy-load below fold)
- Lighthouse 90+ mobile
- All menu text is actual HTML text, not images — readable by screen readers and search engines

**Critical Fixes (Day 1 of any work):**
1. Remove or deactivate the broken contact form security image — it's blocking all submissions right now
2. Remove the Events page "No menu items were found" error message
3. Remove the Google+ link from footer
4. Remove the "HOMEPAGE-2" footer link
5. Update copyright from 2022 to 2025

---

## Pricing Analysis

### Recommended Price: $1,200

**Scope Justification:**
7 pages with a full restaurant menu (requires careful mobile menu UX), a working event inquiry form, an events calendar, and a complex footer/navigation cleanup. The existing site's broken state means discovery and content audit add time. Restaurant sites with menus, event systems, and private event booking land in the complex tier.

| Item | Detail |
|---|---|
| Pages | 7 pages |
| Menu | Full menu with tab navigation (desktop + mobile) |
| Events System | Calendar/list replacing broken WordPress Events page |
| Private Booking Form | Working inquiry form (replacing broken contact form) |
| Broken Elements | Audit and repair/replace ~6 broken site elements |
| Base range | Complex: $1,200–$1,500 |
| **Recommended** | **$1,200** (low end of complex; 45-year institution deserves a fair price) |

**Payment Structure:**
- $600 upfront (50%) before work begins
- $600 on delivery and approval

**Upsells:**
- Monthly Maintenance: $75/mo — menu updates, event calendar updates, uptime monitoring; highly valuable for a restaurant (menus change, events change constantly)
- Google Business Profile Optimization: $150 — a 45-year restaurant with 3.8 TripAdvisor rating would benefit from a strong GBP presence; Google reviews likely lag behind actual reputation
- Domain & Hosting Setup: $100 — move to reliable hosting with SSL and modern deployment pipeline

**Total with all upsells (Year 1):** $1,200 + $900 maintenance + $150 GBP + $100 hosting = **$2,350**

---

## Pitch — Email Version

**Subject:** Rooney's contact form is broken — customers can't reach you

Hi Sandy,

I was looking at rooneyspalmbay.com today because I wanted to learn more about Rooney's — 45 years in Palm Bay, Fish Fry Fridays, private event rooms. Great operation. But I found something you should know about right away: your contact form doesn't work. The security image doesn't load, which means anyone trying to submit the form gets an error. Anyone trying to book a private event right now is hitting a dead end and moving on.

There's a handful of other things on the site that need attention too: the Events page shows "No menu items were found," there's a Google+ link in the footer that hasn't worked in years, and the live music schedule shows "New Years Eve" with no year listed. None of these are your fault — these are the kinds of things that quietly break over time on older websites.

I'm David Gibson, a web designer based in Brevard County (dgib.me). For Rooney's, I'd build a clean 7-page site: a proper menu page optimized for mobile browsing, a working private events inquiry form, an events calendar that actually shows your upcoming entertainment, and a dedicated Fish Fry Friday page you could share on Facebook every week. The design would keep the green and gold identity you've built for 45 years — just modernized so it looks great on a phone.

The full project is $1,200 — $600 to start, $600 when you're happy with it. I also offer a $75/month maintenance plan that covers menu updates and event calendar changes, so you never have to worry about the site again.

I'd be glad to put together a free homepage mockup so you can see the direction before committing to anything. Just reply here or call me at [your number].

David Gibson
dgib.me | [your phone]
Brevard County, FL

P.S. — If you want a quick fix on the contact form today while you think about the full redesign, I can handle that separately as a small standalone repair. Just say the word.

---

## Pitch — In-Person Script

**Opening (walk in during slower hours, e.g. Mon–Wed 2–4pm):**
"Hi, I'm looking for Sandy Waters — is she in? My name's David Gibson, I'm a local web designer from Brevard County. I was looking at the Rooney's website today and I found something that's costing you private event bookings right now, and I wanted to bring it to your attention in person."

*(If Sandy or a manager is available, continue.)*

**Bridge to Problem (show on phone):**
"So here's your website on my phone. I went to the Contact page to inquire about booking a private room — which is something you should absolutely be converting online. I fill out the form, and here's what happens: the security image doesn't load. There's an error. I literally cannot submit the form."

*(Show the broken form.)*

"So anyone who's been trying to book a birthday party, a rehearsal dinner, an office event — they're hitting this and giving up. That's real revenue walking out the door every week."

*(Scroll to events page.)*

"And the Events page — 'No menu items were found.' Your entertainment schedule just says 'New Years Eve' with no year. This is what people are seeing when they're deciding whether to come in or pick somewhere else for a Friday night."

**Mockup Teaser:**
"I put together a quick concept of what a new Rooney's website could look like. Keeps the green and gold, keeps the 'Since 1981' seal — just looks like a restaurant that's been around for 45 years and is proud of it. Can I show you?"

*(Show mockup.)*

**Price Drop:**
"Seven pages — home, full menu, events calendar, private events with a working booking form, happy hour page, about, and contact. $1,200, split $600 now and $600 when it's done. I can also do a monthly maintenance plan for $75 — that's menu updates, event calendar changes, anything that needs refreshing — so you never have to think about the website again."

**Close:**
"I can do a free homepage mockup for you this week so you can see exactly what it would look like. Want me to put that together?"

---

### Objection Handlers

**"I've had the website for years and business is fine."**
"Business is clearly good — 45 years is remarkable. But the private event room is where I'd focus. That's a premium product. Customers looking to spend money on a 50-person event are doing research online first. If they find a broken contact form or an event calendar that says 'No menu items were found,' they're going to the next restaurant on the list. The dining room business might be fine on habit and word-of-mouth, but the private event pipeline is leaking."

**"Can you just fix the broken form without redoing the whole site?"**
"Absolutely — I can do a standalone contact form repair for a small fee, probably $150. But I want to be honest with you: the broken form is a symptom of an older site that has accumulated multiple issues. A repair gets the form working, but you'd still have the mobile layout problem, the broken Events page, and the Google+ link. The $1,200 full site solves everything and positions Rooney's properly for the next 10 years. But if the repair is where you want to start, I'll do it."

**"I need to run it by my husband / partner first."**
"Of course, no rush at all. Let me send you an email with everything we talked about — the homepage mockup, the scope, the pricing — so you have something concrete to review together. What's the best email for that?"

---

## Strategic Notes

**Best time to visit:** Monday through Wednesday, 2–4pm (after lunch service, before dinner prep). Avoid Thursday–Saturday; those are peak nights and Sandy will be managing the restaurant, not conversations with vendors.

**Rapport tip:** Rooney's is a genuine 45-year community institution — not a franchise, not a corporate property. Sandy has run it for 24 years. Lead with genuine respect for that. The "since 1981" detail means she (or the original owners) survived multiple recessions, COVID, and changing dining habits. That's a real accomplishment. Don't just say "great restaurant" — say something specific about what a 45-year neighborhood landmark means in a county full of chain restaurants.

**Urgency framing:** The broken contact form is immediate and demonstrable. The private event revenue loss is quantifiable — even one missed $2,000 birthday party per month is $24,000/year. Use that math if she seems skeptical about the investment.

**The P.S. in the email is intentional:** Offering a standalone form repair as an entry point lowers the barrier to doing any business at all. Even if she says yes to just the repair, you've established a relationship and demonstrated competence. The full redesign conversation becomes much easier from that position.

**Facebook note:** Rooney's Facebook is active — check it for upcoming events before visiting so you can reference something specific ("I saw you have a band coming up on Saturday — that's exactly the kind of thing a new Events page would showcase well").
