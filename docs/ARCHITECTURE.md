# MentorConnect Architecture
Full-stack student-mentor matching and guidance platform.
## Backend Structure (src/server)
- server.ts: Express and Socket.IO entry point
- src/server/db: Database connection and models
- src/server/middleware: Auth and request validation
- src/server/routes: REST API route handlers
- src/server/services: Business logic and matching services
- src/server/sockets: Real-time chat and session sockets
- src/server/seed.ts: Database seeding runner
- src/server/seedData.ts: Sample mentors and student profiles
## Frontend Structure (src)
- src/App.tsx: Main application layout and routing
- src/main.tsx: React root initialization
- src/types: Shared TypeScript types for mentors and mentees
- src/index.css: Global stylesheet and theme variables
