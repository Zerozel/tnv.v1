# The Nexa Verse

## Master Frontend UI/UX Design & Implementation Specification

**Project:** The Nexa Verse Main Website and Connected Platform

**Document type:** Frontend design and implementation blueprint

**Primary objective:** Design a polished, modern, responsive digital experience that communicates the Nexa Verse as an opportunity-enabling ecosystem.

---

# Part 1 — Design Objective

## 1.1 The central design requirement

Design the Nexa Verse as a modern technology brand whose purpose is to connect people to opportunities.

The website must not look like:

- A conventional accommodation agency.
- A generic freelance marketplace.
- A property listing template.
- A basic university portal.
- A generic corporate landing page.

It should look like a coherent technology ecosystem with a clear identity, strong storytelling, practical entry points and a sense of future ambition.

The homepage must introduce the parent identity, the Nexa Verse.

Accommodation, services and marketplace functionality must appear as connected experiences within the wider ecosystem.

The visual design should communicate:

1. Opportunity.
2. Access.
3. Trust.
4. Progress.
5. Connection.
6. Ambition.
7. Practical usefulness.

## 1.2 Design philosophy

The interface should balance two things:

**Human relevance:** Visitors should immediately understand the problems the Nexa Verse wants to solve.

**Technological confidence:** The platform should feel like a credible, well-engineered product rather than an unfinished student project.

Avoid excessive decoration. Use meaningful visual hierarchy, excellent typography, strong spacing, subtle motion and high-quality cards.

The website should be visually impressive without sacrificing usability.

---

# Part 2 — Visual Identity

## 2.1 Core colour direction

The visual identity should be built around black, gold, white and green.

These are the primary brand directions, not rigid limits. The designer may introduce neutral tones, lighter shades, gradients and supporting colours where they improve clarity and usability.

**Suggested starting palette:**

| Role | Suggested colour | Hex |
|---|---|---|
| Primary dark | Deep charcoal / near-black | `#101411` |
| Primary gold | Warm metallic gold | `#D6AC55` |
| Gold highlight | Light champagne gold | `#F1D99B` |
| Primary green | Deep emerald | `#146B4D` |
| Green highlight | Fresh muted green | `#DCEFE5` |
| White | Clean white | `#FFFFFF` |
| Warm background | Soft ivory | `#F8F7F2` |
| Light neutral | Pale grey | `#F0F1EE` |
| Body text | Deep grey | `#353B37` |
| Muted text | Grey-green | `#778078` |
| Borders | Soft neutral | `#E4E7E2` |

The implementation must define colours as reusable design tokens.

**Example semantic tokens:**

- `--color-brand-dark`
- `--color-brand-gold`
- `--color-brand-green`
- `--color-background`
- `--color-surface`
- `--color-text-primary`
- `--color-text-secondary`
- `--color-border`
- `--color-success`
- `--color-warning`
- `--color-danger`

Do not use gold for every button, every heading and every border. Gold should be an accent that communicates value and distinction.

Green should be used for positive actions, progress and success states where appropriate.

Black or deep charcoal should establish authority and contrast.

White and warm neutral surfaces should provide breathing room.

## 2.2 Typography

Use a modern, highly readable typography system.

**Recommended direction:**

- Headings: Manrope, Plus Jakarta Sans or a comparable geometric sans-serif.
- Body: Inter, DM Sans or a comparable highly readable sans-serif.

The selected fonts must load reliably and have sensible fallbacks.

**Typography hierarchy:**

- Large desktop hero headline: approximately 56–76px.
- Mobile hero headline: approximately 36–46px.
- Section headings: approximately 32–44px desktop.
- Card headings: approximately 18–24px.
- Body: approximately 15–18px.
- Labels and metadata: approximately 12–14px.

Use controlled line lengths. Avoid very wide paragraphs.

## 2.3 Layout system

Use a consistent responsive layout.

**Recommended:**

- Maximum main content width: 1200–1320px.
- Desktop side padding: 48–72px.
- Tablet side padding: 28–36px.
- Mobile side padding: 18–22px.
- Section spacing: 80–120px desktop.
- Mobile section spacing: 48–72px.

Cards should use consistent radii, internal spacing, image ratios and typography.

Use a spacing scale instead of arbitrary values.

## 2.4 Component style

**Buttons:**

- Clear hierarchy between primary, secondary and tertiary actions.
- Comfortable touch targets.
- Rounded corners, but not excessively pill-shaped everywhere.
- Distinct hover, focus, active and disabled states.

**Cards:**

- Consistent corner radius.
- Subtle borders and shadows.
- Avoid excessive shadows.
- Clear image, title, description and action hierarchy.

**Forms:**

- Visible labels.
- Helpful descriptions.
- Inline validation.
- Clear error states.
- Loading states.
- Success feedback.

**Navigation:**

- Clean.
- Minimal.
- Consistent across related pages.
- Responsive and accessible.

---

# Part 3 — Information Architecture

The platform should be organised into these main areas.

## 3.1 Public website

1. Main Nexa Verse homepage.
2. About the Nexa Verse.
3. Our Mission.
4. Explore Services.
5. Service Categories.
6. Service Provider Profile.
7. Find Accommodation.
8. Accommodation Details.
9. Marketplace.
10. Marketplace Listing Details.
11. Become a Provider.
12. Help Centre.
13. Contact.
14. Privacy Policy.
15. Terms of Service.

## 3.2 Authentication

1. Sign in.
2. Create account.
3. Forgot password.
4. Reset password.
5. Email/phone verification, depending on the existing authentication architecture.
6. Account setup.
7. Account profile.
8. Role/profile selection.

## 3.3 User dashboard

1. Overview.
2. My Profile.
3. My Service Requests.
4. My Bookings.
5. Saved Services.
6. Saved Accommodation.
7. My Marketplace Activity.
8. Notifications.
9. Account Settings.

## 3.4 Service provider dashboard

1. Provider Overview.
2. Provider Profile.
3. Services Management.
4. Portfolio Management.
5. Service Requests.
6. Request Details.
7. Availability.
8. Bank Details.
9. Performance Analytics.
10. Reviews and Reputation, if supported.
11. Provider Settings.

## 3.5 Accommodation experience

The existing accommodation product should remain its own product experience inside the Nexa Verse.

**Required views, subject to the existing implementation:**

1. Accommodation landing page.
2. Search results.
3. Filters.
4. Property details.
5. Room details.
6. Booking/request flow.
7. Booking status.
8. Tenant dashboard.
9. Landlord dashboard.
10. Property management.
11. Room management.
12. Occupancy information.
13. Payment history.
14. Support/dispute views.

> Do not redesign or remove existing working accommodation features without first inspecting the repository.

## 3.6 Administration

1. Admin overview.
2. User management.
3. Provider applications.
4. Provider verification.
5. Provider profiles.
6. Service category management.
7. Service requests overview.
8. Marketplace listing moderation.
9. Accommodation administration.
10. Announcements and featured content.
11. Reports and analytics.
12. Audit logs.
13. Platform settings.

---

# Part 4 — Main Homepage Design

This is the most important page in the entire project.

The homepage must communicate the Nexa Verse identity before displaying the individual products.

## 4.1 Header / navigation

Create a polished responsive navigation bar.

**Left:**

- Nexa Verse wordmark/logo.

**Centre or right:**

- Home.
- About.
- Explore.
- Services.
- Accommodation.
- Marketplace.

**Right:**

- Sign In.
- Join the Nexa Verse.

The most prominent CTA should be an appropriate opportunity-oriented action, such as "Explore Opportunities".

The navigation must not make accommodation the dominant identity.

**On mobile:**

- Use a compact header.
- Logo on the left.
- Menu icon on the right.
- Expandable navigation panel.
- Prominent sign-in/join actions.

Make the header sticky or use a subtle scroll transition if it improves navigation.

## 4.2 Hero section

Use a visually strong, editorial-style hero.

**Left:**

- Small eyebrow: ACCESS. OPPORTUNITY. POSSIBILITY.
- Large headline: "Your next opportunity starts with access."
- Short supporting paragraph.
- Primary CTA: Explore Opportunities.
- Secondary CTA: Become a Provider.

**Below the CTA:**

- Three small quick-access links: Find a Service, Find Accommodation, Explore Marketplace.

**Right:**

- A meaningful visual composition that communicates people, services, skills and opportunity.

**Possible visual treatment:**

- A carefully composed collage of people at work.
- A student working on a laptop.
- A technician repairing electronics.
- A designer creating something.
- A person receiving or providing a service.

The imagery should look authentic and contemporary, not like generic stock-photo advertising.

Use subtle gold and green graphic accents, floating category labels or connecting-line motifs.

Avoid an overcrowded hero. The headline should remain the visual focal point.

## 4.3 Belief / philosophy section

**Headline:** "Talent is everywhere. Opportunity should be easier to reach."

Use a dark background or a visually distinctive section.

Include a concise narrative about the gap between ability, need and access.

**Possible visual:** A simple connection illustration showing:

People → Skills / Needs → Connections → Opportunities.

This should be an original, clean visual, not an elaborate animated infographic.

## 4.4 Human story section

**Headline:** "Behind every search is a real need."

Present three visually distinct story cards.

**The Student**

- Image: Student working or studying.
- Message: Students need more than access to a classroom. They need accommodation, resources and pathways to apply their abilities.

**The Parent**

- Image: Parent or guardian supporting a student.
- Message: Finding suitable accommodation should not become an unnecessary source of stress for families.

**The Skilled Individual**

- Image: Technician, designer or other professional at work.
- Message: Useful skills deserve better opportunities to be discovered and applied.

Each card should use:

- Image.
- Short heading.
- Brief narrative.
- Optional contextual CTA.

## 4.5 Explore the ecosystem

**Headline:** "One ecosystem. Multiple pathways forward."

Present three large cards in a balanced layout.

**Services card**

- Visual: Technician, professional or service interaction.
- Description: Discover capable people offering services you need.
- CTA: Find a Service.

**Accommodation card**

- Visual: Attractive, realistic student accommodation.
- Description: Explore accommodation options with clearer information and a more organised discovery experience.
- CTA: Find Accommodation.

**Marketplace card**

- Visual: Product or small business scene.
- Description: Discover products and listings within your community.
- CTA: Explore Marketplace.

The cards should feel like connected parts of one brand, not three unrelated websites.

## 4.6 Provider invitation section

Use a dark or deep-green background.

**Headline:** "You have a skill. Let the right people discover it."

**Supporting text:** Showcase what you do, present your work and connect with people looking for the services you provide.

**CTA:** Become a Service Provider.

**Secondary text:** "Start with what you know. Build from what you can do."

**Possible visual:** A profile preview showing a service provider's image, category, portfolio thumbnails and verification status.

> Do not fabricate ratings, completed jobs or verified badges in production data.

## 4.7 Future vision section

**Headline:** "We are building beyond today's opportunities."

This section should visually distinguish the Nexa Verse from a conventional marketplace.

Use a refined, spacious layout with a large headline, short narrative and a subtle illustration of a connected ecosystem.

Communicate that the Nexa Verse intends to expand into skills development, practical learning, talent discovery and wider opportunity access.

Do not imply that future products already exist.

## 4.8 Final CTA

Use a strong, simple closing section.

**Headline:** "Whatever you bring. Whatever you need. There should be a way forward."

**Buttons:**

- Explore the Nexa Verse.
- Join as a Provider.

## 4.9 Footer

**Include:**

- Logo and short brand description.
- Explore.
- Services.
- Accommodation.
- Marketplace.
- About.
- Contact.
- Help.
- Privacy.
- Terms.
- Social media.

**Closing statement:** "The Nexa Verse — Access. Opportunity. Possibility."

---

# Part 5 — Services Discovery Experience

## 5.1 Services landing page

This page should make it extremely easy for someone to find help.

**Header:** "Find the right person for the job."

**Supporting text:** "Discover people with the skills and services you need."

**Prominent search field:** "What service are you looking for?"

Examples:

- Electrician.
- Phone repair.
- Graphic designer.
- Tutor.
- Plumber.

Below the search field, show popular service categories.

**Suggested categories:**

- Electrical Services.
- Plumbing.
- Electronics and Phone Repairs.
- Graphic Design.
- Photography.
- Cleaning.
- Carpentry.
- Painting.
- Tailoring.
- Tutoring.
- Catering.
- Mechanics.
- Computer Services.
- Other Professional Services.

Use category icons or consistent illustrations.

## 5.2 Search results page

**Show:**

- Search query.
- Result count.
- Search field.
- Category filters.
- Location filters.
- Availability filters, if supported.
- Sort options.

**Desktop:**

- Filters on the left.
- Results on the right.

**Mobile:**

- Search at the top.
- Filters inside a drawer or bottom sheet.
- Results in a single-column card layout.

**Each provider card should contain:**

- Profile photo or avatar.
- Provider name.
- Main service.
- Location.
- Short description.
- Selected portfolio preview.
- Verification status, only when verified.
- View Profile action.
- Request Service action.

Do not display private bank details on search cards.

Do not fabricate ratings or reviews.

**Include:**

- Loading skeleton.
- No results state.
- Network error state.
- Empty category state.

## 5.3 Service provider profile page

This page should establish confidence.

**Profile header**

- Profile image.
- Name.
- Main service.
- Location.
- Verification status.
- Short introduction.
- Request Service button.

**About**

- Biography.
- Experience.
- Service coverage.

**Services offered**

- Service title.
- Description.
- Price or pricing method, if provided.
- Availability, if supported.

**Portfolio**

- Image gallery.
- Project descriptions.
- Relevant work samples.

**Reviews**

- Only show real reviews supported by the backend.
- If unavailable, do not show invented ratings.

**Contact/request**

- Request Service CTA.
- Clear explanation of the request process.

The profile should not publicly expose the provider's personal bank account information.

## 5.4 Service request process

The interface should guide the requester through a simple process.

- **Step 1:** Select a service or provider.
- **Step 2:** Describe the task.
- **Step 3:** Provide relevant details: location; preferred date/time, if applicable; additional notes; reference images, if supported.
- **Step 4:** Review the request.
- **Step 5:** Submit request.
- **Step 6:** View request status.

**Suggested statuses:**

- Pending.
- Accepted.
- Declined.
- In Progress.
- Completed.
- Cancelled.

Only implement statuses that the backend supports.

The requester must be able to view request history and status changes.

A request submission must not be presented as a completed booking or proof of payment.

## 5.5 Accepted request and manual payment experience

For the initial service marketplace, payment occurs directly between the requester and provider.

**After the provider accepts a request:**

- Show the agreed service details.
- Show the agreed amount, where applicable.
- Show provider payment instructions and bank details through an authorised, secure view.
- Explain that payment is made directly to the provider.
- Explain that the Nexa Verse does not collect or hold the service payment in this initial version.
- Provide a clear way to communicate or request assistance.

Never expose bank details in public provider profiles, search results or unauthorised API responses.

Do not mark a request as paid simply because it was accepted.

Do not claim that the platform guarantees the provider's work or the payment transaction.

---

# Part 6 — Become a Service Provider

This is one of the most important conversion experiences.

The process must be accessible to an existing user without forcing them to create a second account.

## 6.1 Provider invitation page

**Headline:** "Turn your skills into opportunities."

**Supporting text:** "Show people what you can do. Create a service profile and connect with those who need your skills."

**Benefits:**

- Showcase your services.
- Present your portfolio.
- Get discovered by potential customers.
- Receive service requests.
- Build a professional presence.

**CTA:** Start Your Provider Profile.

## 6.2 Provider registration workflow

Use a clean multi-step form with progress indication.

### Step 1 — Personal information

- Full name.
- Profile image.
- Phone number.
- Email.
- Existing authenticated account information should be reused where appropriate.

### Step 2 — Identity and institutional information

- School or institution, where applicable.
- School identification card upload.
- Verification information.

The interface must explain why the information is requested and how it will be handled.

School ID verification must not be represented as proof of professional competence.

Do not make student status a universal requirement if the Nexa Verse later serves providers outside educational institutions.

### Step 3 — Service details

- Primary category.
- Additional categories.
- Service description.
- Experience.
- Skills.
- Service coverage area.

### Step 4 — Portfolio

- Upload project images.
- Add descriptions.
- Add examples of completed work.
- Preview portfolio.

### Step 5 — Location and availability

- Base location.
- Areas served.
- Availability information, if supported.

### Step 6 — Review and submit

- Preview the provider profile.
- Review submitted information.
- Agree to relevant terms.
- Submit application.

### Step 7 — Application status

Display:

- Submitted.
- Under Review.
- Approved.
- Rejected.
- More Information Required.

Provide appropriate guidance for each status.

## 6.3 Provider dashboard

The provider dashboard should be clean, useful and action-oriented.

**Overview cards:**

- Profile views today.
- Service views today.
- New requests.
- Accepted requests.
- Completed requests.

These values must be calculated from real events, not static decorative numbers.

**Additional sections:**

- Recent service requests.
- Profile completion.
- Portfolio preview.
- Services offered.
- Quick actions.
- Notifications.

**Quick actions:**

- Edit Profile.
- Add Service.
- Upload Portfolio.
- View Requests.
- Manage Availability.

## 6.4 Service management

Provider can:

- Add service.
- Edit service.
- Remove or deactivate service.
- Add description.
- Set pricing information or quote-based pricing.
- Set availability where supported.

## 6.5 Request management

Provider can:

- View incoming requests.
- Open request details.
- Accept.
- Decline.
- Update supported request status.
- View request history.

The interface should clearly distinguish new requests from accepted requests and completed work.

## 6.6 Analytics

Present meaningful, simple metrics.

**Recommended:**

- Profile views today.
- Profile views over time.
- Service views.
- Request conversion.
- Accepted requests.
- Completed requests.

Do not display vanity metrics without explaining what they mean.

---

# Part 7 — Accommodation Experience

Accommodation should feel like a distinct product area while retaining Nexa Verse branding.

The existing accommodation platform is an existing product and must be inspected before redesign or implementation.

## 7.1 Accommodation landing page

**Headline:** "Find a place to call home."

**Supporting text:** "Explore accommodation options with clearer information, useful details and a more organised discovery experience."

**Include:**

- Location search.
- Accommodation type.
- Price range.
- Availability.
- Featured or recently added propert

*[Source text ends here. The rest of this section was not included.]*
