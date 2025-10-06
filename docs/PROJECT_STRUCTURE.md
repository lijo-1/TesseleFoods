# Complete Project Structure

## 📁 Root Directory
```
TesseleFoods/
├── 📁 client/                       # Next.js Frontend
│   ├── 📁 app/                      # Next.js App Router
│   │   ├── 📁 (auth)/               # Authentication pages
│   │   │   └── 📁 login/            # Google OAuth login
│   │   ├── 📁 _components/          # Existing components
│   │   │   └── GoogleSignIn.tsx     # New Google OAuth component
│   │   ├── 📁 lib/                  # Frontend utilities
│   │   │   ├── 📁 api/              # API client functions
│   │   │   │   ├── client.ts        # Axios configuration
│   │   │   │   ├── auth.ts          # Auth API calls
│   │   │   │   ├── products.ts      # Product API calls
│   │   │   │   └── orders.ts        # Order API calls
│   │   │   └── 📁 supabase/         # Supabase client
│   │   │       ├── client.ts        # Supabase client setup
│   │   │       └── auth.ts          # Google OAuth helpers
│   │   └── 📁 store/                # Zustand state management
│   ├── 📁 public/                   # Static assets
│   ├── package.json                 # Client dependencies
│   ├── tsconfig.json                # Client TypeScript config
│   ├── next.config.ts               # Next.js configuration
│   ├── tailwind.config.ts           # Tailwind CSS config
│   └── env.local.example            # Client environment template
│
├── 📁 server/                       # Express.js Backend
│   ├── 📁 src/                      # Source code
│   │   ├── 📁 controllers/          # Route handlers
│   │   │   ├── authController.ts    # Google OAuth verification
│   │   │   ├── productController.ts # Product CRUD
│   │   │   ├── orderController.ts   # Order management
│   │   │   └── userController.ts    # User profile
│   │   ├── 📁 middleware/           # Express middleware
│   │   │   ├── auth.ts              # JWT verification
│   │   │   └── errorHandler.ts      # Error handling
│   │   ├── 📁 routes/               # API routes
│   │   │   ├── authRoutes.ts        # /api/auth/*
│   │   │   ├── productRoutes.ts     # /api/products/*
│   │   │   └── orderRoutes.ts       # /api/orders/*
│   │   ├── 📁 services/             # Business logic
│   │   │   ├── supabaseService.ts   # Supabase integration
│   │   │   ├── authService.ts       # Auth business logic
│   │   │   └── productService.ts    # Product business logic
│   │   └── server.ts                # Express app entry point
│   ├── package.json                 # Backend dependencies
│   ├── tsconfig.json                # TypeScript config
│   └── env.example                  # Environment template
│
├── 📁 shared/                       # Shared Code
│   ├── 📁 types/                    # TypeScript interfaces
│   │   ├── user.ts                  # User types
│   │   ├── product.ts               # Product types
│   │   └── api.ts                   # API types
│   └── 📁 constants/                # Shared constants
│       └── api.ts                   # API endpoints
│
├── 📁 docs/                         # Documentation
│   ├── ARCHITECTURE.md              # System architecture
│   ├── SETUP.md                     # Setup instructions
│   └── PROJECT_STRUCTURE.md         # This file
│
├── package.json                     # Root package.json (monorepo)
└── README.md                        # Project overview
```

## 🔄 Data Flow
```
Frontend (Next.js)
    ↓ (Google OAuth)
Supabase Authentication
    ↓ (JWT Token)
Express.js Backend
    ↓ (Database Operations)
Supabase Database
```

## 🚀 Development Commands
```bash
# Install dependencies (from root)
npm run install:all           # Install all dependencies
# OR manually:
npm install                   # Root dependencies
cd client && npm install     # Client dependencies  
cd ../server && npm install  # Server dependencies

# Development (from root)
npm run dev:client            # Client only (port 3000)
npm run dev:server            # Server only (port 8000)
npm run dev:all               # Both simultaneously

# Production (from root)
npm run build                 # Build both client and server
npm run build:client         # Build client only
npm run build:server         # Server only

# Utilities (from root)
npm run clean                 # Clean all node_modules and build files
npm run lint                  # Lint client code
```

## 📚 Learning Path
1. **Week 1**: Set up Supabase + Google OAuth
2. **Week 2**: Create basic Express server
3. **Week 3**: Implement authentication flow
4. **Week 4**: Build product API endpoints
5. **Week 5**: Connect frontend to backend
6. **Week 6**: Add order management
7. **Week 7**: Testing and deployment
