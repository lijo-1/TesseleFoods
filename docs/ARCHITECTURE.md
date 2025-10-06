# TesseleFoods Architecture

## Project Structure
```
TesseleFoods/
├── client/                 # Next.js frontend
│   ├── app/               # Next.js App Router
│   ├── public/            # Static assets
│   └── package.json       # Client dependencies
├── server/                 # Express.js backend
│   ├── src/               # Server source code
│   └── package.json       # Server dependencies
├── shared/                 # Shared types and utilities
├── docs/                   # Documentation
└── package.json           # Root monorepo configuration
```

## Authentication Flow
1. User clicks "Sign in with Google" on frontend
2. Supabase handles Google OAuth popup
3. Frontend receives JWT token from Supabase
4. Frontend sends requests to Express backend with JWT
5. Express middleware verifies JWT with Supabase
6. Protected routes accessible

## Data Flow
Frontend → Express API → Supabase Database

## Learning Path
1. Set up Supabase Google OAuth
2. Create basic Express server
3. Implement authentication middleware
4. Build product API endpoints
5. Connect frontend to backend
