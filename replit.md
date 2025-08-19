# Fitness Tracker Application

## Overview

This is a mobile-first fitness tracking application built with React, TypeScript, Express.js, and Drizzle ORM. The app allows users to log activities, track daily progress against goals, and visualize fitness data through charts and activity rings. It features a clean, modern interface optimized for mobile devices with comprehensive fitness tracking capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management and caching
- **UI Framework**: Radix UI components with shadcn/ui design system
- **Styling**: Tailwind CSS with custom design tokens and mobile-first responsive design
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **API Design**: RESTful API endpoints for activities, daily stats, and goals
- **Development Server**: Integrated Vite middleware for seamless full-stack development
- **Data Storage**: In-memory storage implementation with interface for future database integration
- **Error Handling**: Centralized error handling with structured error responses

### Database Schema Design
- **ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations
- **Schema Structure**:
  - `activities` table: Stores workout and activity records with type, duration, and calories
  - `daily_stats` table: Aggregated daily metrics including steps, calories, and workout minutes
  - `goals` table: User-defined targets for different fitness metrics with current progress tracking
- **Data Validation**: Zod schemas for runtime type checking and API request validation

### Component Architecture
- **Layout Components**: Mobile header, bottom navigation, and responsive containers
- **Dashboard Components**: Activity rings, progress charts, recent activities overview
- **Modal System**: Activity logging modal with form validation and type selection
- **UI Components**: Comprehensive set of reusable components based on Radix UI primitives

### State Management Pattern
- **Server State**: TanStack Query for API data fetching, caching, and synchronization
- **Local State**: React hooks for component-level state management
- **Form State**: React Hook Form with Zod validation for type-safe form handling
- **Query Invalidation**: Automatic cache invalidation on data mutations for consistency

## External Dependencies

### UI and Styling
- **Radix UI**: Headless UI components for accessibility and customization
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Type-safe component variant management

### Data and API
- **TanStack React Query**: Server state management and data synchronization
- **React Hook Form**: Form state management with validation
- **Zod**: Runtime type validation and schema definition
- **Date-fns**: Date manipulation and formatting utilities

### Charts and Visualization
- **Recharts**: React charting library for fitness data visualization
- **Custom Activity Rings**: SVG-based circular progress indicators

### Development Tools
- **TypeScript**: Static type checking and enhanced developer experience
- **Vite**: Fast build tool with hot module replacement
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS integration

### Database Integration
- **Drizzle ORM**: Type-safe database operations and migrations
- **Neon Database Serverless**: PostgreSQL database service (configured but not actively used)
- **Drizzle Kit**: Database migration and schema management tools