# Ditchspatch - Software Requirements Specification (SRS)

## System Design
- Mobile-first web application designed to coordinate irrigation water delivery among roles: irrigators, ditch riders, maintenance, and managers.
- Core features: water orders, messaging, maintenance requests, quota tracking, reservoir status, and reporting.
- Built to work in low-connectivity environments with offline-first capabilities.
- Role-based dashboard interface with minimal friction, large tap targets, and responsive UI.

## Architecture pattern
- **Client-server architecture** leveraging:
  - **Next.js frontend** hosted on **Vercel**
  - **Supabase backend** (auth, database, storage, edge functions)
- Modular folder structure for role-based components.
- PWA with caching strategies for offline capabilities.

## State management
- React local state for most UI components.
- Shared state via **React Context API**.
- Lightweight use of Zustand (optional) for cross-page state where necessary.
- Supabase Realtime subscriptions used for live updates (e.g., order status, messages).

## Data flow
- UI triggers user action → client calls Supabase functions or APIs → DB operations via Supabase client → response updates state → UI rerenders.
- Realtime updates (orders/messages) pushed via Supabase channels.
- Toasts and user feedback shown using **Sonner**.

## Technical Stack
- **Frontend**:
  - Next.js (App Router)
  - Tailwind CSS (utility-first styling)
  - shadcn/ui (prebuilt components)
  - Lucide icons (role and status visual cues)
  - Sonner (toast notifications)
- **Backend & Infra**:
  - Supabase (PostgreSQL DB, Auth, Realtime, Edge Functions)
  - Vercel (hosting + edge caching)
- **Other**:
  - PWA plugin for Next.js
  - Sanity CMS (for help docs and static content)

## Authentication Process
- Supabase Auth using:
  - Magic links for low-friction login
  - Email/password for secure fallback
- Roles stored in `users` table and checked client-side for routing and access
- JWT session managed via Supabase client
- Admin users manually flagged in DB or via Supabase dashboard

## Route Design
- `/login` – Entry point for authentication
- `/dashboard` – Role-aware overview (redirects based on role)
- `/orders` – Water orders view + create
- `/orders/:id` – Order detail and action (ditch rider)
- `/messages` – Chat between irrigators and staff
- `/maintenance` – Request + view status
- `/reservoir` – Real-time reservoir overview
- `/reports` – Time-based reporting (managers only)
- `/settings` – User profile + district preferences

## API Design
- Supabase Edge Functions or client calls to Supabase tables directly
- Example client API calls:
  - `supabase.from('orders').insert({ ... })`
  - `supabase.from('messages').select().eq('recipient_id', user.id)`
  - `supabase.rpc('get_quota_status', { user_id: ... })`
- Custom edge functions (optional):
  - `/functions/send-message`
  - `/functions/generate-report`

## Database Design ERD
- **users**
  - id (UUID, PK)
  - email
  - full_name
  - role (enum: irrigator, ditch_rider, maintenance, manager)
  - district_id (FK)

- **orders**
  - id (PK)
  - user_id (FK → users)
  - created_at
  - status (ordered, accepted, fulfilled, shut_off)
  - requested_start
  - requested_end

- **messages**
  - id (PK)
  - sender_id (FK → users)
  - recipient_id (FK → users)
  - content
  - sent_at

- **maintenance_requests**
  - id (PK)
  - submitted_by (FK → users)
  - description
  - location
  - status (open, in_progress, resolved)

- **reservoir_levels**
  - id (PK)
  - name
  - level (float)
  - updated_at

- **quotas**
  - id (PK)
  - user_id (FK)
  - total_allocation
  - used
  - remaining

- **districts**
  - id (PK)
  - name
  - division_name

- **reports**
  - id (PK)
  - created_by (FK → users)
  - report_type
  - data (JSON)
  - generated_at