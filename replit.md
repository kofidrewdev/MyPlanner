# My Events - Event Planning Platform

## Overview
A professional SaaS event planning and coordination platform for planners managing multiple events of any type (weddings, birthdays, corporate events, baby showers, galas, conferences, etc.). Built with an elegant design system using a blush/gold/ivory palette.

## Tech Stack
- **Frontend**: React + TypeScript, Wouter (routing), TanStack Query, Tailwind CSS, Shadcn UI
- **Backend**: Express.js, Node.js
- **Database**: PostgreSQL with Drizzle ORM
- **Auth**: bcrypt (password hashing), express-session + connect-pg-simple (sessions stored in PostgreSQL)
- **Fonts**: Playfair Display (headings), Inter (body)

## Architecture
- `shared/schema.ts` - Data models: users, couples (with eventType, eventLanguage, userId FK), sections, payments, guests, timelineItems, seatingTables, reminders, moodboardPhotos, menuSections, menuItems, vendors. Also exports `EVENT_TYPES` list, `SUPPORTED_LANGUAGES` list, `EventType`/`SupportedLanguage` types, and `getEventDisplayName()` helper.
- `server/auth.ts` - Authentication routes (register/login/logout/me) and `requireAuth` middleware
- `server/routes.ts` - REST API endpoints prefixed with `/api`, with ownership-checked authorization on all couple-scoped routes
- `server/storage.ts` - Database storage layer using Drizzle (with transactional couple creation, user CRUD, userId-filtered queries)
- `server/cleanup.ts` - Background cleanup scheduler: auto-archives events 7 days after event date, permanently deletes after 1-year retention
- `client/src/lib/auth.tsx` - AuthProvider context with login/register/logout functions, useAuth hook
- `client/src/pages/auth.tsx` - Authentication page with Sign In / Create Account tabs
- `client/src/pages/` - Page components for each route

## Key Routes
- `/auth` - Authentication page (Sign In / Create Account)
- `/` - Redirects to /home (authenticated) or /auth (unauthenticated)
- `/home` - Planner home with couple cards + post-wedding notifications
- `/couple/:id` - Couple hub with section grid + couple reminders
- `/couple/:coupleId/section/:sectionId` - Financial section detail
- `/couple/:coupleId/guests` - Guest list management (with RSVP link sharing)
- `/couple/:coupleId/timeline` - Event timeline
- `/couple/:coupleId/budget` - Budget overview
- `/couple/:coupleId/spreadsheet` - Financial overview spreadsheet
- `/couple/:coupleId/seating` - Seating plan with auto-assignment
- `/couple/:coupleId/moodboard` - Photo collage mood board (up to 30 photos)
- `/couple/:coupleId/menu` - Menu builder with section/item CRUD, reorder, and elegant preview
- `/couple/:coupleId/vendors` - Vendor management with search, category/status filters, CRUD
- `/couple/:coupleId/rsvp-builder` - RSVP form builder/customiser for planners
- `/rsvp/:accessCode` - Public RSVP registration page for invitees (configurable fields, botanical design)
- `/view/:viewCode` - Read-only couple view page (couple can view progress and leave reminders)

## Features
- **Auto Section Creation**: When a couple is created, ALL 14 default sections are automatically created (budget, financial, guests, timeline, decor, seatingplan, photographer, videographer, music, location, catering, moodboard, menu, vendors) in a single database transaction
- **Vendor Management**: Unified vendor system with 46 categories (Photography, DJ, Venue, Catering, etc.). Each vendor tracks: name, category, contact, email, phone, website, address, contract signed, deposit paid, total cost, notes, status (Booked/Pending/Researching). Vendors page has instant search (by name, category, contact), category filter, status filter. Vendor expenses shown in Financial Overview spreadsheet with totals. Hub shows each vendor as its own card (name, category, status badge, cost, contact info). "Add Card" dialog has "Add Vendor" option for quick vendor creation (name + category). The old summary "Vendors" section is hidden from the grid.
- **Menu Builder**: Create menu sections (Mains, Sides, Dessert, Drinks, or custom) with items (name, description, optional price). Sections have explicit `sectionType` field (mains/sides/dessert/drinks/other). Couple initials toggle for elegant preview. Menu preview redesigned with dark teal background (#1a2a2a), gold (#c9a96e) accents and cream (#e8ddd0) text. Double border frame, decorative gold diamond dividers, couple names in Playfair Display italic at top, "MENU" heading in cream uppercase, section titles in gold, optional initials in gold circles at bottom.
- **RSVP Meal Selection (Dynamic)**: Fully dynamic menu system — ALL categories and items created by planners via Menu Builder. No hardcoded meals. Each menu section has `maxSelections` (default 1): 1 = radio-style single choice, >1 = multi-select with limit enforcement. Soft validation shown when max exceeded. Items support optional `dietaryTag` (e.g. V, VG, GF). RSVP selections saved to `rsvpMenuSelections` table (guestId, coupleId, menuSectionId, menuItemId) instead of text fields. Custom circular gold checkboxes with smooth transitions. Menu Builder exposes max selections control and dietary tag fields per category/item.
- **Moodboard**: Photo collage with up to 30 photos per event. Client-side image resizing before upload (base64). Masonry/columns layout. Per-photo descriptions/notes. Visible in planner's moodboard page and read-only couple view.
- **Guest Stats**: Total coming (including plus-ones), confirmed, yet to confirm, declined
- **Guest Relationships**: Guests can specify their relationship (Guest of Bride/Groom, School Friend, Family, Colleague, University Friend, Neighbour, Other)
- **Two Shareable Links per Event**:
  - **Couple View Link** (`/view/:viewCode`): Read-only view for the couple to see planning progress, vendor details, financials, timeline, and guest summary. Couple can leave reminders for the planner but cannot edit anything.
  - **RSVP Invitation Link** (`/rsvp/:accessCode`): For guests to RSVP. Form is configurable via the RSVP Builder — planner can set deadline, title, custom message/rules, and toggle fields (phone, email, meal, dietary, plus-ones, relationship, decline option). Guest-facing page has botanical header design with "Rsvp" script, Yes/No attendance, and First/Last name fields.
- **Create Link**: On the home page, each couple card has a "Create Link" option in the dropdown menu that shows both links (couple view + RSVP)
- **Reminders**: Couples can send reminders to their planner via the couple view page. Planners see these reminders on the couple hub and can mark them as resolved or delete them.
- **Timeline Template**: "Template" button loads a 20-item wedding day schedule (Gate Open 10:00 → All Out 23:30) with phase headers (RECEPTION/DINNER highlighted in amber). Items are fully editable after loading. Warning shown if items already exist.
- **Financial Overview Edit Mode**: "Edit" button toggles Excel-like inline editing — click any cell (section title, vendor, cost, payment label/amount) to edit in-place. Add new payment rows per section, toggle paid/unpaid, delete payments. Escape cancels without saving, Enter/blur saves. Validation prevents negative or invalid amounts. Add Row creates new custom sections. Add Column adds session-only custom columns.
- **Multilingual Smart Import System**: Import button on Financial Overview navigates to `/couple/:coupleId/import` — a full-page wizard supporting PDF (pdfjs-dist), Word (.docx via mammoth), text files, and pasted notes. Multilingual parsing engine (`client/src/lib/import-parser.ts`) supports 6 languages (en, it, es, fr, de, pt) + auto-detect. Language override selector in wizard header (pre-filled from event's `eventLanguage` setting). Content is parsed and categorized into: vendors (with financial data — deposits, balances, paid status, currency amounts), hotels (with clickable URLs), reminders/checklists, guests, timeline, and general notes. Vendor cards show extracted name, service category badge, amounts, deposit/balance/paid indicators. Hotel cards show clickable "View Hotel" links. Fuzzy duplicate detection warns of possible duplicates. Items matched against existing vendors/sections/guests (update vs create). UI labels localized via `client/src/lib/i18n-labels.ts`. Preview screen with per-item checkboxes and action dropdowns before confirmation. Import creates vendors, budget sections with payments, guests, timeline items, and reminders via API. All sections sync after import.
- **Financial Overview Export**: Share button exports to PDF (jspdf + jspdf-autotable) or Word (.docx via docx library). Unsaved custom column warning shown when navigating away.
- **Seating Plan**: Create tables, auto-assign confirmed guests, manually add/remove guests from tables (plus-ones accounted for in capacity)
- **Budget card** is sorted first (sortOrder=0) in the section grid
- **Post-Wedding Notifications**: After an event date passes, a notification banner appears on the home page informing the planner the event will be auto-archived in 7 days
- **Soft Delete & Data Retention**: Archived events keep data for 1 year, then are permanently deleted by the cleanup scheduler (runs every 12 hours)
- **Terms & Data Retention Policy**: Disclaimer/contract shown when creating a new event, must be accepted before creation. Explains the 1-year data retention policy.
- **Authentication**: Email/password auth with bcrypt hashing (12 rounds). Sessions stored in PostgreSQL via connect-pg-simple (30-day cookie). Auth page with Sign In / Create Account tabs, password visibility toggle, form validation. AuthProvider context wraps the app. All planner routes protected; public routes (/rsvp/:code, /view/:code) remain accessible without auth. All couple-scoped API routes enforce ownership verification (users can only access their own events). User menu in home page header with avatar initial, name, email, and sign-out option.

- **Currency Detection & Formatting**: Automatic locale-based currency detection via `navigator.language`. Supports 23 currencies (USD, GBP, EUR, NGN, CAD, AUD, INR, ZAR, KES, GHS, JPY, CNY, BRL, MXN, SEK, NOK, DKK, CHF, AED, SGD, NZD, PLN, TRY). Currency preference stored in localStorage (`myevents_currency`). Manual override dropdown in home page header. All money values formatted via `Intl.NumberFormat` through shared `useCurrency()` hook from `client/src/lib/currency.tsx`. Raw numeric values stored in database — no conversion when switching currencies.

## Design System
- Background: Soft blush (#F6E9E7 tones)
- Cards: White/ivory
- Primary/Accents: Gold (#C6A769 / hsl 38 65% 50%)
- Rounded corners: 16-20px (rounded-2xl)
- Soft shadows, clean spacing, premium SaaS feel

## Data Flow
- Financial sections (location, catering, photographer, videographer, decor, music) track vendors (name, email, phone) and payments. Contact info shown directly on hub cards with clickable tel:/mailto: links
- Non-financial sections (guests, timeline, budget, mood board, seating plan, financial) have specialized UIs
- Couples table has accessCode (for RSVP), coupleViewCode (for couple view), archivedAt and deleteAfter timestamps
- Guests table has email, phone, plusOnes, relationship, dietaryNotes, registeredViaLink, tableId, selectedMain, selectedSides, selectedDessert fields
- MenuSections table tracks section title, sectionType (mains/sides/dessert/drinks/other), maxSelections (default 1), and sort order per couple
- MenuItems table tracks item name, description, optional dietaryTag, optional price, and sort order per menu section
- RsvpMenuSelections table stores guest menu choices (guestId, coupleId, menuSectionId, menuItemId) — replaces old text-based selectedMain/selectedSides/selectedDessert
- Reminders table has message, fromCouple, resolved fields for couple-to-planner communication
- SeatingTables table tracks table names, maxSeats, and sort order per couple
- Vendors table tracks vendorName, category (46 options), contactName, email, phone, website, address, contractSigned, depositPaid, totalCost, notes, status per couple
- Financial totals calculated as max(estimatedCost, totalFromPayments) to ensure payments always reflected; vendor totalCost added to overall totals

## Event Lifecycle
1. Planner creates couple (accepts terms) → all sections auto-created, accessCode + coupleViewCode generated
2. Planning phase: manage sections, guests, payments, etc.
3. Planner shares Couple View Link with couple, RSVP Link with guests
4. Event date passes → notification banner appears on home page
5. 7 days after event → auto-archived (or planner can archive early)
6. 1 year after archival → permanently deleted by cleanup scheduler
