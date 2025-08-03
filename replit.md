# Overview

This is a full-stack web application for a hosting service management platform. The application enables users to manage hosting services, submit support tickets, track invoices, and purchase tokens through a modern web interface. Built with React frontend and Express backend, it features user authentication via Replit Auth, comprehensive service management, and a token-based billing system.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client is built with **React 18** using **TypeScript** and follows a component-based architecture. The UI is constructed with **shadcn/ui** components built on top of **Radix UI primitives** and styled with **TailwindCSS**. The application uses **Wouter** for client-side routing instead of React Router, providing a lightweight navigation solution.

State management is handled through **TanStack Query (React Query)** for server state management, eliminating the need for Redux or other global state solutions. The query client handles caching, background updates, and error handling for API calls.

The frontend structure separates concerns with dedicated directories for components, pages, hooks, and utilities. Custom hooks like `useAuth` and `useToast` provide reusable functionality across components.

## Backend Architecture
The server is built with **Express.js** and follows RESTful API principles. The application uses a modular structure with separate files for routes, storage, and database operations.

Authentication is handled through **Replit Auth** using OpenID Connect, providing secure user authentication without implementing custom auth logic. Session management uses **express-session** with PostgreSQL session storage.

The API layer provides endpoints for:
- User authentication and profile management
- Service CRUD operations
- Ticket system with messaging
- Invoice management
- Token transactions
- Quote requests

## Data Storage
The application uses **PostgreSQL** as the primary database with **Drizzle ORM** for type-safe database operations. The database connection is established through **Neon Database** serverless PostgreSQL.

The schema includes tables for:
- Users (with Replit Auth integration)
- Services (hosting products)
- Tickets (support system)
- Invoices (billing)
- Tokens (credit system)
- Quotes (custom requests)
- Sessions (authentication)

Drizzle provides schema validation through **drizzle-zod** integration, ensuring type safety between database operations and API endpoints.

## Development Toolchain
The project uses **Vite** as the build tool for fast development and optimized production builds. **TypeScript** provides type safety across the entire stack with shared types between frontend and backend.

The build process separates client and server builds, with the client building to static assets and the server bundling with **esbuild** for production deployment.

# External Dependencies

## Database
- **Neon Database**: Serverless PostgreSQL hosting
- **Drizzle ORM**: Type-safe database toolkit
- **connect-pg-simple**: PostgreSQL session store

## Authentication
- **Replit Auth**: OpenID Connect authentication provider
- **openid-client**: OpenID Connect client library
- **Passport.js**: Authentication middleware

## UI Framework
- **Radix UI**: Unstyled accessible UI primitives
- **shadcn/ui**: Pre-built component library
- **TailwindCSS**: Utility-first CSS framework
- **Lucide React**: Icon library

## State Management
- **TanStack Query**: Server state management
- **React Hook Form**: Form state management

## Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type checking and development experience
- **ESBuild**: Fast JavaScript bundler for production