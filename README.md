
# HireSense – AI Resume Analyzer & Recruitment Platform

*HireSense* is a full-stack MERN application designed to streamline candidate screening and resume evaluation. Candidates can upload PDF resumes to receive automated ATS (Applicant Tracking System) scoring, skill gap analysis, and job-role matching, while recruiters can post roles, manage applications, and compare candidate profiles.

---

## Core Features & User Workflows

* *Role-Based Authentication & Security:* Secure Student and Recruiter registration/login powered by bcryptjs password hashing and JSON Web Tokens (JWT).
* *PDF Resume Upload & Parsing:* Multi-part PDF upload handling via Multer with strict MIME-type validation (application/pdf), 5 MB file-size limits, and automated text extraction using pdf-parse.
* *Automated ATS Scoring & Skill Analysis:* Evaluates extracted resume text against target job roles, computes ATS compatibility scores, highlights missing skills, and checks writing readability (write-good).
* *Recruiter & Candidate Dashboards:* Dedicated workflows for students (resume comparison, job matching, interview prep) and recruiters (posting jobs, reviewing applicants, candidate comparison).
* *Centralized Validation & Error Handling:* Express error-handling middleware returning structured HTTP 400/401/403/415/500 JSON responses for invalid inputs, corrupt/oversized PDFs, and unauthorized requests.

---

## Technologies Used

* *Frontend:* React.js (Vite), React Router, Context API, Tailwind CSS, Axios
* *Backend:* Node.js, Express.js
* *Database:* MongoDB Atlas & Mongoose ODM
* *File Processing & Analysis:* multer, pdf-parse, write-good
* *Security & Auth:* jsonwebtoken (JWT), bcryptjs, cors, dotenv
* *Testing & AI Tooling:* Jest, Supertest, *CodeZero (frigga.code0) VS Code Extension*

---

## Application Architecture

text
HireSense-ResumeAnalyzer-Recruitment-Platform/
├── client/                     # React + Vite frontend
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── context/            # Auth & application state management
│   │   ├── pages/              # Student & Recruiter dashboards, Resume Upload, Job Matching
│   │   ├── App.jsx             # Client-side routing
│   │   └── main.jsx            # Entry point
│   └── package.json
├── server/                     # Node.js + Express REST API
│   ├── config/                 # MongoDB Atlas connection setup
│   ├── controllers/            # Auth, Resume Analysis & Job logic
│   ├── middleware/             # JWT auth, Multer upload limits & error handler
│   ├── models/                 # Mongoose schemas (User, Resume, Job)
│   ├── routes/                 # REST API endpoints (/api/auth, /api/resumes, /api/jobs)
│   ├── utils/                  # ATS scoring & text parsing helpers
│   ├── tests/                  # Jest + Supertest API integration tests
│   ├── .env.example            # Environment variable template
│   ├── server.js               # Express server entry point
│   └── package.json
├── screenshots/                # Application & CodeZero workflow screenshots
└── README.md


---

## Setup & Installation Instructions

### Prerequisites
* *Node.js* (v18+ recommended) and *npm*
* *MongoDB Atlas* cluster URI (or local MongoDB instance)

### 1. Clone the Repository
bash
git clone https://github.com
cd HireSense-ResumeAnalyzer-Recruitment-Platform


### 2. Configure Backend Environment Variables
Create a .env file inside the server/ directory based on server/.env.example:
bash
cp server/.env.example server/.env

Update server/.env with your credentials:
env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key


### 3. Install Dependencies
bash
# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install


---

## Instructions to Run the Application

1. *Start the Backend Server (http://localhost:5000):*
   bash
   cd server
   npm start
   
   (Confirm the terminal logs Server running on port 5000 and MongoDB Connected.)

2. *Start the Frontend Client (http://localhost:5173):*
   Open a second terminal window:
   bash
   cd client
   npm run dev
   

3. *Run Automated API Integration Tests:*
   bash
   cd server
   npm test
   

---

## Screenshots & Demonstration

### Application UI
* *Landing Page:*
  ![Landing Page](screenshots/landing_page.png)
* *Student Dashboard & ATS Score Breakdown:*
  ![Student Dashboard](screenshots/Student_dashboard.png)
  ![ATS Score](screenshots/ATS_score.png)
* *Skill Gap Analysis & Job Role Matching:*
  ![Skill Analysis](screenshots/skill_analysis.png)
  ![Job Matching](screenshots/job_matching.png)
* *Recruiter Dashboard:*
  ![Recruiter Dashboard](screenshots/recruiter_dashboard.png)

### CodeZero (Code0) AI Development Workflows
* *CodeZero Repository Dependency Graph (11 nodes · 12 edges):*
  ![CodeZero Dependency Graph](screenshots/codezero_graph.png)
* *CodeZero Planned Mode & Automated Integration Tests:*
  ![CodeZero Tasks and Tests](screenshots/codezero_tasks.png)
* Full CodeZero (Code0) Session Logs & Screenshots:* View all captured workflow screenshots in the [screenshots/](./screenshots) folder.

---

## Known Limitations

* *PDF Format Support:* Currently supports text-based .pdf files; scanned image-only PDFs without embedded OCR text will return an empty-text validation error.
* *Keyword-Based ATS Heuristics:* ATS scoring relies on rule-based keyword matching and write-good readability checks rather than semantic LLM embeddings.
* *Local File Storage:* Uploaded resumes are processed via Multer on the server filesystem rather than cloud object storage (such as AWS S3).

---

## AI Development Experience (Code0 / CodeZero VS Code Extension)

Throughout development, I used the *CodeZero (frigga.code0) VS Code Extension* to map the codebase, audit edge cases, strengthen validation/security, and generate integration tests.

### 1. Cross-Layer Architecture & Data Flow Mapping (Code Graph & Functions)
* *How Code0 Helped:* Indexed the full repository in *CodeZero's Dependency Graph* (mapping 11 nodes and 12 edges across client and server) and traced the complete end-to-end resume upload and ATS scoring flow from React components through Express routes, Multer middleware, pdf-parse, and Mongoose models.
* *What I Independently Verified:* Manually inspected the API routes in server/routes and frontend requests in client/src to confirm matching endpoint paths, HTTP methods, and active MongoDB Atlas persistence.
* *Final Outcome:* Verified clean separation of concerns across frontend and backend modules and identified missing validation checks for malformed or non-PDF uploads.

### 2. File Upload Validation & Centralized Error Handling (Planned Mode)
* *How Code0 Helped:* Used CodeZero's *Planned Mode* to audit Express routes and upload middleware, generating a phased refactor plan to enforce a 5 MB file size limit in uploadMiddleware.js, wrap pdf-parse in try/catch blocks, and register centralized Express error middleware.
* *What I Independently Verified:* Tested edge cases locally by submitting missing form fields, non-PDF .txt files, and corrupt PDFs to verify clean 400/415 JSON error responses instead of unhandled server crashes.
* *Final Outcome:* Eliminated unhandled promise rejections during malformed file uploads and standardized backend API error responses.

### 3. Security & Query Sanitization Audit (Security Reviewer & Planned Mode)
* *How Code0 Helped:* Audited JWT authentication middleware, CORS headers, and MongoDB query parameters for vulnerabilities, flagging missing role checks on protected routes and potential regex metacharacter crashes (ReDoS) in job search queries.
* *What I Independently Verified:* Tested protected endpoints with missing/invalid JWT tokens (401/403) and passed regex special characters (.*, [) into job search query parameters to verify safe handling.
* *Final Outcome:* Hardened role verification in auth middleware and sanitized job search query filters.

### 4. Automated API Integration Testing (Test Writer & Tasks)
* *How Code0 Helped:* Generated and executed a structured *Jest + Supertest* integration test suite (tests/auth.test.js, tests/resume.test.js, tests/job.test.js) covering user registration/login, valid PDF uploads, non-numeric CGPA/invalid role rejection, oversized files (>5 MB), and regex query safety.
* *What I Independently Verified:* Reviewed every test assertion independently and ran npm test locally in the terminal to confirm all test cases passed against the Express application.
* *Final Outcome:* Established repeatable automated test coverage across all core authentication, resume analysis, and job search workflows.