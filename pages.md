# UrbanFix - Complete Page Structure & Flow

> **Total Pages: 32** | Dual-Panel Marketplace | Fiverr-Inspired Design | AI-Powered Matching

---

## Page Overview by User Role

| Role | Pages | Primary Flow |
|------|-------|--------------|
| **Public** | 5 | Landing → Browse → Login/Register |
| **Homeowner** | 12 | Search → AI Match → Book → Review |
| **Service Provider** | 10 | Dashboard → Create Gig → Manage Bookings → Report |
| **Administrator** | 5 | Verify Providers → Moderate → Analytics |

---

## 1. PUBLIC PAGES (5 pages)

### 1.1 Landing / Home Page
- **Path:** `/`
- **File:** `core/templates/core/landing.html`
- **Purpose:** Platform introduction, hero section with Unsplash images, dual CTA (Find Services / Become Provider), service categories preview
- **Flow:** → Login/Register or Browse Services

### 1.2 Browse Services (Public)
- **Path:** `/services/`
- **File:** `gigs/templates/gigs/browse.html`
- **Purpose:** Public gig listing with categories (Mobile Repair, AC Service, Plumbing), filter by category, view gig cards
- **Flow:** → Gig Detail (login required to book)

### 1.3 Login Page
- **Path:** `/login/`
- **File:** `accounts/templates/accounts/login.html`
- **Purpose:** Dual login: **Google Sign-In** (homeowners) | **Email/Password** (providers)
- **Flow:** → Homeowner Dashboard or Provider Dashboard

### 1.4 Register - Homeowner
- **Path:** `/register/homeowner/`
- **File:** `accounts/templates/accounts/register_homeowner.html`
- **Purpose:** Quick signup via Google OAuth only
- **Flow:** → Complete Profile → Homeowner Dashboard

### 1.5 Register - Service Provider
- **Path:** `/register/provider/`
- **File:** `accounts/templates/accounts/register_provider.html`
- **Purpose:** Full registration: business name, contact, service categories, verification docs
- **Flow:** → Pending Verification → Provider Dashboard (after approval)

---

## 2. HOMEOWNER PAGES (12 pages)

### 2.1 Homeowner Dashboard
- **Path:** `/homeowner/`
- **File:** `core/templates/homeowner/dashboard.html`
- **Purpose:** Quick search, recent bookings, saved gigs, AI search shortcut
- **Flow:** → AI Search | View Bookings | Profile

### 2.2 AI-Enhanced Service Search
- **Path:** `/homeowner/search/`
- **File:** `search/templates/search/ai_search.html`
- **Purpose:** Category select, filters (budget, location, rating), **AI description form** - "Describe your service need in detail"
- **Flow:** → Submit to Gemini → AI Search Results

### 2.3 AI Search Results
- **Path:** `/homeowner/search/results/`
- **File:** `search/templates/search/ai_results.html`
- **Purpose:** Display **3-4 optimal gig recommendations** with confidence scores, provider info, pricing
- **Flow:** → Gig Detail | Refine Search

### 2.4 Gig Detail (Homeowner View)
- **Path:** `/gig/<slug>/`
- **File:** `gigs/templates/gigs/gig_detail.html`
- **Purpose:** Full gig view: title, description, pricing tiers (Basic/Standard/Premium), gallery, FAQ, provider profile, "Book Now" CTA
- **Flow:** → Create Booking

### 2.5 Create Booking
- **Path:** `/booking/create/<gig_id>/`
- **File:** `bookings/templates/bookings/create_booking.html`
- **Purpose:** Select tier, date/time, address, problem description, confirm
- **Flow:** → Booking Confirmation

### 2.6 Booking Confirmation
- **Path:** `/booking/<id>/confirm/`
- **File:** `bookings/templates/bookings/booking_confirm.html`
- **Purpose:** Booking summary, status "Requested", next steps
- **Flow:** → My Bookings

### 2.7 My Bookings
- **Path:** `/homeowner/bookings/`
- **File:** `bookings/templates/bookings/my_bookings.html`
- **Purpose:** Tabs: Active | Completed | Cancelled, booking cards with status
- **Flow:** → Booking Detail | Service Report

### 2.8 Booking Detail (Homeowner)
- **Path:** `/booking/<id>/`
- **File:** `bookings/templates/bookings/booking_detail.html`
- **Purpose:** Status timeline, provider info, service details, inspection notes, **Service Report** (when completed)
- **Flow:** → View Report | Add Review

### 2.9 Service Report View (Homeowner)
- **Path:** `/booking/<id>/report/`
- **File:** `reports/templates/reports/report_view.html`
- **Purpose:** Itemized parts, labor hours, total cost, **Approve** button
- **Flow:** → Approve → Add Review

### 2.10 Add Review
- **Path:** `/booking/<id>/review/`
- **File:** `core/templates/core/review_form.html`
- **Purpose:** Star rating (1-5), review text, submit
- **Flow:** → Booking Detail (completed)

### 2.11 Homeowner Profile
- **Path:** `/homeowner/profile/`
- **File:** `accounts/templates/accounts/homeowner_profile.html`
- **Purpose:** Name, default address, preferences, booking history summary
- **Flow:** → Edit Profile

### 2.12 Saved / Favorites
- **Path:** `/homeowner/saved/`
- **File:** `gigs/templates/gigs/saved_gigs.html`
- **Purpose:** List of favorited gigs for quick access
- **Flow:** → Gig Detail

---

## 3. SERVICE PROVIDER PAGES (10 pages)

### 3.1 Provider Dashboard
- **Path:** `/provider/`
- **File:** `core/templates/provider/dashboard.html`
- **Purpose:** Gigs summary, active bookings, performance stats (impressions, clicks, orders), "Create New Gig" CTA
- **Flow:** → Gig Management | Create Gig

### 3.2 Gig Management (List)
- **Path:** `/provider/gigs/`
- **File:** `gigs/templates/gigs/provider_gig_list.html`
- **Purpose:** Tabs: Active | Draft | Paused | Pending, gig cards with metrics (impressions, clicks, orders, cancellations)
- **Flow:** → Create Gig | Edit Gig | Gig Actions (Preview, Edit, Pause, Share, Delete)

### 3.3 Create Gig - Step 1: Overview
- **Path:** `/provider/gig/create/` (step 1)
- **File:** `gigs/templates/gigs/gig_create_overview.html`
- **Purpose:** Gig title, category, subcategory, search tags (5 max), character limits
- **Flow:** → Step 2: Pricing

### 3.4 Create Gig - Step 2: Pricing
- **Path:** `/provider/gig/create/pricing/`
- **File:** `gigs/templates/gigs/gig_create_pricing.html`
- **Purpose:** Basic/Standard/Premium tiers: package name, description, delivery time, hours of work, revisions, **price**
- **Flow:** → Add Extra Services (additional hours, extra fast delivery) → Step 3

### 3.5 Create Gig - Step 3: Description & FAQ
- **Path:** `/provider/gig/create/description/`
- **File:** `gigs/templates/gigs/gig_create_description.html`
- **Purpose:** Rich text description, "My Services Include" bullets, FAQ accordion (+ Add FAQ)
- **Flow:** → Step 4: Requirements

### 3.6 Create Gig - Step 4: Requirements
- **Path:** `/provider/gig/create/requirements/`
- **File:** `gigs/templates/gigs/gig_create_requirements.html`
- **Purpose:** What provider needs from homeowner (e.g., device info, access details)
- **Flow:** → Step 5: Gallery

### 3.7 Create Gig - Step 5: Gallery
- **Path:** `/provider/gig/create/gallery/`
- **File:** `gigs/templates/gigs/gig_create_gallery.html`
- **Purpose:** Upload up to 3 images (drag & drop), video (1, <75s, <50MB)
- **Flow:** → Step 6: Publish

### 3.8 Create Gig - Step 6: Publish
- **Path:** `/provider/gig/create/publish/`
- **File:** `gigs/templates/gigs/gig_create_publish.html`
- **Purpose:** Final review, publish or save as draft
- **Flow:** → Gig Management (Active/Draft)

### 3.9 Provider Bookings
- **Path:** `/provider/bookings/`
- **File:** `bookings/templates/bookings/provider_bookings.html`
- **Purpose:** Tabs: Pending | Accepted | In Progress | Completed, accept/decline, schedule inspection
- **Flow:** → Booking Detail | Create Report

### 3.10 Service Report Creation (Provider)
- **Path:** `/provider/booking/<id>/report/`
- **File:** `reports/templates/reports/report_create.html`
- **Purpose:** Add parts (name, quantity, cost), labor hours, labor rate, additional materials, notes, generate total
- **Flow:** → Submit → Homeowner Approval

### 3.11 Provider Profile
- **Path:** `/provider/profile/`
- **File:** `accounts/templates/accounts/provider_profile.html`
- **Purpose:** Business name, contact, service areas, availability schedule, verification status
- **Flow:** → Edit Profile

### 3.12 Edit Gig
- **Path:** `/provider/gig/<id>/edit/`
- **File:** `gigs/templates/gigs/gig_edit.html`
- **Purpose:** Multi-step edit (same steps as create), inline or step-by-step
- **Flow:** → Gig Management

---

## 4. ADMINISTRATOR PAGES (5 pages)

### 4.1 Admin Dashboard
- **Path:** `/admin/urbanfix/` (custom)
- **File:** `admin/templates/admin/dashboard.html`
- **Purpose:** Provider verification queue, content moderation, system stats
- **Flow:** → Verification | Moderation | Analytics

### 4.2 Provider Verification
- **Path:** `/admin/verification/`
- **File:** `admin/templates/admin/verification.html`
- **Purpose:** List pending providers, approve/reject with notes
- **Flow:** → Provider Detail

### 4.3 Content Moderation
- **Path:** `/admin/moderation/`
- **File:** `admin/templates/admin/moderation.html`
- **Purpose:** Flagged gigs, reviews, reports
- **Flow:** → Approve/Remove

### 4.4 Analytics Overview
- **Path:** `/admin/analytics/`
- **File:** `admin/templates/admin/analytics.html`
- **Purpose:** Platform metrics, gig performance, booking trends
- **Flow:** → Export/Reports

### 4.5 Django Admin (Default)
- **Path:** `/admin/`
- **File:** Django built-in
- **Purpose:** Full CRUD for all models, user management
- **Flow:** Standard Django admin

---

## 5. SHARED / COMPONENTS

| Component | Usage |
|-----------|-------|
| **Base Template** | `base.html` - Nav, footer, Unsplash hero/decoration |
| **Navbar** | Role-based: Homeowner / Provider / Public |
| **Gig Card** | Reusable in browse, search results, saved |
| **Booking Card** | Reusable in my bookings, provider bookings |
| **Progress Stepper** | Gig creation steps (1→2→3→4→5→6) |
| **404 / 500** | Error pages with branded design |

---

## 6. PAGE FLOW DIAGRAM (Simplified)

```
LANDING
   ├── Browse Services (public)
   │      └── Gig Detail → Login to Book
   ├── Login
   │      ├── Homeowner (Google) → Homeowner Dashboard
   │      └── Provider (Email) → Provider Dashboard
   └── Register
          ├── Homeowner (Google) → Dashboard
          └── Provider (Form) → Pending → Dashboard

HOMEOWNER FLOW:
Dashboard → AI Search → Describe Need → AI Results (3-4 gigs) → Gig Detail
   → Create Booking → My Bookings → Booking Detail → View Report → Approve → Review

PROVIDER FLOW:
Dashboard → Create Gig (6 steps) → Gig Management
   → Provider Bookings → Accept → Schedule → Complete → Create Report
   → Submit Report → Homeowner Approves
```

---

## 7. FILE STRUCTURE (Templates)

```
templates/
├── base.html
├── components/
│   ├── navbar.html
│   ├── footer.html
│   ├── gig_card.html
│   └── booking_card.html
├── core/
│   ├── landing.html
│   ├── homeowner/
│   │   └── dashboard.html
│   ├── provider/
│   │   └── dashboard.html
│   └── review_form.html
├── accounts/
│   ├── login.html
│   ├── register_homeowner.html
│   ├── register_provider.html
│   ├── homeowner_profile.html
│   └── provider_profile.html
├── gigs/
│   ├── browse.html
│   ├── gig_detail.html
│   ├── saved_gigs.html
│   ├── provider_gig_list.html
│   ├── gig_create_overview.html
│   ├── gig_create_pricing.html
│   ├── gig_create_description.html
│   ├── gig_create_requirements.html
│   ├── gig_create_gallery.html
│   ├── gig_create_publish.html
│   └── gig_edit.html
├── search/
│   ├── ai_search.html
│   └── ai_results.html
├── bookings/
│   ├── create_booking.html
│   ├── booking_confirm.html
│   ├── my_bookings.html
│   ├── booking_detail.html
│   └── provider_bookings.html
├── reports/
│   ├── report_view.html
│   └── report_create.html
└── admin/
    ├── dashboard.html
    ├── verification.html
    ├── moderation.html
    └── analytics.html
```

---

## 8. DESIGN NOTES (Fiverr-Inspired)

- **Color Palette:** Primary green accent (#1DBF73), clean white/grey backgrounds, dark text
- **Typography:** Sans-serif, clear hierarchy (headings, labels, body)
- **Layout:** Generous whitespace, card-based sections, sidebar tips (gig creation)
- **Progress:** Numbered stepper (1 > 2 > 3 > 4 > 5 > 6) for multi-step forms
- **Images:** Unsplash for hero sections, category banners, gig placeholders, decorative elements
- **Responsive:** Mobile-first, works on all devices via responsive CSS

---

**Document Version:** 1.0 | **Last Updated:** 2025-02-01 | **Project:** UrbanFix
