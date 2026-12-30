# Services and provider screens

**Read when:** building service or provider UI. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Services discovery
<sub>Source: nexa-verse-frontend-ui-ux-specification.md, lines 481–659</sub>

## Part 5 — Services Discovery Experience

### 5.1 Services landing page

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

### 5.2 Search results page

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

### 5.3 Service provider profile page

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

### 5.4 Service request process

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

### 5.5 Accepted request and manual payment experience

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

---

## Become a provider
<sub>Source: nexa-verse-frontend-ui-ux-specification.md, lines 660–818</sub>

## Part 6 — Become a Service Provider

This is one of the most important conversion experiences.

The process must be accessible to an existing user without forcing them to create a second account.

### 6.1 Provider invitation page

**Headline:** "Turn your skills into opportunities."

**Supporting text:** "Show people what you can do. Create a service profile and connect with those who need your skills."

**Benefits:**

- Showcase your services.
- Present your portfolio.
- Get discovered by potential customers.
- Receive service requests.
- Build a professional presence.

**CTA:** Start Your Provider Profile.

### 6.2 Provider registration workflow

Use a clean multi-step form with progress indication.

#### Step 1 — Personal information

- Full name.
- Profile image.
- Phone number.
- Email.
- Existing authenticated account information should be reused where appropriate.

#### Step 2 — Identity and institutional information

- School or institution, where applicable.
- School identification card upload.
- Verification information.

The interface must explain why the information is requested and how it will be handled.

School ID verification must not be represented as proof of professional competence.

Do not make student status a universal requirement if the Nexa Verse later serves providers outside educational institutions.

#### Step 3 — Service details

- Primary category.
- Additional categories.
- Service description.
- Experience.
- Skills.
- Service coverage area.

#### Step 4 — Portfolio

- Upload project images.
- Add descriptions.
- Add examples of completed work.
- Preview portfolio.

#### Step 5 — Location and availability

- Base location.
- Areas served.
- Availability information, if supported.

#### Step 6 — Review and submit

- Preview the provider profile.
- Review submitted information.
- Agree to relevant terms.
- Submit application.

#### Step 7 — Application status

Display:

- Submitted.
- Under Review.
- Approved.
- Rejected.
- More Information Required.

Provide appropriate guidance for each status.

### 6.3 Provider dashboard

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

### 6.4 Service management

Provider can:

- Add service.
- Edit service.
- Remove or deactivate service.
- Add description.
- Set pricing information or quote-based pricing.
- Set availability where supported.

### 6.5 Request management

Provider can:

- View incoming requests.
- Open request details.
- Accept.
- Decline.
- Update supported request status.
- View request history.

The interface should clearly distinguish new requests from accepted requests and completed work.

### 6.6 Analytics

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
