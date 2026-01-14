# Aprove.ME – ENEM

## Overview

Aprove.ME is a mobile-first educational web application designed for Brazilian students preparing for the ENEM (Exame Nacional do Ensino Médio). The app provides a TikTok-style vertical feed experience for practicing questions, featuring AI-generated ENEM-format questions, spaced repetition review (Anki-style "Livro dos Erros"), simulated exams, and gamification elements like XP, streaks, and levels.

The core product pivot focuses on AI-generated questions that follow exact ENEM patterns (contextual stimulus, competency-based reasoning, realistic distractors) rather than importing official past exams, which are now provided as external links only.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight client-side routing)
- **State Management**: React Context API (`AppProvider`) combined with TanStack React Query for server state
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS v4 with custom dark theme, CSS variables for theming
- **Animations**: Framer Motion for smooth transitions and micro-interactions
- **Carousel**: Embla Carousel for the TikTok-style vertical question feed

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript (ESM modules)
- **Authentication**: Passport.js with local strategy, express-session with memory store
- **API Design**: RESTful JSON API under `/api/*` routes
- **Build Tool**: Custom build script using esbuild for server bundling, Vite for client

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Schema Location**: `shared/schema.ts` - shared between client and server
- **Key Tables**: users, questions, studySessions, userAnswers, savedErrors, goals
- **Validation**: Zod schemas generated from Drizzle schemas via drizzle-zod

### Key Design Patterns
- **Monorepo Structure**: Client (`client/`), server (`server/`), shared code (`shared/`)
- **Path Aliases**: `@/` for client src, `@shared/` for shared code, `@assets/` for attached assets
- **Component Architecture**: Atomic design with reusable UI components in `components/ui/`
- **Dynamic Filtering**: Reusable `DynamicFilterEngine` component for step-by-step question filtering

### Authentication Flow
- Session-based authentication with secure password hashing (scrypt)
- Protected routes via `PrivateRoute` wrapper component
- User state managed globally through `AppProvider` context

### Question System
- Questions stored with full ENEM metadata: subject, topic, area, difficulty, stimulus, command
- Support for both AI-generated and official question sources
- Spaced repetition system for error review with level progression

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, connection via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database queries and migrations
- **drizzle-kit**: Database migration tooling (`db:push` command)

### Authentication & Sessions
- **passport**: Authentication middleware
- **passport-local**: Username/password strategy
- **express-session**: Session management
- **memorystore**: In-memory session storage (development)
- **connect-pg-simple**: PostgreSQL session storage (available for production)

### UI Framework
- **@radix-ui/***: Accessible UI primitives (dialog, dropdown, tabs, etc.)
- **class-variance-authority**: Component variant management
- **cmdk**: Command palette component
- **embla-carousel-react**: Carousel/slider functionality
- **lucide-react**: Icon library

### Data & Validation
- **zod**: Runtime type validation
- **@hookform/resolvers**: Form validation integration
- **date-fns**: Date manipulation utilities

### Build & Development
- **Vite**: Frontend build tool and dev server
- **esbuild**: Server bundling for production
- **@tailwindcss/vite**: Tailwind CSS integration
- **tsx**: TypeScript execution for scripts and development

### Replit-Specific
- **@replit/vite-plugin-runtime-error-modal**: Error overlay for development
- **@replit/vite-plugin-cartographer**: Development tooling
- **@replit/vite-plugin-dev-banner**: Development environment indicator