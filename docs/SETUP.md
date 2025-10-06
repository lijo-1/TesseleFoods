# Setup Instructions

## Prerequisites
- Node.js 18+
- Supabase account
- Google Cloud Console account (for OAuth)

## 1. Supabase Setup
1. Create new Supabase project
2. Enable Google OAuth in Authentication settings
3. Copy project URL and anon key

## 2. Google OAuth Setup
1. Go to Google Cloud Console
2. Create OAuth 2.0 credentials
3. Add authorized redirect URIs for Supabase

## 3. Environment Variables
Create `.env.local` in root and `.env` in server/ with required variables

## 4. Install Dependencies
```bash
# From root directory - installs all dependencies
npm run install:all

# OR manually:
npm install                   # Root dependencies
cd client && npm install     # Client dependencies
cd ../server && npm install  # Server dependencies
```

## 5. Run Development Servers
```bash
# From root directory:
npm run dev:all              # Both client and server
npm run dev:client           # Client only (port 3000)
npm run dev:server           # Server only (port 8000)
```
