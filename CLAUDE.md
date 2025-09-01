# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
This is a Next.js 15 application using the App Router with Supabase authentication and Tailwind CSS styling. It's based on the official Next.js + Supabase starter template.

## Tech Stack
- **Framework**: Next.js 15 with App Router
- **Authentication**: Supabase Auth with cookie-based sessions
- **Database**: Supabase (PostgreSQL)
- **Styling**: Tailwind CSS + shadcn/ui components
- **UI Components**: Radix UI primitives via shadcn/ui
- **Theme**: next-themes for dark/light mode
- **TypeScript**: Strict mode enabled

## Development Commands
- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Project Structure
```
app/
├── auth/           # Authentication pages (login, signup, etc.)
├── protected/      # Protected routes requiring authentication
├── notes/          # Notes functionality 
├── layout.tsx      # Root layout with ThemeProvider
└── page.tsx        # Home page

lib/
├── supabase/       # Supabase client configurations
│   ├── client.ts   # Client-side Supabase client
│   ├── server.ts   # Server-side Supabase client
│   └── middleware.ts # Session management middleware
└── utils.ts        # Utility functions

components/         # Reusable UI components
middleware.ts       # Next.js middleware for session handling
```

## Authentication Architecture
- Uses Supabase SSR package for server-side authentication
- Cookie-based sessions managed through Next.js middleware
- Three Supabase client configurations:
  - `lib/supabase/client.ts` for client components
  - `lib/supabase/server.ts` for server components/actions
  - `lib/supabase/middleware.ts` for session refresh in middleware

## Environment Variables Required
- `NEXT_PUBLIC_SUPABASE_URL` - Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase anonymous key

## shadcn/ui Configuration
- Style: "new-york"
- Base color: neutral
- CSS variables enabled
- Icons: Lucide React
- Components path: `@/components`
- Utils path: `@/lib/utils`

## Path Aliases
- `@/*` maps to project root
- Configured in both `tsconfig.json` and `components.json`

## Key Notes
- Always create new Supabase server clients within functions (don't use globals)
- Middleware handles session refresh across all routes except static assets
- ThemeProvider is configured at root level for dark/light mode support
- Uses React 19 and Next.js latest