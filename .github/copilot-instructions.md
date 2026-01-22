# Doc2Any Blog - AI Coding Agent Instructions

## Project Overview
This is a Next.js 15 blog focused on document conversion tools and tutorials. Built with TypeScript, Tailwind CSS v4, and optimized for SEO with Google Ads integration. The project uses Docker for containerization and includes monitoring infrastructure.

## Architecture & Key Components

### Core Structure
- **Framework**: Next.js 15 with App Router (`src/app/`)
- **Styling**: Tailwind CSS v4 with Geist fonts
- **Language**: TypeScript throughout
- **Build Output**: Standalone Docker builds (`next.config.ts` has `output: 'standalone'`)

### Blog System
- **Posts**: Located in `src/app/blog/[slug]/page.tsx` (file-based routing)
- **Dynamic Sitemap**: `src/app/sitemap.ts` auto-discovers blog posts from filesystem
- **SEO**: Each page includes comprehensive metadata, Open Graph, Twitter cards
- **Structured Data**: JSON-LD for rich snippets via `StructuredData` component

### Components (`src/components/`)
- **Header/Footer**: Navigation and site branding
- **AdBanner**: Google AdSense integration with error handling
- **StructuredData**: SEO structured data injection
- **WebVitals**: Core Web Vitals monitoring

## Critical Workflows

### Development
```bash
# Local development with hot reload
npm run dev  # Uses Turbopack for faster builds

# Docker development environment
./scripts/dev.sh  # Starts docker-compose.dev.yml with full stack
```

### Production Deployment
```bash
# Docker production deployment
./scripts/deploy.sh  # Builds and starts production stack

# Manual Docker commands
docker compose up -d                    # Production
docker compose -f docker-compose.dev.yml up -d  # Development
```

### SEO Validation
```bash
npm run validate-seo  # Validates sitemap, robots.txt, blog structure
```

## Project-Specific Patterns

### Blog Post Creation
1. Create directory: `src/app/blog/[new-slug]/`
2. Add `page.tsx` with:
   - `export const metadata: Metadata` (comprehensive SEO)
   - Article `StructuredData` component
   - `AdBanner` components strategically placed
3. Sitemap auto-updates from filesystem

### SEO Implementation
- **Metadata**: Always include title, description, keywords, Open Graph, Twitter cards
- **Structured Data**: Use `StructuredData` component with article/organization/website types
- **Ads**: Place `AdBanner` components with specific slot IDs (e.g., "8139513593")

### Docker Configuration
- **Multiple Compose Files**:
  - `docker-compose.yml`: Full production stack (Traefik, Redis, Prometheus, Grafana)
  - `docker-compose.dev.yml`: Development with hot reload
  - `docker-compose.minimal.yml`: Just the app
  - `docker-compose.simple.yml`: App + Traefik

### Environment Variables
```env
NEXT_PUBLIC_GA_ID=UA-47319849-1
NEXT_PUBLIC_ADSENSE_CLIENT=ca-pub-2591708616273466
```

### Apache Integration
- **Config**: `apache2/doc2any.conf` for reverse proxy
- **Deployment**: `./scripts/deploy-apache.sh` for Apache setup

## Integration Points

### Analytics & Ads
- **Google Analytics**: UA-47319849-1 (Universal Analytics - consider GA4 migration)
- **AdSense**: Client ID `ca-pub-2591708616273466`
- **Ad Slots**: Use specific slot IDs from AdSense dashboard

### External Services
- **Traefik**: Reverse proxy with Let's Encrypt SSL
- **Redis**: Optional caching layer
- **Prometheus/Grafana**: Monitoring stack
- **Apache**: Alternative reverse proxy option

## File Organization Conventions

### Blog Posts
```
src/app/blog/[slug]/
├── page.tsx          # Main content with metadata
└── (optional images in public/)
```

### Components
- Reusable UI in `src/components/`
- Import with `@/components/ComponentName`

### Scripts
- Deployment: `scripts/deploy.sh`, `scripts/dev.sh`
- Validation: `scripts/validate-seo.js`
- Apache: `scripts/deploy-apache.sh`

## Build & Performance

### Next.js Config (`next.config.ts`)
- Standalone output for Docker
- Image optimization settings
- Security headers
- Compression enabled

### Performance Features
- Core Web Vitals tracking
- Image optimization
- Font loading optimization
- Service worker ready (if needed)

## Common Tasks

### Adding Blog Content
1. Create new directory in `src/app/blog/`
2. Add `page.tsx` with full metadata
3. Include `AdBanner` and `StructuredData` components
4. Run `npm run validate-seo` to verify

### Modifying Ads
- Update slot IDs in `AdBanner` components
- Test ad loading to prevent duplicate initialization

### Deployment Changes
- Update `docker-compose.yml` for service changes
- Modify `apache2/doc2any.conf` for proxy rules
- Test with `./scripts/test-deployment.sh`

## Quality Assurance

### Testing
- SEO validation: `npm run validate-seo`
- Build check: `npm run build`
- Deployment test: `./scripts/test-deployment.sh`

### Monitoring
- Access Grafana: http://localhost:3001 (admin/admin123)
- Prometheus: http://localhost:9090
- Traefik dashboard: http://localhost:8080</content>
<parameter name="filePath">/Volumes/DevSSD/Projects/doc2any/doc2any-blog/.github/copilot-instructions.md