# Data Specialist Program

A comprehensive, modern, responsive, mobile-first full stack application to onboard, train, and manage data specialists with AI-driven tools, secure authentication, and role-based dashboards.

## 🚀 Vision

Provide a guided platform for data analysts and specialists to learn, practice, and manage workstreams with an AI playground and structured dashboards.

## 👥 Primary Users

- **Admin**: Governance, user roles, billing, content catalogs.
- **Backend Team**: Data sources, pipelines, ETL, storage schemas.
- **Frontend Team**: UI content, learning modules, playground scenarios.
- **Authenticated Learners**: Profiles, settings, practice environments.

## ✨ Core Features

- **AI Playground**: Streaming responses, token accounting, scenario-based prompts.
- **Role-based Dashboards**: Admin, Backend, Frontend with left sidebar CRUD operations.
- **Public Site**: Hero, services, hierarchy, pricing (monthly/yearly), testimonials, CTA.
- **Auth & Profiles**: Google OAuth, avatar, session management, roles.
- **Settings**: Billing, notifications, access keys, preferences.
- **Reliability**: Error boundaries, mobile detection, skip to content, accessibility.

## 🛠 Tech Stack

- **Framework**: Next.js 16 (App Router) with React 19.2
- **Styling**: Tailwind CSS @latest, shadcn/ui @latest with slate color scheme
- **Database + Auth**: Supabase (Postgres, Auth, Storage, RLS)
- **AI Agent**: Gemini via GEMINI_API_KEY (server-side API routes)
- **Animations**: Framer Motion for slices
- **Utilities**: Zod (validation), TanStack Query (data fetching), Zustand (local state)

## 📋 Prerequisites

- Node.js 18+
- npm or yarn
- Supabase account
- Google OAuth credentials
- Gemini API key

## 🚀 Installation

1. Clone the repository:

```bash
git clone https://github.com/sisovin/data-specialist-program.git
cd data-specialist-program
```

2. Install dependencies:

```bash
npm install
```

3. Set up environment variables (see Setup section below)

4. Run the development server:

```bash
npm run dev
```

## ⚙️ Setup

### Supabase Setup

1. Create a new Supabase project
2. Run the SQL migrations to create tables (see `supabase/migrations/` or run in Supabase Studio)
3. Enable Row Level Security (RLS) and create policies

### Environment Variables

Create a `.env.local` file in the root directory:

```bash
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### Database Schema

Core tables include:

- `users`: User accounts
- `profiles`: Extended user profiles with roles and plans
- `modules`: Learning modules
- `lessons`: Module lessons
- `scenarios`: AI playground scenarios
- `data_sources`: Backend data sources
- `pipelines`: ETL pipelines
- `plans`: Subscription plans
- `analytics`: Usage analytics

## 📁 Project Structure

```
├── app/                    # Next.js App Router pages
│   ├── admin/             # Admin dashboard
│   ├── dashboard/         # Backend/Frontend dashboards
│   ├── api/               # API routes
│   ├── settings/          # User settings
│   └── profile/           # User profile
├── components/            # Reusable UI components
│   ├── ui/               # shadcn/ui components
│   ├── layout/           # Layout components
│   ├── auth/             # Authentication components
│   └── system/           # System components
├── lib/                  # Utility libraries
│   └── supabase.ts       # Supabase client setup
├── hooks/                # Custom React hooks
└── public/               # Static assets
```

## 🎯 Usage

### Public Pages

- **Home (/)**: Hero section with value proposition
- **Services (/services)**: Detailed service modules
- **Hierarchy (/hierarchy)**: Data analyst progression paths
- **Pricing (/pricing)**: Subscription plans
- **Testimonials (/testimonials)**: User testimonials

### Authentication

- Google OAuth integration
- Role-based access control
- Protected routes for dashboards

### Dashboards

| Dashboard | Audience | Features |
|-----------|----------|----------|
| Admin | Admins | User management, roles, plans, content catalog, analytics |
| Backend | Data Engineers | Data sources, pipelines, schemas, jobs |
| Frontend | Content/UI | Modules, lessons, playground scenarios, UI blocks |

### AI Playground

- Streaming AI responses using Gemini
- Token accounting and usage tracking
- Scenario-based prompts

## 🔧 API Routes

- `POST /api/ai/stream`: AI playground streaming endpoint
- `GET/POST /api/auth/*`: Authentication callbacks
- `GET/POST /api/profiles/*`: Profile management
- `GET/POST /api/admin/*`: Admin operations

## 🧪 Testing

```bash
# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e

# Run accessibility checks
npm run test:a11y
```

## 🚀 Deployment

1. Build the application:

```bash
npm run build
```

2. Deploy to your hosting platform (Vercel, Netlify, etc.)

3. Set up production environment variables

4. Run database migrations on production Supabase

## 📊 Rollout Plan

- **Phase 1**: Public site, auth, profiles, settings skeleton
- **Phase 2**: Dashboards CRUD, RLS policies, scenarios module
- **Phase 3**: AI Playground streaming and token accounting
- **Phase 4**: Pricing plans integration and billing hooks
- **Phase 5**: Analytics, admin governance, content publishing workflow

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Built with Next.js, Supabase, and shadcn/ui
- AI powered by Google Gemini
- Icons and illustrations from various sources
