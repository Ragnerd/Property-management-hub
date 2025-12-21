# HostPilotPro — Property Management Platform

HostPilotPro is a full-stack, multi-tenant property and finance management platform built for short-term rental and hospitality operations. It provides administrators with a centralized interface to manage properties, bookings, tasks, documents, and financial performance across multiple organizations.

The system is designed with scalability, operational clarity, and role-based access control in mind, supporting real-world hospitality workflows and multi-property portfolios.

---

## Core Features

- Multi-tenant architecture with organization-level data isolation
- Property management with full CRUD workflows
- Booking management with date-based scheduling
- Task management with AI-assisted task generation
- Financial tracking for revenue, expenses, commissions, and pending payments
- Outstanding payment monitoring with status indicators
- Document expiry alerts for licenses and compliance
- Role-based access control (7 user roles)
- AI assistant (Captain Cortex) for administrative support
- Optional real-time updates via Supabase

---

## Tech Stack

### Frontend
- React 18
- TypeScript
- Wouter
- TanStack Query

### Backend
- Express.js
- TypeScript

### Database
- PostgreSQL
- Drizzle ORM

### UI & Styling
- Tailwind CSS
- shadcn/ui
- Radix UI

### Authentication
- OpenID Connect (Replit Auth)

### AI
- OpenAI API integration (GPT-4o compatible)

### Deployment
- Railway
- Replit Deployments

---

## Project Structure

├── client/ # React frontend
├── server/ # Express backend
├── shared/ # Shared schemas and types
├── railway.json # Railway configuration
├── railway-deploy.sh # Railway deployment script
└── DEPLOYMENT_OPTIONS.md # Deployment documentation

yaml
Copy code

---

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL database

### Install Dependencies
```bash
npm install
Start Development Server
bash
Copy code
npm run dev
Database Setup
Push database schema using Drizzle:

bash
Copy code
npm run db:push
Deployment
Railway
bash
Copy code
./railway-deploy.sh
Replit
Deploy using the Deploy button from the Replit interface.

Environment Variables
env
Copy code
DATABASE_URL=your_postgresql_url
SESSION_SECRET=your_session_secret

OPENAI_API_KEY=your_openai_key          # Required for AI-assisted features

SUPABASE_URL=your_supabase_url          # Optional
SUPABASE_ANON_KEY=your_supabase_key     # Optional
Documentation
Railway Deployment Guide

Deployment Options

Project Architecture

Collaboration
This project was developed in a collaborative environment, following shared architectural decisions, coding standards, and iterative improvements. Contributions focused on frontend architecture, admin workflows, financial dashboards, and system integrations aligned with real hospitality use cases.

Current State
Multi-tenant system implemented

Admin dashboard and finance hub operational

Role-based access control enforced

AI-assisted features integrated

Production deployment supported via Railway

License
MIT License
