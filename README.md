# AquaAssist Backend

Pool service management platform. Build a modern frontend dashboard for this backend.

## Brand

- **Name**: AquaAssist
- **Tagline**: "Dive into Easier Pool Service"
- **Primary Color**: #00A0E9 (aqua blue)
- **Secondary Color**: #64748B (slate gray)
- **Target User**: Independent pool service professionals and small teams

## Terminology

**IMPORTANT: Use these industry-specific terms in all UI:**

| Generic Term | Use This Instead |
|--------------|------------------|
| Booking | Service Visit |
| Appointment | Service Visit |
| Client | Pool Owner |
| Customer | Pool Owner |
| Worker | Technician (or "Tech") |
| Staff | Technician |
| Report | Service Log |
| Notes | Service Log |

## Tech Stack

- **Framework**: Next.js 14 + TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **API**: tRPC for type-safe API calls
- **Auth**: NextAuth.js with Google OAuth
- **Payments**: Stripe (subscriptions + Connect)
- **Email**: Resend
- **UI**: Tailwind CSS + shadcn/ui

## Dashboard Pages to Build

### /dashboard (Overview)

**Stats Cards (top row):**
- Today's Service Visits (number with status breakdown)
- Pools Serviced This Week (number with completion %)
- Revenue This Month (currency)
- Past-Due Invoices (count + total amount)

**Quick Actions:**
- "Start Today's Route" button
- "Add Pool Owner" button
- "Create Invoice" button

**Today's Schedule Preview:**
- List of upcoming visits with pool owner name, address, service type
- Status indicator (scheduled, en route, in progress)

---

### /dashboard/schedule (Calendar View)

**Week View Calendar:**
- Show all service visits as blocks
- Color coding by status:
  - Blue = Scheduled
  - Yellow = En Route / In Progress
  - Green = Completed
  - Gray = Skipped
  - Red = Cancelled

**Filters:**
- By technician (dropdown)
- By service type (dropdown)

**Click Visit:**
- Opens slide-over with visit details
- Quick actions: Start, Complete, Skip, Reschedule

---

### /dashboard/route (Today's Route - Mobile Optimized)

**Header:**
- Current technician name
- Route progress: "3 of 8 stops completed"
- Total estimated time remaining

**Map View:**
- Show all stops as numbered pins
- Optimized route line connecting them
- Current location indicator

**Stop List (below map):**
Each stop card shows:
- Stop number
- Pool owner name
- Address
- Pool type badge (Inground, Spa, Saltwater)
- Gate code (if exists)
- Service type
- Estimated time

**Swipe Actions:**
- Swipe right to mark "Arrived"
- Swipe left to "Skip" (prompts for reason)

**Complete Stop Button:**
- Opens service log form

---

### /dashboard/pool-owners (Client Management)

**Table Columns:**
- Name (first + last)
- Pools count
- Last Service date
- Balance Due (red if > 0)
- Status (Active/Inactive)

**Actions:**
- Search by name, email, phone
- Filter by: Has Balance, Active/Inactive
- Bulk actions: Send invoices, Export

**Click Row → Pool Owner Detail:**
- Contact info (email, phone, address)
- All pools with details
- Service history (recent visits)
- Invoices list with payment status
- Balance summary

**Add Pool Owner Form:**
- First name, Last name
- Email, Phone
- Address
- Notes
- Source (how they found you)

---

### /dashboard/pools (Pool Directory)

**Table Columns:**
- Address
- Pool Owner name
- Type badge (Inground, Above Ground, Spa, Saltwater)
- Surface (Plaster, Vinyl, Fiberglass)
- Last Service date
- Next Service date
- Issues (flag if any)

**Click Row → Pool Detail:**

**Header:**
- Pool name + type badge
- Pool owner name (link)
- Address with map link

**Equipment Section:**
- Pump, Filter, Heater details
- Installation dates
- Warranty info

**Access Info:**
- Gate code
- Access notes
- Photo of gate/entrance

**Chemical History Chart:**
- Line chart showing pH, chlorine, alkalinity over time
- Ideal range shaded

**Service History:**
- Recent service logs with readings
- Before/after photos

**Edit Pool Form:**
- Name, Type, Surface
- Volume (gallons)
- Equipment details (JSON)
- Gate code, Access notes
- Service day, Frequency

---

### /dashboard/service-logs (Proof of Service)

**Recent Logs List:**
Each card shows:
- Date + Time completed
- Pool owner name + address
- Technician who completed
- Thumbnail of after photo
- Key readings: pH, Chlorine

**Filters:**
- By pool
- By technician
- Date range

**Click Log → Full Detail:**

**Readings Section:**
- pH level (with ideal range indicator)
- Free chlorine (ppm)
- Combined chlorine (ppm)
- Alkalinity (ppm)
- Calcium hardness (ppm)
- Cyanuric acid (ppm)
- Salt level (for salt pools)
- Water temperature
- LSI Index (calculated)

**Chemicals Added:**
- Table: Type, Product, Amount, Unit

**Tasks Completed:**
- Checklist showing what was done

**Photos:**
- Before photos gallery
- After photos gallery

**Notes:**
- Tech notes
- Issues found (highlighted if present)

**Actions:**
- Email to customer button
- Export as PDF

---

### /dashboard/invoices (Billing)

**Stats Bar:**
- Total Outstanding
- Total Overdue
- Collected This Month

**Table Columns:**
- Invoice # (reference)
- Pool Owner name
- Period (date range)
- Amount
- Status badge (Draft, Sent, Viewed, Paid, Overdue)
- Due Date (red if past)

**Filters:**
- Status dropdown
- Date range

**Bulk Actions:**
- Send selected
- Mark as paid
- Export

**Click Invoice → Detail:**
- Invoice header with business logo
- Pool owner info
- Line items table
- Subtotal, Tax, Total
- Payment status
- Action buttons: Send, Mark Paid, Download PDF

**Generate Invoices Button:**
- Opens modal to generate monthly invoices
- Select period
- Select customers (or all)
- Preview before creating

---

### /dashboard/technicians (Team)

**Table Columns:**
- Photo + Name
- Phone, Email
- Today's Stops (assigned count)
- Completed today
- Current Location (map pin icon)
- CPO Certified badge

**Click Row → Technician Detail:**
- Profile info
- Certifications with expiration dates
- Performance stats
- Schedule for the week
- Recent routes

**Add Technician Form:**
- Name
- Phone, Email
- Photo upload
- CPO/AFO certification + expiration

**Dispatch View (icon toggle):**
- Map showing all technician locations
- Color by status (idle, en route, at stop)

---

### /dashboard/reports

**Date Range Selector**

**Revenue Chart:**
- Bar chart by month
- Show collected vs outstanding

**Visits by Service Type:**
- Pie chart: Weekly, Biweekly, Repair, Opening, Closing

**Chemical Usage Trends:**
- Line chart of average chlorine added per visit
- Compare to previous period

**Technician Productivity:**
- Table: Tech name, Visits completed, Avg time per visit, Miles driven

**Lead Conversion Funnel:**
- Funnel chart: New → Contacted → Quoted → Won

---

### /dashboard/leads

**Kanban Board View:**
Columns: NEW | CONTACTED | QUOTED | QUALIFIED | WON | LOST

**Each Card:**
- Name
- Email, Phone
- Pool type interest
- Days since created
- Quoted amount (if quoted)

**Drag to Move Status**

**Click Card → Lead Detail:**
- Full contact info
- Pool info from form
- Message/inquiry
- Follow-up date
- Assigned to
- Quote history

**Add Lead Form:**
- Name, Email, Phone
- Address
- Pool type, Pool size
- Message
- Source dropdown

---

### /dashboard/website (Marketing Site Builder)

**Preview Panel:**
- Live preview of marketing site
- Toggle mobile/desktop

**Settings Panel:**

**Branding:**
- Logo upload
- Primary color picker
- Tagline input

**Hero Section:**
- Headline text
- Subheadline text
- CTA button text

**About Section:**
- About text (rich text)

**Service Areas:**
- Tags input for cities/neighborhoods

**Features:**
- Toggle: Show pricing
- Toggle: Show testimonials
- Toggle: Enable lead form

**Theme Selector:**
- Grid of theme thumbnails

**Domain:**
- Custom domain input
- DNS instructions
- Verification status

**Publish Button** (prominent)

---

### /dashboard/settings

**Tabs:**

**Business:**
- Business name
- Address
- Phone, Email
- Timezone
- Currency

**Billing:**
- Current plan display
- Upgrade button
- Payment method
- Billing history

**Notifications:**
- Email preferences
- SMS preferences
- Daily summary toggle

**Integrations:**
- QuickBooks connect
- Stripe connect status
- Other integrations

---

## Data Structures (TypeScript Interfaces)

```typescript
// Pool Owner (Customer)
interface PoolOwner {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  phone?: string;
  address?: {
    street: string;
    city: string;
    state: string;
    zip: string;
  };
  pools: Pool[];
  balanceDue: number; // cents
  createdAt: Date;
}

// Pool
interface Pool {
  id: string;
  name: string;
  type: 'INGROUND' | 'ABOVE_GROUND' | 'SPA' | 'SALTWATER';
  volume?: number; // gallons
  surface?: 'PLASTER' | 'VINYL' | 'FIBERGLASS' | 'TILE' | 'PEBBLE';
  equipment?: {
    pump?: string;
    filter?: string;
    heater?: string;
  };
  address: {
    street: string;
    city: string;
    state: string;
    zip: string;
    lat?: number;
    lng?: number;
  };
  gateCode?: string;
  accessNotes?: string;
  serviceDay?: string;
  serviceFrequency: 'WEEKLY' | 'BIWEEKLY' | 'MONTHLY';
  owner: PoolOwner;
}

// Service Visit
interface ServiceVisit {
  id: string;
  reference: string; // SV-2024-001234
  pool: Pool;
  service: Service;
  technician?: Technician;
  scheduledDate: Date;
  scheduledTime?: string;
  status: 'SCHEDULED' | 'EN_ROUTE' | 'IN_PROGRESS' | 'COMPLETED' | 'SKIPPED' | 'CANCELLED';
  arrivedAt?: Date;
  completedAt?: Date;
  skippedReason?: string;
  totalCents: number;
  serviceLog?: ServiceLog;
}

// Service Log
interface ServiceLog {
  id: string;
  // Water Chemistry
  phLevel?: number;
  chlorineLevel?: number;
  alkalinity?: number;
  calciumHardness?: number;
  cyanuricAcid?: number;
  saltLevel?: number;
  waterTemp?: number;
  lsiIndex?: number;
  // Chemicals Added
  chemicalsAdded?: Array<{
    type: string;
    product?: string;
    amount: number;
    unit: string;
  }>;
  // Tasks
  tasksCompleted?: string[];
  // Photos
  beforePhotos?: Array<{ url: string; caption?: string }>;
  afterPhotos?: Array<{ url: string; caption?: string }>;
  // Notes
  techNotes?: string;
  issuesFound?: string;
  completedAt: Date;
}

// Technician
interface Technician {
  id: string;
  name: string;
  phone?: string;
  email?: string;
  photoUrl?: string;
  cpoCertified: boolean;
  cpoExpiration?: Date;
  lastLocation?: {
    lat: number;
    lng: number;
    updatedAt: Date;
  };
}

// Invoice
interface Invoice {
  id: string;
  reference: string; // INV-2024-001234
  customer: PoolOwner;
  periodStart: Date;
  periodEnd: Date;
  lineItems: Array<{
    description: string;
    quantity: number;
    unitCents: number;
    totalCents: number;
  }>;
  subtotalCents: number;
  taxCents: number;
  totalCents: number;
  status: 'DRAFT' | 'SENT' | 'VIEWED' | 'PAID' | 'OVERDUE' | 'CANCELLED';
  dueDate: Date;
}

// Lead
interface Lead {
  id: string;
  email: string;
  firstName?: string;
  lastName?: string;
  phone?: string;
  address?: object;
  poolType?: string;
  message?: string;
  source: string;
  status: 'NEW' | 'CONTACTED' | 'QUOTED' | 'QUALIFIED' | 'WON' | 'LOST';
  quotedAmount?: number;
  followUpAt?: Date;
  createdAt: Date;
}
```

## Status Flows

```
Service Visit:
  SCHEDULED → EN_ROUTE → IN_PROGRESS → COMPLETED
                      ↘ SKIPPED (gate locked, etc.)
  SCHEDULED → CANCELLED

Invoice:
  DRAFT → SENT → VIEWED → PAID
              ↘ OVERDUE → PAID
  Any → CANCELLED

Lead:
  NEW → CONTACTED → QUOTED → QUALIFIED → WON (converts to Pool Owner)
                                      ↘ LOST
```

## API Routes (tRPC)

All routes available via tRPC. Main routers:

- `pool.*` - Pool CRUD, chemical history
- `customer.*` - Pool owner management
- `service.*` - Service types
- `serviceVisit.*` - Scheduling, status updates
- `serviceLog.*` - Proof of service, readings
- `route.*` - Daily route management, optimization
- `technician.*` - Team management, locations
- `invoice.*` - Billing, payments
- `lead.*` - Lead capture, conversion
- `site.*` - Marketing site builder

## Mock Data Hints

When generating mock data, use realistic pool service scenarios:

**Pool Types:**
- "Main Pool" - Inground, 15,000 gallons, Plaster surface
- "Backyard Oasis" - Inground, 20,000 gallons, Pebble surface
- "Family Pool" - Above Ground, 5,000 gallons, Vinyl liner
- "Spa" - Spa, 500 gallons, Fiberglass
- "Saltwater Paradise" - Saltwater, 18,000 gallons, Tile

**Service Types:**
- Weekly Maintenance - $35-50
- Biweekly Service - $45-65
- Filter Clean - $75-150
- Green Pool Treatment - $200-400
- Pool Opening - $150-250
- Pool Closing - $150-250
- Equipment Repair - varies

**Chemical Readings (ideal ranges):**
- pH: 7.2-7.6
- Free Chlorine: 1-3 ppm
- Alkalinity: 80-120 ppm
- Calcium Hardness: 200-400 ppm
- Cyanuric Acid: 30-50 ppm
- Salt Level: 2700-3400 ppm (salt pools only)

**Common Tasks:**
- Skimmed surface debris
- Brushed walls and steps
- Vacuumed pool floor
- Emptied skimmer basket
- Emptied pump basket
- Checked filter pressure
- Backwashed filter
- Tested water chemistry
- Added chemicals per readings
- Inspected equipment

**Technician Names:**
- Mike Rodriguez (CPO Certified)
- Sarah Chen
- Jake Thompson
- Emily Williams (CPO Certified)

**Gate Codes:** Use 4-digit codes like #1234, *5678

**Access Notes Examples:**
- "Dog in backyard, ring doorbell first"
- "Key under mat by side gate"
- "Call 10 min before arrival"
- "Enter through side gate, not front"

## Getting Started

1. Set up environment variables (see `.env.example`)
2. Run `npm install`
3. Run `npm run db:generate`
4. Run `npm run db:push`
5. Run `npm run dev`

## Building Frontend

This template is designed for Lovable to build a frontend. The tRPC routes are ready - build UI that calls them with mock data initially, then wire up to real API.

Add comments like `// TODO: Replace with tRPC call` or `// Mock data - replace with api.customer.list.useQuery()` to show integration points.
