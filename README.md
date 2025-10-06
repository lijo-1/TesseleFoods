# TesseleFoods - E-commerce Platform

A modern e-commerce platform built with Next.js frontend and Express.js backend, featuring Supabase Google OAuth authentication.

## 🏗️ Project Structure
- **`client/`**: Next.js frontend with React 19, TypeScript, Tailwind CSS
- **`server/`**: Express.js backend with TypeScript and Supabase integration  
- **`shared/`**: Common types and utilities shared between client and server
- **`docs/`**: Complete project documentation

## 🚀 Quick Start

```bash
# Install all dependencies
npm run install:all

# Start both client and server
npm run dev:all
```

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 15 with App Router
- **UI**: React 19, TypeScript, Tailwind CSS
- **State**: Zustand
- **HTTP Client**: Axios

### Backend  
- **Framework**: Express.js with TypeScript
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Google OAuth
- **API Documentation**: Swagger/OpenAPI

## 📚 Documentation
- [Project Structure](docs/PROJECT_STRUCTURE.md) - Complete file organization
- [Architecture](docs/ARCHITECTURE.md) - System design and data flow
- [Setup Guide](docs/SETUP.md) - Environment setup instructions
- [Development](docs/DEVELOPMENT.md) - Development workflow

## 🎯 Learning Goals
This project is designed to teach:
- **Backend Development**: Express.js, API design, middleware
- **Authentication**: OAuth flows, JWT tokens, security
- **Database Operations**: Supabase integration, data modeling
- **Full-Stack Integration**: Client-server communication
- **Modern Development**: TypeScript, monorepo structure

## 📋 Development Commands

```bash
# Development
npm run dev:client           # Frontend only
npm run dev:server           # Backend only  
npm run dev:all             # Both simultaneously

# Production
npm run build               # Build both
npm run start:client        # Start frontend
npm run start:server        # Start backend

# Utilities
npm run clean               # Clean all builds
npm run lint                # Lint code
```

## 🔐 Authentication Flow
1. User clicks "Sign in with Google" 
2. Supabase handles OAuth popup
3. Frontend receives JWT token
4. Backend verifies JWT for protected routes

## 🚀 Next Steps
1. Set up Supabase project and Google OAuth
2. Implement basic Express server
3. Create authentication components
4. Build product API endpoints
5. Connect frontend to backend

---

**Built with ❤️ for learning backend development while creating a real e-commerce application.**
