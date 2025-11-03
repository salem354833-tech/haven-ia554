# Haven AI Platform

## Overview

Haven AI Platform is a comprehensive AI-powered educational and development platform that provides users with access to five specialized AI assistants (Teacher, Doctor, Developer, Consultant, and General AI), an integrated code editor, and conversation management features. The platform is built as a full-stack web application with a React frontend and Express backend, using PostgreSQL for data persistence and Google's Gemini AI for intelligent responses.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- **Framework:** React 18 with TypeScript
- **Routing:** Wouter (lightweight client-side routing)
- **State Management:** TanStack Query (React Query) for server state
- **UI Components:** Radix UI primitives with shadcn/ui component library
- **Styling:** Tailwind CSS with custom design system
- **Theme:** Dark/light mode support with system-level theme persistence

**Design Rationale:**
The frontend uses a component-based architecture with Radix UI primitives to ensure accessibility and consistency. The shadcn/ui approach (copy-paste components) was chosen over a traditional component library to maintain full control over styling and behavior. TanStack Query handles all server state management, eliminating the need for a global state management solution like Redux.

**Key Design Decisions:**
- Material Design-inspired custom theme with Haven AI branding (indigo/purple/blue gradient palette)
- Protected routes using authentication context to ensure secure access
- Responsive design with mobile-first approach
- Session-based authentication with HTTP-only cookies

### Backend Architecture

**Technology Stack:**
- **Runtime:** Node.js with TypeScript
- **Framework:** Express.js
- **Database ORM:** Drizzle ORM
- **Session Management:** express-session with PostgreSQL store
- **Authentication:** bcrypt for password hashing
- **AI Integration:** Google Gemini AI (@google/genai)

**API Structure:**
- RESTful API endpoints under `/api/*`
- Session-based authentication (not JWT-based)
- Rate limiting middleware to prevent abuse
- Input validation using Zod schemas from shared schema definitions

**Design Rationale:**
Express was chosen for its simplicity and extensive middleware ecosystem. Session-based authentication (vs. JWT) was selected for better security characteristics - sessions can be invalidated server-side and are stored securely with HTTP-only cookies. Drizzle ORM provides type-safe database queries with minimal overhead.

**Security Features:**
- Password hashing with bcrypt (12 salt rounds)
- NaN validation to prevent numeric attacks
- Rate limiting on authentication endpoints
- Input sanitization and validation
- Session security with 7-day max age

### Data Storage

**Database:** PostgreSQL (via Neon serverless)

**Schema Design:**
- **users:** User accounts with credentials
- **conversations:** AI chat conversations by specialization
- **messages:** Individual messages within conversations (user/assistant)
- **codeFiles:** User-created code files for the editor

**Design Decisions:**
- PostgreSQL enums for AI specialization and message roles
- UUID primary keys for security
- Timestamps for audit trails
- Unique constraints on username and email
- Foreign key relationships with proper indexing

**Rationale:**
PostgreSQL was chosen for its reliability, ACID compliance, and robust JSON support (useful for future feature expansion). Drizzle ORM migrations ensure schema versioning and safe database changes.

### AI Integration

**Provider:** Google Gemini AI

**Specializations:**
Each AI assistant has a distinct system prompt optimizing it for specific domains:
- **Teacher AI:** Educational tutoring and learning path creation
- **Doctor AI:** Medical information support (with disclaimers)
- **Developer AI:** Code assistance and technical guidance
- **Consultant AI:** Business strategy and professional consultation
- **General AI:** Versatile general-purpose assistance
- **Vision AI:** Image analysis capabilities (planned)

**Design Rationale:**
Gemini was selected for its strong performance across diverse domains, cost-effectiveness, and streaming response capabilities. System prompts are carefully crafted to set appropriate expectations and boundaries for each specialization.

**Streaming Implementation:**
The platform uses server-sent events (SSE) for streaming AI responses, providing real-time feedback to users as responses are generated.

## External Dependencies

### Third-Party Services

**Google Gemini AI:**
- Purpose: AI conversation generation across all specializations
- Integration: @google/genai SDK
- Authentication: API key via environment variable (GEMINI_API_KEY)
- Rate limits: Managed through application-level rate limiting

**Neon Database:**
- Purpose: PostgreSQL database hosting
- Integration: @neondatabase/serverless driver
- Authentication: Connection string via environment variable (DATABASE_URL)
- Features: Serverless PostgreSQL with automatic scaling

### UI Component Libraries

**Radix UI:**
- Comprehensive set of accessible, unstyled UI primitives
- Components: Dialog, Dropdown, Tabs, Toast, Tooltip, etc.
- Rationale: Provides accessible foundation without imposing design decisions

**shadcn/ui:**
- Pre-built components using Radix UI primitives
- Tailwind CSS styling
- Copy-paste approach for full customization

### Build Tools

**Vite:**
- Development server with HMR
- Production bundling
- TypeScript compilation
- Path aliasing for clean imports

**Drizzle Kit:**
- Database migration management
- Schema introspection
- Push/pull commands for schema synchronization

### Authentication & Session Management

**express-session:**
- Session-based authentication
- PostgreSQL session store (connect-pg-simple)
- HTTP-only cookies for security
- 7-day session expiration

**bcrypt:**
- Password hashing (12 rounds)
- Secure credential storage
- Industry-standard cryptographic security

### Development Tools

**TypeScript:**
- Type safety across frontend and backend
- Shared type definitions via `@shared` package
- Strict mode enabled for maximum safety

**Zod:**
- Runtime type validation
- Schema-based validation for API inputs
- Integration with react-hook-form for client-side validation