# ExecutiveAI Pro

### Overview
ExecutiveAI Pro is a comprehensive SaaS platform for business management, integrating AI capabilities, an Executive Dashboard, WhatsApp Business features, a Notion-style Workspace, and connectivity with over 200 Brazilian banks. The platform aims to streamline business operations with real-time metrics, advanced communication tools, and robust financial integrations.

### Recent Changes (November 14, 2025)

**Import Status: ✅ COMPLETE - Application Running Successfully**

- ✅ **GitHub import completed and restored** (all dependencies and database schema configured)
- ✅ **All dependencies installed** (npm install completed - 883 packages)
- ✅ **Database schema synchronized** (PostgreSQL + Drizzle ORM with 7 default WhatsApp labels)
- ✅ **Required secrets configured**: JWT_SECRET, SESSION_SECRET
- ✅ **Redis cache integrated**: Upstash Redis connected with optimized caching strategy
- ℹ️ **Supabase status**: OPTIONAL - Not configured, system works fully with local PostgreSQL
- ✅ **Development server running**: Integrated Express + Vite on port 5000
- ✅ **Workflow configured**: dev workflow running `npm run dev` with port 5000 webview
- ✅ **Vite configuration verified**: allowedHosts: ['all'], host: 0.0.0.0, HMR over WSS for Replit proxy
- ✅ **Background jobs initialized**: Form sync, automation, monitoring, alerting (all active)
- ✅ **Beautiful UI**: Premium dark theme with Nexus Intelligence branding
- ✅ **PWA ready**: Installable as Progressive Web App with biometric auth support
- ✅ **Deployment configured**: VM deployment with build and start commands
- ✅ **Start script optimized**: Only requires JWT_SECRET, Redis and Supabase are optional
- 🔐 **Default login**: admin@example.com / 123456 (or daviemericko@gmail.com / 123456)
- 📊 **Service status**: Redis connected, Local PostgreSQL active, 7 WhatsApp labels seeded

### User Preferences
No specific user preferences were provided in the original document.

### System Architecture

**UI/UX Decisions:**
- **Frontend Framework:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive design.
- **Routing:** Wouter for efficient client-side navigation.
- **Theming:** Premium dark theme with glassmorphism effects.
- **PWA:** Installable Progressive Web App with push notifications.

**Technical Implementations:**
- **Backend Framework:** Express.js with TypeScript.
- **Database:** PostgreSQL managed with Drizzle ORM.
- **Authentication:** JWT and session-based authentication with WebAuthn biometric support.
- **Multi-tenancy:** Designed to support multiple tenants.
- **WhatsApp Business Integration:** Utilizes Evolution API for messaging, automatic labels, and contact name resolution with Redis caching.
- **Workspace:** Notion-like editor with rich content, databases, and Kanban boards.
- **File Management:** Upload capabilities with OCR via N8N integration.
- **Caching:** Aggressive Redis caching for instant loading of frequently accessed data (e.g., WhatsApp chats/contacts), with automatic fallback to in-memory cache if Redis is unavailable.
- **Development Environment:** Configured for Replit with Vite's `allowedHosts: ['all']` and HMR over WSS.
- **Deployment:** VM-based deployment with `npm run build` and `npm start` commands.

**Feature Specifications:**
- **Executive Dashboard:** Real-time business metrics and analytics.
- **Google Calendar:** Synchronization capabilities.
- **WhatsApp Labels System:** Automatically syncs Supabase forms with colored labels for workflow management (e.g., Approved, Rejected, Incomplete, Initial Contact, Pending Meeting, Meeting Scheduled, Consultant).
- **Pluggy Banking:** Integration with over 200 Brazilian banks for financial transactions and data.

### External Dependencies

**Currently Active:**
- **PostgreSQL:** Primary database for persistent data storage (Replit-managed, active).
- **Drizzle ORM:** Used for database schema synchronization and object-relational mapping with PostgreSQL.
- **Redis/Upstash:** Connected and active for high-performance caching (14.1% usage).

**Optional (Not Currently Configured):**
- **Supabase:** Can be configured for additional features including Workspace (pages, databases, boards), Forms (forms, submissions), Product (products, suppliers, resellers, categories, print queue), Invoicing (files), and Dashboard data. System works fully without it using local PostgreSQL.
- **Evolution API:** Third-party API for WhatsApp Business integration (requires configuration).
- **N8N:** Used for OCR processing during file management workflows (requires configuration).
- **Google Calendar API:** For calendar synchronization features (requires configuration).
- **Pluggy Banking API:** For integration with Brazilian banking institutions (requires configuration).
- **Sentry:** Error monitoring and tracking (optional).

### Optional Configuration

To enable additional features, you can configure the following in Replit Secrets:

**Supabase (for cloud sync and additional storage):**
- `REACT_APP_SUPABASE_URL` - Your Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Your Supabase anonymous key

**Other Services:**
- `SENTRY_DSN` - For error monitoring
- `RESEND_API_KEY` - For email functionality
- `BETTER_STACK_SOURCE_TOKEN` - For enhanced logging

The application will automatically detect and use these configurations if available.