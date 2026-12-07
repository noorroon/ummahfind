# UmmahFind — Canadian Muslim Community Web Application

A modern, mobile-first community information and resource discovery platform for Muslims in Canada.

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **UI Components**: Custom reusable components
- **Package Manager**: npm

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── page.tsx           # Homepage
│   ├── benefits/          # Benefits & Free Resources finder
│   ├── prayer-spaces/     # Mosque & Musalla finder
│   ├── businesses/        # Business & Services finder
│   ├── community/         # Community contributions hub
│   ├── explore/           # Explore all resources
│   ├── contribute/        # Submit a resource
│   ├── saved/             # Saved resources (profile)
│   ├── profile/           # User profile
│   ├── signin/            # Sign in page
│   ├── signup/            # Sign up page
│   ├── about/             # About us
│   ├── contact/           # Contact us
│   ├── privacy/           # Privacy policy
│   ├── terms/             # Terms of use
│   ├── disclaimer/        # Information disclaimer
│   ├── guidelines/        # Community guidelines
│   ├── submit/            # Submit a resource
│   └── report/            # Report incorrect information
├── components/
│   ├── layout/            # Header, Footer, MobileBottomNav
│   ├── sections/          # Homepage sections (Hero, ServiceCards, etc.)
│   └── ui/                # Reusable UI components (Button, Card, Input, Badge)
├── constants/
│   └── branding.ts        # Configurable brand settings
├── lib/
│   └── utils.ts           # Utility functions (cn, formatDate, etc.)
└── globals.css            # Global styles & Tailwind imports
```

## Brand Configuration

The application name and branding are fully configurable via `src/constants/branding.ts`. To rebrand:

1. Edit `src/constants/branding.ts`
2. Update `BRAND.name`, colors, navigation, footer links, etc.
3. All components reference this central config

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm 9 or later

### Installation

```bash
# Navigate to project directory
cd ummahfind

# Install dependencies
npm install

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
# Build the application
npm run build

# Start production server
npm start
```

### Linting

```bash
npm run lint
```

## Features Implemented (Stage One)

### Homepage Sections
- ✅ **Header**: Configurable logo, navigation, location selector, sign-in
- ✅ **Hero**: Headline, search bar with location, suggested shortcuts, decorative illustration
- ✅ **Service Cards**: Four main services with icons, descriptions, feature tags
- ✅ **Quick Access Categories**: 8 category shortcuts with icons
- ✅ **Personalized Discovery**: 3-step wizard (status, province, categories) with disclaimer
- ✅ **Latest Updates**: Demo resource listings with verification dates, pagination
- ✅ **Community Contribution Banner**: Stats, contribution types, CTA
- ✅ **Footer**: Links, disclaimer, social media, contact

### Navigation
- ✅ Desktop header with full navigation
- ✅ Mobile header with hamburger menu
- ✅ Fixed bottom navigation (native app feel) for mobile
- ✅ All navigation links functional (no broken links)

### Placeholder Pages
- ✅ Benefits & Free Resources (`/benefits`)
- ✅ Mosque & Musalla Finder (`/prayer-spaces`)
- ✅ Business & Services Finder (`/businesses`)
- ✅ Community Hub (`/community`)
- ✅ Explore (`/explore`)
- ✅ Contribute (`/contribute`)
- ✅ Saved Resources (`/saved`)
- ✅ Profile (`/profile`)
- ✅ Sign In (`/signin`)
- ✅ Sign Up (`/signup`)
- ✅ About (`/about`)
- ✅ Contact (`/contact`)
- ✅ Privacy Policy (`/privacy`)
- ✅ Terms of Use (`/terms`)
- ✅ Information Disclaimer (`/disclaimer`)
- ✅ Community Guidelines (`/guidelines`)
- ✅ Submit Resource (`/submit`)
- ✅ Report Issue (`/report`)

### Design System
- ✅ Brand colors configured in Tailwind (Emerald, Deep Green, Gold, Soft White, Charcoal)
- ✅ Reusable UI components: Button, Card, Input, Textarea, Select, Badge
- ✅ Mobile-first responsive design
- ✅ Accessible markup (ARIA labels, semantic HTML, focus states)
- ✅ PWA-ready manifest (`public/site.webmanifest`)

### Data
- ✅ Demo data clearly labeled throughout
- ✅ No fake claims of live database connections
- ✅ Canadian provinces/territories in all selectors

## Known Limitations (Stage One)

1. **No Authentication**: Sign in/up pages are UI only. "Continue as Demo User" buttons navigate to profile.
2. **No Database**: All data is static/demo. No Supabase/PostgreSQL connection yet.
3. **No Real Search**: Search forms navigate to pages with query params but don't filter.
4. **No API Routes**: No backend endpoints implemented.
5. **No Images**: Placeholder illustrations use CSS gradients. Real images needed.
6. **No Tests**: No unit/integration/e2e tests yet.
7. **No CI/CD**: No GitHub Actions or deployment config.
8. **Icons Only**: Favicon and PWA icons need to be generated.

## Recommended Next Steps (Stage Two)

### Infrastructure
1. Set up Supabase project and connect PostgreSQL
2. Create database schema for resources, users, contributions
3. Implement Supabase Auth (email/password, OAuth, magic links)
4. Add API routes for CRUD operations
5. Configure environment variables

### Features
1. Implement real search with database queries
2. Add user accounts with saved resources sync
3. Build contribution submission/review workflow
4. Add admin dashboard for content moderation
5. Implement automated source monitoring (cron jobs)
6. Add email notifications (Resend/SendGrid)
7. Multi-language support (EN/FR/AR/UR)

### Quality
1. Add unit tests (Vitest/Jest + React Testing Library)
2. Add e2e tests (Playwright)
3. Set up CI/CD (GitHub Actions → Vercel)
4. Add error tracking (Sentry)
5. Add analytics (Plausible/Umami)
6. Generate real favicon/PWA icons
7. Add custom illustrations for hero and empty states

### Performance
1. Implement ISR for dynamic pages
2. Add image optimization (next/image)
3. Configure caching headers
4. Bundle analysis and optimization

## Deployment

### Vercel (Recommended)
1. Push to GitHub
2. Import project in Vercel
3. Add environment variables
4. Deploy

### Environment Variables Needed
```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
RESEND_API_KEY=
```

## Accessibility

- Semantic HTML5 elements
- ARIA labels and roles
- Focus visible states
- Color contrast ratios (WCAG AA)
- Keyboard navigation
- Screen reader compatible
- Skip to main content link

## License

Proprietary — All rights reserved.

---

Built with care for the Canadian Muslim community.