This activity is a simple authentication REST API built with Express.js and MySQL, demonstrating signup, login, logout (token revocation), and profile retrieval.
This project uses JWT for authentication and bcrypt for password hashing.

**Step 1 — Create the database**
Create a database named lab_auth.
Inside it, create two tables: users and revoked_tokens.
(Optional) Create a dedicated MySQL user with access to lab_auth.
Sanity check: database lab_auth exists, with both tables created.

**Step 2 — Initialize the project**
Create a folder lab-auth-api and go into it.
Initialize with npm and install dependencies: Express, MySQL2, dotenv, cors, bcryptjs, jsonwebtoken, uuid, plus nodemon for development.
Update package.json so you have two scripts:
start → run server normally
dev → run with nodemon

**Step 3 — Project structure**
Create these folders and files:
controllers/authController.js
routes/authRoutes.js
middleware/auth.js
config/db.js
.env and .env.example
.gitignore
server.js

*Add node_modules/ and .env to .gitignore.*



**📡 API Endpoints**
*Public*
POST /api/auth/signup → Register new user
POST /api/auth/login → Authenticate user, returns JWT
*Protected (require Authorization: Bearer <token>)*
GET /api/profile → Get user profile
POST /api/auth/logout → Revoke JWT
