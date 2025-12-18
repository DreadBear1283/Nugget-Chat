# ChatVerse - Real-time Messaging Application

## Overview

ChatVerse is a real-time chat application built with React and Express that supports both 1-to-1 direct messaging and public/private server-based group conversations. The application features WebSocket-based real-time communication, an iOS-inspired dark mode UI design, and a three-column layout for navigating servers, conversations, and active chats.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state, React hooks for local state
- **Styling**: Tailwind CSS with shadcn/ui component library (New York style variant)
- **Design System**: iOS-style dark mode with glass morphism effects, following Apple Human Interface Guidelines
- **Build Tool**: Vite with hot module replacement

The frontend follows a component-based architecture with:
- `/pages` - Route-level components (ChatApp, NotFound)
- `/components/chat` - Chat-specific UI components (MessageBubble, ServerListItem, etc.)
- `/components/ui` - Reusable shadcn/ui primitives
- `/hooks` - Custom React hooks including WebSocket management
- `/lib` - Utility functions and API client configuration

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Real-time Communication**: Native WebSocket (ws library) for bidirectional messaging
- **API Style**: RESTful endpoints for CRUD operations, WebSocket for real-time events
- **Server Structure**: Single entry point with modular route registration

Key server modules:
- `server/routes.ts` - REST API endpoints and WebSocket message handling
- `server/storage.ts` - Data access layer with in-memory storage implementation
- `server/static.ts` - Production static file serving
- `server/vite.ts` - Development server with Vite middleware

### Data Storage
- **Schema Definition**: Drizzle ORM with PostgreSQL dialect
- **Current Implementation**: In-memory storage (MemStorage class) for development
- **Database Ready**: Schema defined in `shared/schema.ts` with Drizzle migrations configured
- **Tables**: users, servers, serverMembers, messages

The storage layer uses an interface pattern (IStorage) allowing easy swap between in-memory and database implementations.

### Real-time Communication Pattern
- WebSocket connection established on client mount
- Authentication via message payload (userId, username) - required before messaging
- Message types: auth, server_message, direct_message, typing indicators
- Online presence tracking via connected users map
- Broadcast patterns scoped to server members only

### Security Model
- WebSocket authentication required before processing any messages
- Private servers require invite code to join; membership validated on all operations
- Public servers auto-enroll users as members when they first access/send messages
- Direct messages only delivered to sender and explicit recipient
- All broadcasts scoped to registered server members only

### Build and Deployment
- Development: `tsx` for TypeScript execution, Vite dev server with HMR
- Production: esbuild for server bundle, Vite for client build
- Output: `dist/` directory with `index.cjs` (server) and `public/` (client assets)

## External Dependencies

### Database
- **PostgreSQL**: Primary database (requires DATABASE_URL environment variable)
- **Drizzle ORM**: Type-safe database queries and schema management
- **drizzle-kit**: Migration tooling (`npm run db:push`)

### Frontend Libraries
- **@tanstack/react-query**: Server state management and caching
- **@radix-ui/***: Accessible UI primitives (dialogs, dropdowns, scroll areas, etc.)
- **shadcn/ui**: Pre-built component library using Radix primitives
- **lucide-react**: Icon library
- **date-fns**: Date formatting utilities
- **zod**: Runtime type validation

### Backend Libraries
- **ws**: WebSocket server implementation
- **express-session**: Session management (with connect-pg-simple for PostgreSQL sessions)
- **drizzle-zod**: Schema-to-Zod type generation

### Development Tools
- **Vite**: Frontend build and dev server
- **esbuild**: Production server bundling
- **TypeScript**: Type checking across full stack
- **Tailwind CSS**: Utility-first styling with custom configuration