# PFC London - Financial Consultancy Booking Platform

## Overview

A premium financial consultancy booking platform (PFC London) for a London-based qualifying finance professional. The application enables clients to book 60-minute consultation sessions (£180), complete intake forms, and process payments through Stripe. Features include Google Calendar integration for automated scheduling, Gmail email notifications, and a sophisticated Blackstone.com-inspired design with monochromatic black/white aesthetic, large typography, and professional imagery.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Tooling**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR and optimized production builds
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and data fetching

**UI Design System**
- Shadcn UI component library built on Radix UI primitives for accessibility
- Tailwind CSS for utility-first styling with custom design tokens
- **Blackstone.com-inspired sophisticated design aesthetic**:
  - Monochromatic color scheme: Deep blacks (hsl(0, 0%, 4%)), pure whites, professional grays (hsl(0, 0%, 45%))
  - Gold accent for premium highlights (hsl(43, 80%, 55%))
  - Flat design with minimal shadows and no glassmorphic effects
  - Large format professional imagery (London cityscapes, executive meetings, professional portraits)
- Typography: Helvetica Neue style (system fonts: -apple-system, Helvetica Neue, Arial)
  - Extreme size contrasts (text-7xl to text-8xl headlines, text-base body)
  - Font weights: 300 (light), 400 (regular), 500 (medium), 700 (bold)
- Design philosophy: **Sophisticated authority through stark simplicity**
  - Black and white creates premium perception
  - Generous white space (py-32 to py-48 sections)
  - Video-first approach with full-screen hero sections
  - Thought leadership positioning
  - Corporate gravitas through elegant minimalism

**State Management**
- React Hook Form with Zod for form validation and state
- TanStack Query for server state caching and synchronization
- Local component state with React hooks for UI interactions

### Backend Architecture

**Server Framework**
- Express.js server with TypeScript
- Custom middleware for request logging and JSON parsing
- RESTful API design pattern for all endpoints

**API Structure**
- `/api/timeslots/:date` - Fetch available time slots for booking
- `/api/bookings/pending` - Create pending booking before payment
- `/api/bookings/verify-payment` - Verify Stripe payment and confirm booking
- `/api/bookings` - Retrieve bookings (POST disabled for security)
- `/api/intake` - Submit client intake forms and send email notification
- `/api/create-payment-intent` - Initialize Stripe payment (legacy)
- `/api/webhook/stripe` - Handle Stripe webhook events

**Business Logic**
- **Complete Booking Flow**:
  1. Client selects date/time from available slots
  2. Client fills out intake form with financial situation details
  3. System creates pending booking with intake data stored in JSONB field
  4. Client redirected to Stripe Payment Link (https://book.stripe.com/28EeVd3yPaeEab84Xf0co00) with booking ID as client_reference_id
  5. After successful payment, Stripe redirects back with session_id
  6. System verifies payment status with Stripe API
  7. Booking status updated to 'confirmed'
  8. Google Calendar event created automatically on consultant's calendar
  9. Email notification sent to lc@pfclondon.uk with payment confirmation and complete intake details
- Time slot availability calculation based on Google Calendar busy times
- Hourly slots from 9 AM to 7 PM, £180 per 60-minute session
- All intake data stored in booking record (no separate intake table needed for new bookings)

### Data Storage

**Database**
- PostgreSQL via Neon serverless database
- Drizzle ORM for type-safe database queries and migrations
- Connection pooling with @neondatabase/serverless

**Schema Design**
- `bookings` table: Core booking records with client info, session details, payment status
- `client_intake` table: Detailed financial assessment data linked to bookings
- `time_slots` table: Slot availability and pricing configuration

**Data Models**
- Booking status tracking (confirmed, pending, cancelled)
- JSONB field for flexible intake data storage
- UUID primary keys for all entities

### Authentication & Authorization

**Current Implementation**
- No authentication system implemented (admin dashboard accessible without login)
- Session management placeholder via connect-pg-simple
- Future consideration: Add authentication layer for admin access

### External Dependencies

**Payment Processing**
- Stripe API (v2025-09-30.clover) for payment intents and webhook handling
- @stripe/react-stripe-js and @stripe/stripe-js for client-side payment UI
- Webhook signature verification for secure payment confirmations

**Calendar Integration**
- Google Calendar API via googleapis library
- OAuth2 authentication using Replit Connectors system
- Automatic event creation upon successful booking
- Real-time availability checking via freebusy queries

**Email Notifications**
- Gmail API via googleapis library for sending transactional emails
- OAuth2 authentication using Replit Connectors system
- Automated intake form notifications sent to lc@pfclondon.uk
- HTML-formatted emails with complete client intake data and session details

**Development Tools**
- Replit-specific plugins for runtime error overlay and dev banners
- Environment variable management for API keys (STRIPE_SECRET_KEY, DATABASE_URL, VITE_STRIPE_PUBLIC_KEY)

**Third-Party Services**
- Neon serverless PostgreSQL hosting
- Stripe payment gateway
- Google Calendar for scheduling
- Replit deployment platform with connector authentication