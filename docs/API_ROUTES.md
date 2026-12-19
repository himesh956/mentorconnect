# API Routes Reference
## Authentication
- POST /api/auth/register: Student and mentor signup
- POST /api/auth/login: User login and session token
## Mentors & Matching
- GET /api/mentors: List and filter available mentors
- GET /api/mentors/:id: Fetch mentor profile details
- POST /api/sessions/book: Request mentorship session
- GET /api/sessions: View upcoming mentorship sessions
