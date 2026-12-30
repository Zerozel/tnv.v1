# Nexa Verse product structure

**Read when:** deciding what belongs in which product area. Check [DECISIONS](../00-start/DECISIONS.md) for conflicts.

---

## Vision and product structure
<sub>Source: nexaverse-accommodation-consolidated-architecture.md, lines 1–164</sub>

## Consolidated Product and Engineering Architecture

### Student Accommodation Platform with Nexaverse Service and Opportunity Marketplace

**Document type:** Product architecture, technical specification and AI implementation instructions

**Version:** V1 foundation

**Development approach:** Inspect existing system → establish core platform → integrate Nexaverse → test unified experience.

---

### 1. Product Vision

#### 1.1 The bigger idea

This project brings together two related but distinct ideas.

The first is a student accommodation platform that organises accommodation discovery, landlord registration, room allocation, tenancy records and rental management.

The second is Nexaverse, an opportunity network designed to connect people with skills to individuals and organisations that need those skills.

The opportunity network is the additional concept being introduced into the existing accommodation platform.

The reasoning is straightforward:

A large percentage of students live off campus. They will have a reason to visit the platform when searching for accommodation, managing their tenancy, checking rental information or interacting with landlords.

Landlords will also have a reason to participate.

This creates an opportunity to establish a platform with an existing community rather than starting a new service marketplace and independently struggling to attract users.

The intention is to use that existing community to make skills, services and opportunities more accessible.

The accommodation platform creates the initial distribution channel. Nexaverse creates additional value from the community already present on that platform.

#### 1.2 The problem Nexaverse addresses

There are people with practical skills who struggle to find consistent customers and income opportunities.

There are also students, landlords and other members of the community who need services but do not know where to find reliable people to provide them.

Examples include:

- Electrical technicians.
- Plumbers.
- Electricians.
- Phone and computer repair technicians.
- Graphic designers.
- Photographers.
- Tailors and fashion designers.
- Cleaners.
- Painters.
- Carpenters.
- Caterers.
- Tutors.
- Mechanics.
- Other skilled service providers.

The problem is not necessarily the absence of skilled people or demand. It is the friction between them.

Nexaverse aims to reduce that friction by making it easier to discover skilled people, understand what they offer, inspect their work and contact or book them.

The long-term vision is broader than a list of technicians. It is a system through which skills can meet real demand and create sustainable opportunities.

---

### 2. Product Structure

The platform should have three principal product areas.

#### 2.1 Core Accommodation Platform

This is the existing product being inspected and developed.

Its responsibilities include:

- Student registration.
- Landlord registration.
- Property documentation.
- Property and room identification.
- Accommodation discovery.
- Existing occupant registration.
- Room availability.
- Booking and rental management.
- Tenancy records.
- Payments and renewals.
- Property verification.
- Dispute management.
- Administrative and SUG operations.

The accommodation platform must remain fully usable independently of Nexaverse.

#### 2.2 Nexaverse Service Marketplace

This is the primary new addition.

It enables individuals to register as service providers, build basic professional profiles and make their services discoverable to students, landlords and other users.

**Users can:**

- Browse services.
- Search by service category.
- Filter by location and other basic criteria.
- View service providers.
- Inspect portfolios and experience.
- View provider profiles.
- Submit service booking requests.
- Contact providers through the platform's approved contact methods.
- View booking status.

**Service providers can:**

- Register.
- Verify their identity.
- Link their location.
- Create service profiles.
- Add multiple services.
- Upload portfolio images.
- Describe their experience.
- Provide contact information.
- Receive booking requests.
- Track profile views and booking activity.

This is the primary focus of the Nexaverse integration in V1.

#### 2.3 General Marketplace

A lightweight marketplace area should exist as a separate module.

It is intended for basic listings of products or items offered by members of the community.

For V1, it should be deliberately simple:

- Product or item name.
- Description.
- Images.
- Price.
- Seller information.
- Location.
- Availability.
- Contact or enquiry action.

It should not become a complex e-commerce system.

Do not implement shopping carts, inventory automation, delivery logistics, complex checkout or multi-vendor payment settlement in V1.

#### 2.4 Administrator Announcements and Featured Listings

The platform should also support a small administrative marketplace or notice area.

This allows authorised administrators to publish:

- Featured items.
- Community announcements.
- Opportunities.
- Sponsored listings.
- Important notices.
- Approved service or product promotions.

These are administrator-managed posts, not a separate complicated marketplace engine.

---
