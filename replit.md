# Overview

CISE is a creative intelligence study environment - a full-stack web application that helps users balance academic learning with creative expression. The platform allows users to track study sessions, upload and organize creative works (videos, images, audio, poetry), create timelines for scheduling, and view analytics about their learning patterns. The application features a bohemian-inspired design with warm colors and elegant typography to create an inspiring environment for both study and creativity.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management with optimistic updates
- **UI Framework**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS
- **Styling**: Custom bohemian color scheme with CSS variables, Google Fonts integration (Crimson Text, Dancing Script, Inter)
- **File Uploads**: React Dropzone with drag-and-drop support for creative works
- **Charts**: Recharts for analytics visualization

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful endpoints for study sessions, creative works, timelines, analytics, and search
- **File Handling**: Multer middleware for multipart file uploads with 50MB limit
- **Development**: Vite integration for hot module replacement in development
- **Storage**: Abstracted storage interface with in-memory implementation (extensible to database)

## Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Database**: PostgreSQL (configured via DATABASE_URL environment variable)
- **Schema**: Three main entities - study sessions, creative works, and timelines with JSON fields for tags
- **Validation**: Zod schemas for runtime type validation of API inputs

## Project Structure
- **Monorepo**: Single repository with shared schema between client and server
- **Client**: React frontend in `/client` directory with component-based architecture
- **Server**: Express backend in `/server` directory with modular routes
- **Shared**: Common TypeScript types and schemas in `/shared` directory
- **Build**: Vite builds frontend, esbuild bundles backend for production

## Key Features
- Study session tracking with subjects, topics, duration, and notes
- Creative work uploads with type detection and metadata
- Timeline creation for scheduling study and creative sessions
- Analytics dashboard with charts showing balance between study and creativity
- Search functionality across all content
- Content organization with filtering and tagging systems

# External Dependencies

## Database
- **Neon Database**: Serverless PostgreSQL via `@neondatabase/serverless`
- **Drizzle Kit**: Database migrations and schema management

## UI Libraries
- **Radix UI**: Comprehensive set of unstyled, accessible components
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography
- **Recharts**: Charting library for analytics visualization

## Development Tools
- **Replit Integration**: Vite plugins for Replit environment and error handling
- **TypeScript**: Full type safety across frontend, backend, and shared code
- **ESBuild**: Fast bundling for production backend builds

## File Processing
- **Multer**: Express middleware for handling multipart/form-data file uploads
- **React Dropzone**: Drag-and-drop file upload interface

## Form Handling
- **React Hook Form**: Performance-focused form library with validation
- **Hookform Resolvers**: Integration between React Hook Form and Zod validation