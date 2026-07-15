# The Wild Oasis - Booking Management Dashboard

The Wild Oasis is a responsive internal dashboard for running a cabin booking business. Staff can manage cabins and reservations, handle arrivals and departures, review operating metrics, and maintain account and property settings from one application.

## Live Demo

[Open the deployed app](booking-cabins.vercel.app/)

## What It Does

- Authenticates staff members and protects all operational routes.
- Shows booking volume, sales, check-ins, occupancy, stay duration, and daily activity for the last 7, 30, or 90 days.
- Lists bookings with status filters, date/amount sorting, pagination, detail views, and deletion.
- Supports check-in and check-out workflows, including payment confirmation and optional breakfast charges at check-in.
- Manages cabin inventory: create, edit, duplicate, delete, upload cabin images, filter by discount, and sort by name, price, or capacity.
- Updates property rules for minimum/maximum stay length, maximum guests per booking, and breakfast price.
- Lets each user update their name, avatar, and password.
- Includes persistent light and dark themes, toast notifications, loading states, and an error boundary.

## Tech Stack

- React 18 and Vite
- React Router DOM 6 for client-side routing
- TanStack Query 4 for server-state fetching, caching, and mutations
- Supabase for authentication, PostgreSQL data, and cabin-image storage
- React Hook Form for form handling and validation
- Styled Components for UI styling
- Recharts for sales and stay-duration reporting
- React Hot Toast, React Icons, and Material UI/Emotion packages

## Application Routes

| Route | Purpose |
| --- | --- |
| `/dashboard` | Operational overview, charts, KPIs, and today's arrivals/departures |
| `/bookings` | Filterable, sortable, paginated booking list |
| `/bookings/:bookingId` | Booking details and available actions |
| `/checkin/:bookingId` | Payment confirmation, breakfast add-on, and check-in |
| `/cabins` | Cabin inventory and cabin CRUD operations |
| `/settings` | Property booking and breakfast settings |
| `/account` | Profile, avatar, and password management |
| `/login` and `/signup` | Authentication screens |

All routes except `/login` and `/signup` are guarded by the authenticated route wrapper.

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A Supabase project if you are connecting the app to your own backend

### Install and run

```bash
git clone https://github.com/datkhac009/booking-cabins.git
cd booking-cabins
npm install
npm run dev
```

Vite prints the local URL in the terminal, normally `http://localhost:5173`.

### Production build

```bash
npm run build
npm run preview
```

`npm run build` outputs the production bundle to `dist/`.

## Supabase Configuration

The current client is initialized in [`src/services/supbase.js`](src/services/supbase.js). To run against a different Supabase project, replace the URL and anonymous key in that file with your project's values.

The app expects these Supabase resources:

- `bookings` table, including booking dates, status, payment, pricing, breakfast, guest, and cabin relationships
- `cabins` table for cabin inventory and pricing
- `guest` table related to bookings
- `settings` table with a single settings row (`id = 1`)
- `profiles` data managed through Supabase Auth user metadata
- `cabins-image` public Storage bucket for cabin photos

Because this is a browser client, use Supabase's anonymous key only and configure Row Level Security policies appropriate for your deployment. Never expose a Supabase service-role key in the frontend.

## Project Structure

```text
src/
  context/       Global UI state, including dark mode
  data/          Seed data and local cabin image assets
  features/      Feature modules for authentication, bookings, cabins,
                 check-in/out, dashboard, and settings
  hooks/         Reusable React hooks
  pages/         Route-level page components
  services/      Supabase client and data-access functions
  styles/        Global styled-components styles and design tokens
  ui/            Shared layout, forms, tables, modals, and feedback UI
  utils/         Formatting and date helpers
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Serve the production build locally |

## Deployment

The app is deployed on Netlify. The SPA redirect configuration in `public/_redirects` makes direct visits to client-side routes resolve to `index.html`.

## Author

Dat Nguyen
