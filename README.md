# HostPilotPro — Property Management Platform

**HostPilotPro** is a full-stack, multi-tenant property and finance management platform built for short-term rental and hospitality operations. It provides administrators with a centralized dashboard to monitor bookings, outstanding payments, document expiries, tasks, and financial performance across multiple properties.

Designed with scalability and operational clarity in mind, the platform focuses on actionable insights, role-based access control, and real-time visibility for growing property portfolios.

---

## Key Capabilities

- **Multi-tenant Architecture** with strict organization-level data isolation  
- **Property Management** with full CRUD workflows  
- **Booking System** with calendar-aware scheduling  
- **Task Management** with AI-assisted task generation and reminders  
- **Financial Management** including revenue, expenses, commissions, and pending payments  
- **Outstanding Payment Tracking** with status indicators and alerts  
- **Document Expiry Monitoring** for compliance and licensing  
- **Role-based Access Control** supporting 7 distinct user roles  
- **AI Assistant (Captain Cortex)** for admin insights and operational support  
- **Real-time Updates** via Supabase integration  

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
├── railway.json # Railway deployment config
├── railway-deploy.sh # One-click Railway deployment
└── DEPLOYMENT_OPTIONS.md # Deployment guide

Built in a Collaborative Environment

This project was developed in a collaborative environment, following shared architectural decisions, coding standards, and iterative improvements. Contributions focused on scalable frontend architecture, admin workflows, financial dashboards, and system integrations aligned with real-world hospitality operations.

Current Status

Multi-tenant system fully implemented

Admin dashboard and finance hub operational

AI-assisted task features integrated

Role-based access control enforced

Production-ready deployment via Railway
