# Development Workflow

## Quick Start
```bash
# 1. Install all dependencies
npm run install:all

# 2. Start both client and server
npm run dev:all
```

## Individual Development
```bash
# Work on frontend only
npm run dev:client

# Work on backend only  
npm run dev:server
```

## Project URLs
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **API Documentation**: http://localhost:8000/docs (when implemented)

## Development Flow
1. **Frontend changes**: Edit files in `client/app/`
2. **Backend changes**: Edit files in `server/src/`
3. **Shared types**: Edit files in `shared/types/`
4. **Hot reload**: Both client and server auto-restart on changes

## Common Commands
```bash
# Clean everything and reinstall
npm run clean
npm run install:all

# Build for production
npm run build

# Lint code
npm run lint
```

## File Organization Tips
- **Client components**: `client/app/_components/`
- **API calls**: `client/app/lib/api/`
- **Server routes**: `server/src/routes/`
- **Business logic**: `server/src/services/`
- **Shared types**: `shared/types/`

## Next Steps for Implementation
1. Set up Supabase project
2. Configure Google OAuth
3. Implement basic Express server
4. Create authentication flow
5. Build product API endpoints
