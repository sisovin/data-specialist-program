Data Specialist Program web application project document

A comprehensive, modern, responsive, mobile-first full stack application to onboard, train, and manage data specialists with AI-driven tools, secure auth, and role-based dashboards.

---

Vision and product scope

- Purpose: Provide a guided platform for data analysts and specialists to learn, practice, and manage workstreams with an AI playground and structured dashboards.
- Primary users: 
  - Admin: Governance, user roles, billing, content catalogs.
  - Backend team: Data sources, pipelines, ETL, storage schemas.
  - Frontend team: UI content, learning modules, playground scenarios.
  - Authenticated learners: Profiles, settings, practice environments.
- Core features: 
  - AI Playground: Streaming responses, token accounting, scenario-based prompts.
  - Role-based dashboards: Admin, Backend, Frontend with left sidebar CRUD.
  - Public site: Hero, services, hierarchy, pricing (monthly/yearly), testimonials, CTA.
  - Auth & profiles: Google OAuth, avatar, session management, roles.
  - Settings: Billing, notifications, access keys, preferences.
  - Reliability: Error boundaries, mobile detection, skip to content, accessibility.

---

Technology architecture

Stacks and dependencies

- Framework: Next.js 16 (App Router) with React and react-dom 19.2.
- Styling: Tailwind CSS @latest, shadcn/ui @latest with slate color scheme.
- Database + auth: Supabase (Postgres, Auth, Storage, RLS).
- AI agent: Gemini via GEMINIAPIKEY (server-side API routes).
- Animations: Framer Motion or Auto-animate for slices.
- Utilities: Zod (validation), TanStack Query (data fetching), Zustand or Redux Toolkit (local state).

High-level architecture diagram (text)

- Client (Next.js App Router)
  - Public pages: Home, Services, Hierarchy, Pricing, Testimonials.
  - Auth: Login/Register via Google OAuth.
  - Protected areas: Admin, Backend, Frontend dashboards; Settings; Profile.
  - Shared UI: Header (auth avatar), ResponsiveLayout, Footer, ErrorBoundary.

- Server
  - API routes: Auth callback, AI Playground streaming, CRUD endpoints, billing hooks.
  - Supabase: Postgres tables, policies (RLS), Row-level role mapping.
  - AI agent: Gemini prompt orchestration, streaming tokens.

- Integration
  - Google OAuth: NextAuth or Supabase Auth (Google provider).
  - Billing (optional extension): Stripe integration for monthly/yearly plans.

---

Information architecture and routing

Public pages

- Home (/): Hero, auto-animated slices, service highlights, hierarchy overview, pricing, testimonials, CTA.
- Services (/services): Detailed modules (Exploration, ETL, Visualization, Governance).
- Hierarchy (/hierarchy): Data Analyst levels, competencies, progression paths.
- Pricing (/pricing): Monthly vs yearly plans, feature comparison, FAQ.
- Testimonials (/testimonials): Case studies, quotes, social proof.

Auth and user flows

- Auth (/login, /register): Google OAuth; post-login redirect to last intent or dashboard.
- Session: SSR/ISR aware, header shows user avatar and dropdown.
- Protected routes: /admin, /dashboard/backend, /dashboard/frontend, /settings, /profile.

Dashboards (protected)

| Dashboard | Audience | Sidebar sections | Key CRUD |
|---|---|---|---|
| Admin | Admins | Users, Roles, Plans, Content Catalog, Analytics | Users, Roles, Plans, Content |
| Backend | Data engineers | Data sources, Pipelines, Schemas, Jobs | Sources, Pipelines, Schemas, Schedules |
| Frontend | Content/UI | Modules, Lessons, Playground Scenarios, UI Blocks | Modules, Lessons, Scenarios, Components |

> Sources: Internal architecture modeling (no external references).

---

Data model and access control

Core tables (Supabase Postgres)

- users
  - id (uuid, PK)
  - email (text, unique)
  - name (text)
  - avatar_url (text)
  - created_at (timestamp)
- profiles
  - user_id (uuid, PK, FK users.id)
  - role (enum: admin, backend, frontend, learner)
  - plan (enum: free, monthly, yearly)
  - preferences (jsonb)
  - tokens_used (int)
- modules
  - id (uuid, PK)
  - title (text)
  - description (text)
  - status (enum: draft, published)
  - created_by (uuid, FK users.id)
- lessons
  - id (uuid, PK)
  - module_id (uuid, FK modules.id)
  - title (text)
  - content_md (text)
  - order_index (int)
- scenarios
  - id (uuid, PK)
  - title (text)
  - prompt_template (text)
  - max_tokens (int)
  - visibility (enum: private, public)
  - created_by (uuid, FK users.id)
- data_sources
  - id (uuid, PK)
  - name (text)
  - type (enum: warehouse, lake, api)
  - connection (jsonb)
  - status (enum: active, disabled)
- pipelines
  - id (uuid, PK)
  - name (text)
  - sourceid (uuid, FK datasources.id)
  - schedule (text)
  - status (enum: running, paused, failed)
- plans
  - id (uuid, PK)
  - name (text)
  - price_monthly (numeric)
  - price_yearly (numeric)
  - features (jsonb)
- analytics
  - id (uuid, PK)
  - user_id (uuid, FK users.id)
  - event (text)
  - metadata (jsonb)
  - created_at (timestamp)

Row level security (RLS) principles

- Users/Profiles: Users can read/write their profile; admins can read/write all.
- Modules/Lessons/Scenarios: Creator access; admin full access; published public read.
- Data Sources/Pipelines: Backend role read/write; admin full access.
- Plans: Public read; admin write.
- Analytics: Admin read; user read own events.

---

UI/UX system and components

Theming and layout

- Shadcn Slate theme: Consistent slate palette with semantic tokens for light/dark.
- ResponsiveLayout: Detects mobile; adaptive breakpoints; single-column mobile; split-column desktop.
- ErrorBoundary: Captures component errors; user-friendly fallback; reset and retry; logs analytics.
- Header: Logo, nav dropdown, “Start Now” CTA; login/register; user avatar when authenticated; keyboard-accessible menu.
- Footer: Sitemap links, legal, social, newsletter; responsive and WCAG AA compliant.
- Skip to content: Focusable link at top for keyboard users.

Public content sections

- Hero: Bold headline, subcopy, CTA buttons, animated background slices.
- Services: Cards with icons, brief descriptions, learn more links.
- Data Analyst hierarchy: Levels and competencies; progression roadmap.
- Pricing: Toggle monthly/yearly; feature matrix; FAQ; trust badges.
- Testimonials: Auto-animated carousel; profile photos; quotes.
- CTA: Final action section with social proof.

Dashboard frames

- Left sidebar: Collapsible; sections per role; active state highlighting; keyboard navigation.
- Main pane: CRUD tables, forms, filters; doughnut charts and stats cards.
- Topbar: Search, quick actions, user menu, breadcrumbs.
- Settings page: Plans & billing, notifications, API keys (view masked), theme preference.
- Profile page: Avatar upload, display name, role read-only, activity summary.

---

Implementation plan and code scaffolding

Project setup

1. Initialize Next.js and dependencies:
   - Command: npx create-next-app@latest
   - Add: tailwindcss, shadcn/ui, @supabase/supabase-js, zod, @tanstack/react-query, framer-motion, next-auth or supabase auth helpers.

2. Tailwind & shadcn:
   - Configure: Tailwind (content paths, slate color scheme).
   - Install: shadcn/ui; generate components (Button, Card, Sheet, Dialog, DropdownMenu, Avatar, Sidebar primitives).

3. Supabase:
   - Create project: Obtain URL and anon/service keys.
   - Define: Tables via SQL migration; enable RLS; create policies.

4. Auth:
   - Google OAuth: Configure Google Client ID/Secret; set callback URL; map to users/profiles.

5. AI agent:
   - Server env: GEMINIAPIKEY; create API route for streaming responses.
   - Token accounting: Track tokens_used per user and enforce plan limits.

Layout and providers (App Router)

`tsx
// app/layout.tsx
import './globals.css'
import { ResponsiveLayout } from '@/components/layout/responsive-layout'
import { ErrorBoundary } from '@/components/system/error-boundary'
import { QueryClientProvider } from '@tanstack/react-query'
import { ThemeProvider } from '@/components/system/theme-provider'
import { AuthProvider } from '@/components/auth/auth-provider'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <ErrorBoundary>
          <AuthProvider>
            <ThemeProvider>
              <QueryClientProvider>
                <ResponsiveLayout>{children}</ResponsiveLayout>
              </QueryClientProvider>
            </ThemeProvider>
          </AuthProvider>
        </ErrorBoundary>
      </body>
    </html>
  )
}
`

Header with auth avatar and menu

`tsx
// components/layout/header.tsx
import { Avatar, AvatarImage, AvatarFallback } from "@/components/ui/avatar"
import { DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuTrigger } from "@/components/ui/dropdown-menu"
import Link from "next/link"
import { useSession } from "@/components/auth/use-session"

export function Header() {
  const { user, signIn, signOut } = useSession()
  return (
    <header className="border-b bg-slate-50/80 backdrop-blur">
      <div className="container flex h-14 items-center justify-between">
        <Link href="/" className="font-semibold">Data Specialist Program</Link>
        <nav className="flex items-center gap-4">
          <Link href="/services">Services</Link>
          <Link href="/pricing">Pricing</Link>
          {!user ? (
            <button className="btn-primary" onClick={() => signIn("google")}>Start Now</button>
          ) : (
            <DropdownMenu>
              <DropdownMenuTrigger>
                <Avatar>
                  <AvatarImage src={user.avatar_url ?? undefined} />
                  <AvatarFallback>{user.name?.[0] ?? "U"}</AvatarFallback>
                </Avatar>
              </DropdownMenuTrigger>
              <DropdownMenuContent align="end">
                <DropdownMenuItem asChild><Link href="/profile">Profile</Link></DropdownMenuItem>
                <DropdownMenuItem asChild><Link href="/settings">Settings</Link></DropdownMenuItem>
                <DropdownMenuItem onClick={() => signOut()}>Logout</DropdownMenuItem>
              </DropdownMenuContent>
            </DropdownMenu>
          )}
        </nav>
      </div>
    </header>
  )
}
`

Protected route wrapper

`tsx
// components/auth/protected.tsx
import { useSession } from "./use-session"
import { useRouter } from "next/navigation"

export function Protected({ roles, children }: { roles?: string[]; children: React.ReactNode }) {
  const { user, loading } = useSession()
  const router = useRouter()
  if (loading) return <div>Loading...</div>
  if (!user) {
    router.replace("/login?redirect="+encodeURIComponent(window.location.pathname))
    return null
  }
  if (roles && !roles.includes(user.role)) {
    router.replace("/")
    return null
  }
  return <>{children}</>
}
`

Sidebar layout for dashboards

`tsx
// components/layout/dashboard-shell.tsx
import { Sidebar } from "@/components/layout/sidebar"

export function DashboardShell({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen">
      <Sidebar />
      <main className="flex-1 p-4 md:p-6">{children}</main>
    </div>
  )
}
`

Example Admin dashboard page

`tsx
// app/admin/page.tsx
import { Protected } from "@/components/auth/protected"
import { DashboardShell } from "@/components/layout/dashboard-shell"
import { UsersTable } from "@/features/admin/users-table"

export default function AdminPage() {
  return (
    <Protected roles={["admin"]}>
      <DashboardShell>
        <h1 className="text-2xl font-semibold">Admin Dashboard</h1>
        <UsersTable />
      </DashboardShell>
    </Protected>
  )
}
`

AI playground streaming route

`ts
// app/api/ai/stream/route.ts
import { NextRequest } from "next/server"

export async function POST(req: NextRequest) {
  const { prompt, scenarioId, maxTokens } = await req.json()
  const apiKey = process.env.GEMINIAPIKEY
  if (!apiKey) return new Response("Missing API key", { status: 500 })

  // Create a ReadableStream that proxies the Gemini stream (pseudo)
  const stream = new ReadableStream({
    async start(controller) {
      // call Gemini SDK or fetch with streaming; chunk tokens
      for await (const chunk of geminiStream(apiKey, prompt, maxTokens)) {
        controller.enqueue(new TextEncoder().encode(JSON.stringify(chunk)))
      }
      controller.close()
    }
  })

  return new Response(stream, {
    headers: { "Content-Type": "application/json", "Transfer-Encoding": "chunked" }
  })
}
`

Client-side AI playground with token accounting

`tsx
// features/playground/ai-playground.tsx
import { useState } from "react"

export function AIPlayground() {
  const [prompt, setPrompt] = useState("")
  const [output, setOutput] = useState("")
  const [tokens, setTokens] = useState(0)

  async function run() {
    const res = await fetch("/api/ai/stream", { method: "POST", body: JSON.stringify({ prompt, maxTokens: 1024 }) })
    const reader = res.body!.getReader()
    const decoder = new TextDecoder()
    setOutput("")
    let total = 0
    while (true) {
      const { value, done } = await reader.read()
      if (done) break
      const text = decoder.decode(value)
      const chunks = text.split("\n").filter(Boolean).map(c => JSON.parse(c))
      for (const c of chunks) {
        setOutput(prev => prev + (c.text ?? ""))
        total += c.tokens ?? 0
      }
      setTokens(total)
    }
    // persist tokens_used to profile via API call
    await fetch("/api/profile/tokens", { method: "POST", body: JSON.stringify({ tokens: total }) })
  }

  return (
    <div className="space-y-3">
      <textarea className="input" value={prompt} onChange={e => setPrompt(e.target.value)} placeholder="Enter analysis prompt..." />
      <button className="btn-primary" onClick={run}>Run</button>
      <div className="prose max-h-64 overflow-auto">{output}</div>
      <div className="text-sm text-slate-500">Tokens used: {tokens}</div>
    </div>
  )
}
`

Settings and profile pages

`tsx
// app/settings/page.tsx
import { Protected } from "@/components/auth/protected"
export default function SettingsPage() {
  return (
    <Protected>
      <section className="space-y-6">
        <h1 className="text-2xl font-semibold">Settings</h1>
        {/ Billing plan toggle, notifications, theme, API keys (masked) /}
      </section>
    </Protected>
  )
}

// app/profile/page.tsx
import { Protected } from "@/components/auth/protected"
export default function ProfilePage() {
  return (
    <Protected>
      <section className="space-y-6">
        <h1 className="text-2xl font-semibold">Profile</h1>
        {/ Avatar upload, name, email, role (read-only), activity /}
      </section>
    </Protected>
  )
}
`

---

Design system, accessibility, and performance

Design system

- Components: Buttons, Cards, Inputs, Forms, Tables, Dialogs, Sheet, Sidebar, Dropdowns, Avatar.
- States: Loading, disabled, focus-visible, error/success banners.
- Animations: Auto-animated slices with motion presets; reduced motion respected.
- Color tokens: Slate palette mapped to semantic roles (background, surface, accent).

Accessibility

- Keyboard: Skip link, focus rings, tab order in header/sidebar.
- Semantics: Landmarks (header, main, footer), aria labels for menus and dialogs.
- Contrast: WCAG AA across light/dark themes.
- Forms: Associated labels, error messaging, helper text.

Performance

- Data fetching: TanStack Query caching, pagination, SSR where beneficial.
- Assets: Image optimization, font preloading, critical CSS.
- Code splitting: Route-level chunks, lazy-loading heavy features.
- Streaming: AI responses via streams for perceived speed.

---

Security and compliance

- Auth: OAuth via Google; session storage httpOnly; CSRF protections.
- RLS: Strict row-level access; role-based policies enforced in DB.
- Secrets: GEMINIAPIKEY, Supabase keys stored in environment variables; no exposure to client.
- Validation: Zod schemas for all API inputs; sanitized outputs.
- Audit: Admin analytics logs; anomaly detection for token spikes.

---

Testing, deployment, and operations

Testing

- Unit tests: Components, hooks, utility functions.
- Integration tests: API routes, auth flows, AI streaming behavior.
- E2E tests: Protected routing, CRUD flows in dashboards (Playwright).
- Accessibility checks: axe-core automated checks in CI.

Deployment

- Hosting: Next.js deployed to a modern platform with edge support.
- Database: Supabase project with migrations and seed scripts.
- Env management: .env for local; secure envs for staging/production.
- Monitoring: ErrorBoundary logging, analytics events, performance metrics.

Rollout plan

- Phase 1: Public site, auth, profiles, settings skeleton.
- Phase 2: Dashboards CRUD, RLS policies, scenarios module.
- Phase 3: AI Playground streaming and token accounting.
- Phase 4: Pricing plans integration and billing hooks.
- Phase 5: Analytics, admin governance, content publishing workflow.

---

Detailed feature maps

Public site

- Hero: Value proposition, action buttons, dynamic visuals.
- Services: Cards for data exploration, ETL, visualization, governance.
- Hierarchy: Levels L1–L5 with competencies and progression.
- Pricing: Monthly vs yearly toggle, feature comparison, trial option.
- Testimonials: Carousel with user avatars, organizations.
- CTA: Persistent signup trigger, scroll-linked.

Admin dashboard

- Users: View, edit, assign roles, deactivate.
- Roles: Role management and permissions presets.
- Plans: Create/update pricing, features, availability.
- Content Catalog: Modules/lessons publishing workflow.
- Analytics: Usage charts, token consumption, cohort activity.

Backend dashboard

- Data sources: Connection configs, health checks.
- Pipelines: ETL jobs, schedules, run history.
- Schemas: Tables, columns, lineage metadata.
- Jobs: Status cards, logs, retry actions.

Frontend dashboard

- Modules & lessons: CRUD with ordering; markdown content editor.
- Playground scenarios: Prompt templates, max tokens rules, visibility.
- UI blocks: Reusable sections (hero, testimonials, pricing cards).

Settings

- Plan & billing: Current plan, upgrade/downgrade.
- Notifications: Email preferences, frequency.
- Theme: Light/dark, slate intensity.
- API keys: Rotate, show masked, copy-to-clipboard.

Profile

- Avatar: Upload with preview.
- Identity: Name, email (read-only), role (read-only).
- Activity: Recent actions, learning progress.
- Tokens: Usage overview, limits.

---

Acceptance criteria and success metrics

- Auth: Users can log in via Google; avatar and dropdown appear; protected routes enforced by role.
- Dashboards: Each role can perform CRUD in their scope with RLS-backed security.
- Playground: AI streaming responds within 2 seconds, updates output incrementally, and accurately tracks tokens.
- Accessibility: Keyboard navigation across all interactive elements; no critical axe violations.
- Performance: Largest Contentful Paint under 2.5s on mobile; API P95 latency under 300ms for CRUD.
- Reliability: ErrorBoundary presents friendly fallback with retry; errors logged.

---