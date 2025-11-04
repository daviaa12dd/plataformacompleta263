# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview
Full-stack SaaS platform with AI-powered business management, executive dashboard, Google Calendar integration, Notion-style workspace, Pluggy.ai billing integration, and biometric authentication.

## Current State
✅ **Production Ready** - Successfully imported and configured for Replit environment

## Tech Stack
**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack Query)
- Wouter (routing)

**Backend:**
- Express.js + TypeScript
- PostgreSQL (Drizzle ORM)
- JWT authentication
- Multi-tenant support

**Database:**
- PostgreSQL (Replit-managed)
- Drizzle ORM for schema management
- All tables and labels initialized automatically

**Integrations (Optional):**
- Pluggy.ai (Open Banking)
- Supabase (Workspace storage)
- Google Calendar API
- Evolution API (WhatsApp)
- N8N (automation)
- Sentry (monitoring)
- Resend (email)

## Project Architecture

### Directory Structure
```
├── src/                      # Frontend React application
│   ├── platforms/            # Platform-specific apps (desktop/mobile)
│   ├── components/           # UI components
│   └── hooks/                # React Query hooks
├── server/                   # Backend Express API
│   ├── routes/               # API endpoints
│   ├── lib/                  # Server utilities
│   ├── formularios/          # Forms platform
│   └── index.ts              # Server entry point
├── shared/                   # Shared types & schema
│   └── db-schema.ts          # Drizzle schema
└── public/                   # Static assets
```

### Key Features
- 🎯 **Executive Dashboard** - Real-time business metrics and client analytics
- 📅 **Google Calendar Sync** - Automatic event synchronization
- 🔐 **Multi-tenant Auth** - JWT + biometric authentication (mobile)
- 📊 **Workspace** - Notion-style editor with pages, databases, and Kanban boards
- 💳 **Billing (Pluggy)** - Open Banking integration with 200+ Brazilian banks
- 📎 **File Management** - Upload receipts, automatic OCR processing via N8N
- 📱 **PWA** - Installable app with offline support and push notifications
- 📞 **WhatsApp Business** - Client messaging via Evolution API
- 🌙 **Premium UI** - Dark theme with glassmorphism and golden accents

## Development Setup

### Running the Application
```bash
# The workflow "Dev Server" automatically runs:
bash start.sh
```

This starts the integrated Express + Vite server on port 5000.

### Database Management
```bash
# Push schema changes to database
npm run db:push

# Force reset schema (destructive)
npm run db:push --force
```

### Default Credentials
**Email:** daviemericko@gmail.com  
**Password:** 123456

## Configuration

### Environment Variables (Set via Replit Secrets)
**Required:**
- `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)
- `JWT_SECRET` - JWT signing secret
- `SESSION_SECRET` - Session encryption secret

**Optional (Configure via Web UI):**
- Supabase credentials → `/configuracoes`
- Google Calendar → `/configuracoes`
- WhatsApp/Evolution API → `/configuracoes`
- Pluggy billing → `/faturamento`
- Sentry monitoring
- Resend email
- Redis cache

## Deployment

### Production Deployment
The app is configured for VM deployment (stateful, always running):
- **Build:** `npm run build`
- **Run:** `npm start`
- **Port:** 5000 (configurable via `PORT` env var)

### Pre-deployment Checklist
1. Set all required environment variables
2. Configure JWT_SECRET and SESSION_SECRET with strong random values
3. Update default user credentials
4. Configure optional integrations as needed
5. Test the build: `npm run build`
6. Click the Deploy button in Replit

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/biometric/register-start` - Start biometric registration
- `POST /api/biometric/verify` - Verify biometric credentials

### Core Features
- `GET /api/dashboard/metrics` - Dashboard metrics
- `GET /api/clients` - Client management
- `GET /api/workspace/pages` - Workspace pages
- `GET /api/pluggy/transactions` - Bank transactions
- `GET /api/evolution/qrcode` - WhatsApp QR code

### Health Check
- `GET /health` - Server health status

## Recent Changes (Import Setup + WhatsApp Fix)
**Date:** November 4, 2025

### Initial Setup Changes
1. ✅ Created `.gitignore` to exclude node_modules and build artifacts
2. ✅ Installed npm dependencies (874 packages)
3. ✅ Pushed database schema with Drizzle (all tables created)
4. ✅ Configured "Dev Server" workflow on port 5000
5. ✅ Verified frontend and backend integration
6. ✅ Set up VM deployment configuration
7. ✅ Confirmed all features working:
   - Login page rendering correctly
   - PWA functionality active
   - Biometric auth support detected
   - Database seeded with default labels
   - Background job queues initialized
   - Vite HMR connected

### WhatsApp Real-Time Update Fix
**Problem:** WhatsApp messages weren't updating in real-time - system showed "atualizando" but used 5-minute old cached data instead of fresh API data.

**Root Cause:** The system had a 5-minute localStorage cache that prevented real-time updates. Even when polling ran every 30 seconds, it was loading stale cache data instead of fetching fresh conversations from Evolution API.

**Solution Applied:**
1. ✅ Reduced cache duration from 5 minutes to 10 seconds (only for simultaneous call prevention)
2. ✅ Modified `loadRealChats()` to ALWAYS force fresh API calls when in polling mode (silent=true)
3. ✅ Added better logging to differentiate API calls from cache usage
4. ✅ Ensured connected WhatsApp always fetches fresh data, never cache

**Files Modified:**
- `src/features/whatsapp-platform/WhatsAppPlatformPage.tsx`
  - Line 43: Changed CACHE_DURATION from 5 minutes to 10 seconds
  - Lines 659-687: Added logic to force fresh API calls in polling mode
  - Lines 661-664: Enhanced polling to always bypass cache

**Result:** Now when polling runs or user clicks refresh, the system ALWAYS fetches fresh data from Evolution API, ensuring real-time message updates appear correctly.

### Database Initialization
The app automatically seeds the database with:
- 7 default WhatsApp labels (Contato inicial, Formulário incompleto, etc.)
- Background job handlers (email, analytics, notifications)
- Limit monitoring for free tier services

## User Preferences
- None specified yet

## Troubleshooting

### Port Issues
The application uses:
- **Port 5000:** Frontend (Vite) + Backend (Express) via integrated server
- Backend is proxied through Vite during development

### Database Issues
If you see database errors:
```bash
npm run db:push --force
```

### Workflow Not Starting
Check that:
1. Dependencies are installed (`npm install`)
2. Database is provisioned
3. DATABASE_URL environment variable is set

### Frontend Not Loading
1. Verify workflow "Dev Server" is running
2. Check workflow logs for errors
3. Ensure port 5000 is accessible
4. Clear browser cache and hard refresh

## Notes
- Multi-tenant authentication is disabled by default (requires Supabase Owner config)
- Many integrations are optional and configured via web UI
- The app uses in-memory cache when Redis is not configured
- Email functionality requires Resend API key
- Monitoring requires Sentry DSN

## Links & Resources
- [Complete Documentation](DOCUMENTATION.md)
- [Quick Export Guide](QUICK_EXPORT_GUIDE.md)
- [Credits Optimization](CREDITS_OPTIMIZATION.md)
- [Forms Implementation Status](FORMS_IMPLEMENTATION_STATUS.md)
