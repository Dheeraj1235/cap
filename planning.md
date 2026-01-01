# SkillTree AI - Full Platform Implementation Plan

## Overview
Building a comprehensive AI-powered learning platform that combines formal education across multiple subjects (Physics, Mathematics, Chemistry, Biology, Programming, English, Electronics & Communication) with advanced career-focused paths (Cyber Security, Cloud Computing, AI, Programming). The platform features an intelligent AI instructor, AR/VR simulations, progress tracking, resume analysis with ATS scoring, skill gap identification, and job recommendations. Accessible on both mobile and laptop devices.

**Tech Stack:** React (frontend), Python/Flask (backend), SQLite (database)

## Current State Analysis
Repository is empty (greenfield project):
- Location: `/workspace/cmjuybqmk002yilr3h7l3rh55/skilltree`
- Only contains: README.md (placeholder) and .gitignore (Node.js template)
- No existing code, frameworks, or dependencies

## Desired End State
A fully functional learning platform where:
- Users can register, login, and select learning paths
- AI instructor guides learners through subjects with adaptive teaching
- Interactive lessons with real-time feedback and progress tracking
- AR/VR simulations for hands-on practice (web-based AR/VR)
- Resume upload, ATS scoring, skill gap analysis
- Job recommendations based on completed skills
- Mobile-responsive UI working on phones and laptops
- All data persisted in SQLite database

---

## Architecture Overview

### Project Structure (Monorepo)
```
skilltree/
├── frontend/          # React application
│   ├── src/
│   ├── public/
│   └── package.json
├── backend/           # Python/Flask API
│   ├── app/
│   ├── requirements.txt
│   └── database.db
├── README.md
└── .gitignore
```

### Frontend (React)
- **Framework:** React 18 with Vite (fast dev server and builds)
- **Routing:** React Router v6 for SPA navigation
- **State Management:** React Context API + hooks (useState, useReducer)
- **Styling:** Tailwind CSS (rapid responsive design)
- **AR/VR Libraries:**
  - React-Three-Fiber + Three.js (interactive 3D visualizations and simulations)
  - A-Frame (immersive VR experiences for supported devices)
- **HTTP Client:** Axios for API communication
- **Mobile-first:** Responsive breakpoints (mobile, tablet, laptop, desktop)

### Backend (Python/Flask)
- **Framework:** Flask 3.x with Flask-CORS
- **API Design:** RESTful endpoints with JSON responses
- **AI Integration:** OpenAI API (GPT-4) for intelligent instructor
- **Authentication:** JWT tokens (Flask-JWT-Extended)
- **Resume Parsing:** PyPDF2 + python-docx for file extraction
- **ATS Analysis:** Custom scoring algorithm with keyword matching
- **Database ORM:** SQLite3 (Python native library)

### Database (SQLite)
- **File:** backend/database.db
- **Tables:** users, courses, modules, lessons, user_progress, skills, user_skills, resumes, jobs
- **Relationships:** Normalized schema with foreign keys
- **Initialization:** SQL schema file (schema.sql) for reproducible setup

### External Integrations
- **OpenAI API:** GPT-4 for AI instructor personality and adaptive teaching
- **Three.js:** 3D rendering engine for simulations
- **A-Frame:** WebXR framework for VR mode
- **Job APIs (Future):** LinkedIn, Indeed, or custom job database

---

## Backend Implementation Structure

**Base Directory:** `backend/`

### Directory Structure
```
backend/
├── app/
│   ├── __init__.py
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── courses.py
│   │   ├── ai.py
│   │   ├── progress.py
│   │   ├── resume.py
│   │   └── jobs.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── ai_service.py
│   │   ├── resume_service.py
│   │   └── job_matcher.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── database.py
│   └── utils/
│       ├── __init__.py
│       ├── auth.py
│       └── validators.py
├── uploads/
│   └── resumes/
├── database.db
├── schema.sql
├── seed_data.sql
├── requirements.txt
├── .env.example
└── run.py
```

---

### Core Files

**File:** `backend/run.py`
- Flask application entry point
- Initialize Flask app
- Register blueprints (routes)
- Configure CORS
- Set up error handlers
- Run development server on port 5000

**File:** `backend/app/__init__.py`
- Create Flask app factory
- Load environment variables from .env
- Initialize database connection
- Configure Flask-JWT-Extended
- Register all route blueprints

**File:** `backend/requirements.txt`
```text
Flask==3.0.0
Flask-CORS==4.0.0
Flask-JWT-Extended==4.6.0
bcrypt==4.1.2
openai==1.12.0
PyPDF2==3.0.1
python-docx==1.1.0
python-magic==0.4.27
```

**File:** `backend/.env.example`
```
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=your-secret-key-here-change-in-production
JWT_SECRET_KEY=your-jwt-secret-here-change-in-production
OPENAI_API_KEY=sk-your-openai-api-key
DATABASE_PATH=database.db
UPLOAD_FOLDER=uploads
MAX_UPLOAD_SIZE=5242880
```

---

### Database Management

**File:** `backend/schema.sql`
- Contains all CREATE TABLE statements
- Run on first setup to initialize database
- Use SQLite3 command: `sqlite3 database.db < schema.sql`

**File:** `backend/seed_data.sql`
- Initial data population
- Insert default courses (Physics, Math, Chemistry, etc.)
- Insert modules for each course
- Insert sample lessons
- Insert skills for each course
- Map skills to courses in course_skills table
- Create admin test user (optional)

**File:** `backend/app/models/database.py`
- Database connection helper functions
- `get_db_connection()`: Returns SQLite connection
- `query_db(query, args, one=False)`: Execute SELECT queries
- `execute_db(query, args)`: Execute INSERT/UPDATE/DELETE
- `init_db()`: Initialize database from schema.sql
- Context manager for transactions

**Example Usage:**
```python
from app.models.database import query_db, execute_db

# Query
users = query_db("SELECT * FROM users WHERE email = ?", [email], one=True)

# Insert
execute_db("INSERT INTO user_progress (user_id, lesson_id, status) VALUES (?, ?, ?)",
           [user_id, lesson_id, "in_progress"])
```

---

### Authentication Implementation

**File:** `backend/app/utils/auth.py`
- Password hashing with bcrypt
- JWT token generation and validation
- Decorator: `@jwt_required()` for protected routes
- Token payload: `{'user_id': id, 'email': email}`

**Functions:**
```python
def hash_password(password):
    """Hash password using bcrypt"""
    return bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())

def verify_password(password, hashed):
    """Verify password against hash"""
    return bcrypt.checkpw(password.encode('utf-8'), hashed)

def create_access_token(user_id, email):
    """Generate JWT token with 24-hour expiration"""
    # Uses Flask-JWT-Extended
```

---

### Service Layer

**File:** `backend/app/services/ai_service.py`

**Functions:**
```python
def get_user_context(user_id):
    """Build user profile context for AI"""
    # Query user_skills, user_progress
    # Calculate skill levels, recent activity
    # Return context dict

def get_lesson_context(lesson_id):
    """Get lesson details for AI context"""
    # Query lessons, modules, courses
    # Return lesson content and metadata

def get_conversation_history(user_id, lesson_id, limit=10):
    """Retrieve recent conversation history"""
    # Query ai_conversations
    # Return list of messages

def call_openai_api(messages, temperature=0.7, max_tokens=500):
    """Make API call to OpenAI"""
    # Use openai library
    # Handle errors gracefully
    # Return response text

def process_chat_message(user_id, message, lesson_id=None, context=None):
    """Main function to handle AI chat"""
    # Build system prompt
    # Get conversation history
    # Prepare messages array
    # Call OpenAI
    # Store messages in database
    # Return AI response
```

**File:** `backend/app/services/resume_service.py`

**Functions:**
```python
def save_uploaded_file(file, user_id):
    """Save file to uploads/resumes/ directory"""

def extract_text(file_path):
    """Extract text from PDF or DOCX"""

def extract_skills(resume_text):
    """Parse skills from text using keyword matching"""

def calculate_ats_score(resume_text, extracted_skills, file_type):
    """Calculate comprehensive ATS score"""

def analyze_resume(file_path, user_id):
    """Main function: extract, analyze, score, store"""
    # Calls all other functions
    # Returns complete analysis
```

**File:** `backend/app/services/job_matcher.py`

**Functions:**
```python
def get_user_skills(user_id, min_mastery=30):
    """Get user's qualified skills"""

def calculate_match_score(user_skills, job_requirements):
    """Calculate percentage match"""

def generate_recommendations(user_id, limit=10):
    """Get personalized job recommendations"""
    # Query user_skills
    # Query jobs
    # Calculate matches
    # Sort by score
    # Store in user_job_recommendations
    # Return top results
```

---

### Route Implementations

Each route file (auth.py, courses.py, etc.) follows this pattern:

1. Import Flask Blueprint
2. Create blueprint instance
3. Define route handlers
4. Use decorators: `@jwt_required()` for protected routes
5. Validate request data
6. Call service layer functions
7. Return JSON responses
8. Handle errors with try/except

**Example Pattern:**
```python
from flask import Blueprint, request, jsonify
from flask_jwt_extended import jwt_required, get_jwt_identity

from app.services import course_service
from app.utils.validators import validate_course_id

courses_bp = Blueprint('courses', __name__)

@courses_bp.route('/api/courses', methods=['GET'])
@jwt_required()
def get_courses():
    try:
        user_id = get_jwt_identity()
        category = request.args.get('category')

        courses = course_service.get_courses(user_id, category)
        return jsonify({'courses': courses}), 200

    except Exception as e:
        return jsonify({'error': str(e)}), 500
```

---

### Validation Utilities

**File:** `backend/app/utils/validators.py`

**Functions:**
```python
def validate_email(email):
    """Check email format using regex"""

def validate_password(password):
    """Ensure password meets requirements (min 8 chars)"""

def validate_file_type(filename):
    """Check if file extension is allowed"""

def validate_file_size(file):
    """Check if file is under max size"""
```

---

### Error Handling

**Global Error Handlers in `app/__init__.py`:**

```python
@app.errorhandler(400)
def bad_request(e):
    return jsonify({'error': 'Bad request'}), 400

@app.errorhandler(401)
def unauthorized(e):
    return jsonify({'error': 'Unauthorized'}), 401

@app.errorhandler(404)
def not_found(e):
    return jsonify({'error': 'Resource not found'}), 404

@app.errorhandler(500)
def internal_error(e):
    return jsonify({'error': 'Internal server error'}), 500
```

---

### CORS Configuration

**In `app/__init__.py`:**
```python
from flask_cors import CORS

CORS(app, resources={
    r"/api/*": {
        "origins": ["http://localhost:5173"],  # Vite dev server
        "methods": ["GET", "POST", "PUT", "DELETE"],
        "allow_headers": ["Content-Type", "Authorization"]
    }
})
```

For production, update origins to deployed frontend URL

## Database Schema

**File Location:** `backend/database.db`
**Initialization Script:** `backend/schema.sql`

### Table: users
Stores user account information and authentication credentials.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    full_name TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active INTEGER DEFAULT 1
);
```

### Table: courses
Top-level subjects (Physics, Math, Chemistry, etc.)

```sql
CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    category TEXT NOT NULL,  -- 'formal' or 'career_path'
    icon_url TEXT,
    display_order INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Initial Data:**
- Formal: Physics, Mathematics, Chemistry, Biology, Programming, English, Electronics & Communication
- Career Paths: Cyber Security,Cloud Computing, Artificial Intelligence, Advanced Programming

### Table: modules
Sections within each course (e.g., "Mechanics" in Physics)

```sql
CREATE TABLE modules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_id INTEGER NOT NULL,
    title TEXT NOT NULL,
    description TEXT,
    display_order INTEGER,
    FOREIGN KEY (course_id) REFERENCES courses(id)
);
```

### Table: lessons
Individual learning units within modules

```sql
CREATE TABLE lessons (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    module_id INTEGER NOT NULL,
    title TEXT NOT NULL,
    content TEXT NOT NULL,  -- Markdown/HTML lesson content
    lesson_type TEXT DEFAULT 'text',  -- 'text', 'video', 'simulation', 'quiz'
    simulation_config TEXT,  -- JSON config for AR/VR simulations
    display_order INTEGER,
    estimated_minutes INTEGER,
    FOREIGN KEY (module_id) REFERENCES modules(id)
);
```

### Table: user_progress
Tracks completion status for each lesson

```sql
CREATE TABLE user_progress (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    lesson_id INTEGER NOT NULL,
    status TEXT DEFAULT 'not_started',  -- 'not_started', 'in_progress', 'completed'
    completion_percentage INTEGER DEFAULT 0,
    score INTEGER,  -- For quizzes/assessments (0-100)
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    last_accessed TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (lesson_id) REFERENCES lessons(id),
    UNIQUE(user_id, lesson_id)
);
```

### Table: skills
Individual skills that can be mastered

```sql
CREATE TABLE skills (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    category TEXT,  -- 'technical', 'soft_skill', 'certification'
    description TEXT
);
```

### Table: user_skills
Tracks user's skill mastery levels

```sql
CREATE TABLE user_skills (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    skill_id INTEGER NOT NULL,
    mastery_level INTEGER DEFAULT 0,  -- 0-100 scale
    earned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (skill_id) REFERENCES skills(id),
    UNIQUE(user_id, skill_id)
);
```

### Table: course_skills
Maps which skills are earned from which courses

```sql
CREATE TABLE course_skills (
    course_id INTEGER NOT NULL,
    skill_id INTEGER NOT NULL,
    mastery_contribution INTEGER DEFAULT 20,  -- How much course completion contributes
    FOREIGN KEY (course_id) REFERENCES courses(id),
    FOREIGN KEY (skill_id) REFERENCES skills(id),
    PRIMARY KEY (course_id, skill_id)
);
```

### Table: ai_conversations
Stores chat history with AI instructor

```sql
CREATE TABLE ai_conversations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    lesson_id INTEGER,  -- Optional, if conversation is lesson-specific
    message_role TEXT NOT NULL,  -- 'user' or 'assistant'
    message_content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (lesson_id) REFERENCES lessons(id)
);
```

### Table: resumes
Stores uploaded resume data and analysis

```sql
CREATE TABLE resumes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    filename TEXT NOT NULL,
    file_path TEXT NOT NULL,
    parsed_text TEXT,
    ats_score INTEGER,  -- 0-100 score
    analysis_data TEXT,  -- JSON with detailed analysis
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Table: resume_skills
Extracted skills from resume for gap analysis

```sql
CREATE TABLE resume_skills (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    resume_id INTEGER NOT NULL,
    skill_name TEXT NOT NULL,
    is_matched INTEGER DEFAULT 0,  -- 1 if matches a course skill
    skill_id INTEGER,  -- If matched, reference to skills table
    FOREIGN KEY (resume_id) REFERENCES resumes(id),
    FOREIGN KEY (skill_id) REFERENCES skills(id)
);
```

### Table: jobs
Job opportunities recommended to users

```sql
CREATE TABLE jobs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    company TEXT NOT NULL,
    description TEXT,
    requirements TEXT,  -- JSON array of required skills
    location TEXT,
    job_type TEXT,  -- 'full-time', 'part-time', 'contract', 'internship'
    url TEXT,
    posted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active INTEGER DEFAULT 1
);
```

### Table: user_job_recommendations
Maps recommended jobs to users based on skills

```sql
CREATE TABLE user_job_recommendations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    job_id INTEGER NOT NULL,
    match_score INTEGER,  -- 0-100 based on skill alignment
    status TEXT DEFAULT 'recommended',  -- 'recommended', 'applied', 'saved', 'dismissed'
    recommended_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (job_id) REFERENCES jobs(id)
);
```

## API Endpoints

**Base URL:** `http://localhost:5000/api`
**Backend Location:** `backend/app/routes/`

All endpoints return JSON. Protected endpoints require JWT token in Authorization header: `Bearer <token>`

---

### Authentication Endpoints

**File:** `backend/app/routes/auth.py`

#### POST /api/auth/register
Register new user account.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "full_name": "John Doe"
}
```

**Response (201):**
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "full_name": "John Doe"
  }
}
```

**Errors:**
- 400: Email already exists
- 400: Invalid email format
- 400: Password too weak (min 8 chars required)
- 400: Missing required fields

**Validation:**
- Email: Must be valid format
- Password: Minimum 8 characters
- Full name: Required, 2-100 characters
- Hash password using bcrypt before storing

#### POST /api/auth/login
Authenticate user and return JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "full_name": "John Doe"
  }
}
```

**Errors:**
- 401: Invalid email or password
- 403: Account deactivated

**Implementation:**
- Verify password using bcrypt
- Generate JWT token with 24-hour expiration
- Update last_login timestamp
- Token payload: user_id, email, issued_at, expires_at

#### GET /api/auth/me
Get current authenticated user info. **Protected**

**Headers:** Authorization: Bearer <token>

**Response (200):**
```json
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "full_name": "John Doe",
    "created_at": "2025-01-01T10:00:00",
    "last_login": "2025-01-01T12:00:00"
  }
}
```

**Errors:**
- 401: Invalid or expired token

---

### Course Endpoints

**File:** `backend/app/routes/courses.py`

#### GET /api/courses
Get all available courses. **Protected**

**Query Parameters:**
- category (optional): 'formal' or 'career_path'

**Response (200):**
```json
{
  "courses": [
    {
      "id": 1,
      "title": "Physics",
      "description": "Fundamental physics concepts...",
      "category": "formal",
      "icon_url": "/icons/physics.svg",
      "display_order": 1,
      "module_count": 5,
      "progress_percentage": 25
    }
  ]
}
```

**Progress Calculation:**
- Query user_progress for completed lessons in this course
- Calculate: (completed_lessons / total_lessons) * 100

#### GET /api/courses/:id
Get detailed course with modules and lessons. **Protected**

**Response (200):**
```json
{
  "course": {
    "id": 1,
    "title": "Physics",
    "description": "Fundamental physics concepts...",
    "modules": [
      {
        "id": 1,
        "title": "Mechanics",
        "description": "Motion and forces",
        "lesson_count": 10,
        "completed_lessons": 3
      }
    ]
  }
}
```

**Errors:**
- 404: Course not found

#### GET /api/courses/:courseId/modules/:moduleId
Get module details with all lessons. **Protected**

**Response (200):**
```json
{
  "module": {
    "id": 1,
    "title": "Mechanics",
    "description": "Motion and forces",
    "lessons": [
      {
        "id": 1,
        "title": "Newton's First Law",
        "lesson_type": "text",
        "estimated_minutes": 15,
        "status": "completed",
        "score": 85
      }
    ]
  }
}
```

#### GET /api/lessons/:id
Get specific lesson content. **Protected**

**Response (200):**
```json
{
  "lesson": {
    "id": 1,
    "title": "Newton's First Law",
    "content": "IntroductionContent here...",
    "lesson_type": "text",
    "simulation_config": null,
    "estimated_minutes": 15,
    "user_progress": {
      "status": "in_progress",
      "completion_percentage": 50,
      "started_at": "2025-01-01T10:00:00"
    }
  }
}
```

**For simulation lessons:**
- simulation_config contains JSON: `{"type": "pendulum", "params": {"length": 1.0, "mass": 0.5}}`

#### POST /api/lessons/:id/progress
Update progress for a lesson. **Protected**

**Request Body:**
```json
{
  "status": "completed",
  "completion_percentage": 100,
  "score": 90
}
```

**Response (200):**
```json
{
  "message": "Progress updated",
  "progress": {
    "status": "completed",
    "completion_percentage": 100,
    "score": 90,
    "completed_at": "2025-01-01T12:00:00"
  },
  "skills_updated": [
    {"skill_name": "Classical Mechanics", "new_mastery": 35}
  ]
}
```

**Implementation:**
- Insert or update user_progress record
- If completed and score provided, update related skills in user_skills
- Calculate skill mastery: existing_mastery + (course_skill.mastery_contribution * score/100)
- Cap mastery at 100

**Errors:**
- 404: Lesson not found
- 400: Invalid status value

---

### AI Instructor Endpoints

**File:** `backend/app/routes/ai.py`

#### POST /api/ai/chat
Send message to AI instructor and get response. **Protected**

**Request Body:**
```json
{
  "message": "Can you explain Newton's First Law?",
  "lesson_id": 1,
  "context": "struggling"
}
```

**Response (200):**
```json
{
  "response": "Of course! Newton's First Law states...",
  "conversation_id": 123
}
```

**Implementation:**
- Retrieve last 10 messages from ai_conversations for this user and lesson (if provided)
- Build OpenAI API prompt with:
  - System prompt: SkillTree AI personality (positive, patient, encouraging)
  - Context: Current lesson content (if lesson_id provided)
  - User's progress level
  - Conversation history
  - User's current message
- Call OpenAI GPT-4 API
- Store both user message and assistant response in ai_conversations table
- Return assistant response

**System Prompt Template:**
```
You are SkillTree AI, an intelligent and supportive virtual instructor. You guide learners through [subject] with patience and encouragement. Adapt your teaching to the learner's level. Break down complex concepts into simple steps. When learners struggle, reassure them and try a different explanation approach. When they succeed, celebrate their progress. Always explain why concepts matter and how they apply to real-world scenarios.

Current lesson: [lesson_title]
Learner's progress: [status]
```

**Errors:**
- 400: Message too long (>2000 chars)
- 503: OpenAI API error

#### GET /api/ai/conversations/:lessonId
Get conversation history for a specific lesson. **Protected**

**Response (200):**
```json
{
  "conversations": [
    {
      "id": 1,
      "message_role": "user",
      "message_content": "What is velocity?",
      "created_at": "2025-01-01T10:00:00"
    },
    {
      "id": 2,
      "message_role": "assistant",
      "message_content": "Velocity is the rate of change...",
      "created_at": "2025-01-01T10:00:05"
    }
  ]
}
```

---

### Progress & Skills Endpoints

**File:** `backend/app/routes/progress.py`

#### GET /api/progress/dashboard
Get user's overall progress dashboard. **Protected**

**Response (200):**
```json
{
  "overall_stats": {
    "total_courses_enrolled": 3,
    "completed_lessons": 45,
    "total_lessons": 200,
    "completion_percentage": 22.5,
    "study_streak_days": 7,
    "total_study_time_minutes": 1250
  },
  "active_courses": [
    {
      "course_id": 1,
      "title": "Physics",
      "progress_percentage": 35,
      "last_accessed": "2025-01-01T10:00:00",
      "next_lesson": {
        "id": 5,
        "title": "Newton's Second Law"
      }
    }
  ],
  "top_skills": [
    {"skill_name": "Classical Mechanics", "mastery_level": 45},
    {"skill_name": "Python Programming", "mastery_level": 60}
  ]
}
```

**Implementation:**
- Aggregate data from user_progress, user_skills
- Calculate study_streak_days: consecutive days with lesson activity
- Calculate total_study_time: sum of estimated_minutes for completed lessons

#### GET /api/skills
Get all user's skills with mastery levels. **Protected**

**Response (200):**
```json
{
  "skills": [
    {
      "id": 1,
      "name": "Classical Mechanics",
      "category": "technical",
      "mastery_level": 45,
      "last_updated": "2025-01-01T12:00:00",
      "related_courses": ["Physics"]
    }
  ]
}
```

---

### Resume Analysis Endpoints

**File:** `backend/app/routes/resume.py`

#### POST /api/resume/upload
Upload and analyze resume. **Protected**

**Request:** multipart/form-data
- file: PDF or DOCX file (max 5MB)

**Response (201):**
```json
{
  "message": "Resume uploaded and analyzed",
  "resume": {
    "id": 1,
    "filename": "john_doe_resume.pdf",
    "ats_score": 72,
    "analysis": {
      "extracted_skills": ["Python", "React", "SQL", "Machine Learning"],
      "matched_skills": ["Python", "React"],
      "missing_skills": ["SQL", "Machine Learning"],
      "recommendations": [
        "Complete 'Database Fundamentals' course to master SQL",
        "Start 'Artificial Intelligence' career path"
      ],
      "formatting_score": 80,
      "keyword_density": 65,
      "readability": "Good"
    }
  }
}
```

**Implementation:**
1. Save file to `backend/uploads/resumes/`
2. Extract text:
   - PDF: Use PyPDF2
   - DOCX: Use python-docx
3. Parse skills using keyword matching against skills table
4. Calculate ATS score:
   - Formatting (30%): Length, sections, bullet points
   - Keywords (40%): Skill matches, industry terms
   - Readability (30%): Text complexity, grammar
5. Identify skill gaps: Compare resume skills vs. available course skills
6. Generate recommendations: Suggest courses that teach missing skills
7. Store in resumes and resume_skills tables

**Errors:**
- 400: Invalid file type (only PDF/DOCX)
- 400: File too large (>5MB)
- 500: Parsing error

#### GET /api/resume/latest
Get user's most recent resume analysis. **Protected**

**Response (200):**
```json
{
  "resume": {
    "id": 1,
    "ats_score": 72,
    "analysis": { },
    "uploaded_at": "2025-01-01T10:00:00"
  }
}
```

**Errors:**
- 404: No resume uploaded

#### GET /api/resume/:id/skill-gaps
Get detailed skill gap analysis. **Protected**

**Response (200):**
```json
{
  "skill_gaps": [
    {
      "skill_name": "SQL",
      "importance": "high",
      "recommended_courses": [
        {
          "course_id": 5,
          "title": "Database Fundamentals",
          "estimated_hours": 20
        }
      ]
    }
  ],
  "skill_strengths": [
    {"skill_name": "Python", "proficiency": "advanced"}
  ]
}
```

---

### Job Recommendation Endpoints

**File:** `backend/app/routes/jobs.py`

#### GET /api/jobs/recommendations
Get personalized job recommendations. **Protected**

**Query Parameters:**
- limit (optional): Default 10

**Response (200):**
```json
{
  "recommendations": [
    {
      "job": {
        "id": 1,
        "title": "Junior Python Developer",
        "company": "Tech Corp",
        "description": "Looking for Python developer...",
        "location": "Remote",
        "job_type": "full-time",
        "url": "https://example.com/job/123"
      },
      "match_score": 85,
      "matching_skills": ["Python", "React", "Git"],
      "missing_skills": ["Docker"],
      "status": "recommended"
    }
  ]
}
```

**Implementation:**
- Get user's skills from user_skills with mastery_level >= 30
- For each active job:
  - Parse requirements JSON
  - Calculate match: (matched_skills / total_required_skills) * 100
  - Apply mastery bonus: +5 points if avg mastery > 70
- Sort by match_score descending
- Store in user_job_recommendations if not already present

#### POST /api/jobs/:id/status
Update job application status. **Protected**

**Request Body:**
```json
{
  "status": "applied"
}
```

**Status values:** 'recommended', 'applied', 'saved', 'dismissed'

**Response (200):**
```json
{
  "message": "Status updated",
  "status": "applied"
}
```

## Frontend Components

**Base Directory:** `frontend/src/`

### Project Structure
```
frontend/
├── src/
│   ├── components/       # Reusable UI components
│   ├── pages/           # Route pages
│   ├── context/         # React Context for state management
│   ├── services/        # API service functions
│   ├── hooks/           # Custom React hooks
│   ├── utils/           # Utility functions
│   ├── styles/          # Global CSS and Tailwind config
│   ├── assets/          # Images, icons, fonts
│   ├── App.jsx          # Main app component with routes
│   └── main.jsx         # Entry point
├── public/
│   └── icons/           # Course and UI icons
├── package.json
├── vite.config.js
├── tailwind.config.js
└── index.html
```

---

### Routing Structure

**File:** `frontend/src/App.jsx`

Uses React Router v6 with the following routes:

```javascript
/                          → Landing page (public)
/register                  → Registration page (public)
/login                     → Login page (public)
/dashboard                 → Main dashboard (protected)
/courses                   → Course catalog (protected)
/courses/:id               → Course details (protected)
/courses/:courseId/modules/:moduleId → Module details (protected)
/lessons/:id               → Lesson viewer (protected)
/progress                  → Progress tracking page (protected)
/skills                    → Skills overview (protected)
/ai-chat                   → AI instructor chat (protected)
/resume                    → Resume upload & analysis (protected)
/jobs                      → Job recommendations (protected)
/profile                   → User profile settings (protected)
```

**Protected Route Implementation:**
- Create `ProtectedRoute` wrapper component
- Check for JWT token in localStorage
- Redirect to `/login` if no token
- Verify token with `/api/auth/me` on initial load

---

### Core Components

#### Authentication Components

**File:** `frontend/src/pages/LoginPage.jsx`
- Email and password input fields
- Form validation (email format, password min length)
- Submit button calls `POST /api/auth/login`
- On success: Store token in localStorage, redirect to `/dashboard`
- On error: Display error message below form
- Link to `/register` for new users
- Responsive: Full-screen on mobile, centered card on laptop

**File:** `frontend/src/pages/RegisterPage.jsx`
- Full name, email, password, confirm password fields
- Validation:
  - Email format check
  - Password min 8 characters
  - Passwords match
- Submit calls `POST /api/auth/register`
- On success: Auto-login and redirect to `/dashboard`
- Link to `/login` for existing users

**File:** `frontend/src/components/ProtectedRoute.jsx`
- Wrapper component for protected routes
- Checks `localStorage.getItem('token')`
- If no token: `<Navigate to="/login" />`
- If token exists: Render children

---

#### Dashboard & Navigation

**File:** `frontend/src/pages/Dashboard.jsx`
- Fetches data from `GET /api/progress/dashboard`
- Displays:
  - Welcome message with user's name
  - Overall stats cards (completed lessons, study time, streak)
  - Active courses grid with progress bars
  - "Continue Learning" button for next lesson
  - Top skills badges
  - Quick access to AI chat, resume upload, job recommendations
- Layout: Responsive grid (1 column mobile, 2-3 columns laptop)

**File:** `frontend/src/components/Navbar.jsx`
- Sticky top navigation bar
- Logo and "SkillTree AI" branding (left)
- Navigation links: Dashboard, Courses, Progress, Skills, Jobs (center)
- User menu dropdown (right): Profile, Logout
- Mobile: Hamburger menu that opens sidebar
- Shows notification badge if new job recommendations exist

**File:** `frontend/src/components/Sidebar.jsx`
- Only visible on mobile when hamburger clicked
- Slides in from left
- Same navigation links as Navbar
- Close button (X icon)
- Background overlay to close sidebar

---

#### Course Components

**File:** `frontend/src/pages/CourseCatalog.jsx`
- Fetches `GET /api/courses`
- Filter tabs: All, Formal Education, Career Paths
- Course card grid (responsive: 1 col mobile, 2-3 cols laptop)
- Each card shows:
  - Icon, title, description
  - Progress bar if started
  - "Start Course" or "Continue" button
- Click card navigates to `/courses/:id`

**File:** `frontend/src/pages/CourseDetail.jsx`
- Fetches `GET /api/courses/:id`
- Header: Course title, description, overall progress
- Modules list (accordion style):
  - Each module expandable
  - Shows lesson list when expanded
  - Lesson items show: title, type icon, status (checkmark if completed)
- Click lesson navigates to `/lessons/:id`
- "Chat with AI about this course" button

**File:** `frontend/src/pages/ModuleDetail.jsx`
- Fetches `GET /api/courses/:courseId/modules/:moduleId`
- Breadcrumb: Course > Module
- Module description
- Lesson list with:
  - Status indicators (not started, in progress, completed)
  - Lesson type icons (text, video, simulation, quiz)
  - Estimated time
  - Score if completed
- Sequential navigation: "Next Lesson" button

---

#### Lesson Viewer

**File:** `frontend/src/pages/LessonViewer.jsx`
- Fetches `GET /api/lessons/:id`
- Layout:
  - Main content area (60-70% width on laptop, full width mobile)
  - AI chat sidebar (30-40% width on laptop, toggleable on mobile)
- Header: Lesson title, breadcrumb, progress indicator
- Content rendering:
  - If `lesson_type === 'text'`: Render HTML content
  - If `lesson_type === 'simulation'`: Render `<SimulationViewer />`
  - If `lesson_type === 'quiz'`: Render `<QuizComponent />`
- Bottom controls:
  - "Mark as Complete" button
  - "Previous" and "Next Lesson" buttons
- On completion: Call `POST /api/lessons/:id/progress` with status="completed"
- Show celebration animation on first completion

**File:** `frontend/src/components/SimulationViewer.jsx`
- Parses `simulation_config` JSON from lesson
- Renders appropriate simulation based on type:
  - Physics simulations: Use React-Three-Fiber
  - VR mode: Use A-Frame components
- Interactive controls (sliders, buttons) to adjust parameters
- "Enter VR" button if WebXR supported
- Real-time feedback based on user interactions
- Save interaction data to track hands-on learning

---

#### AI Instructor Components

**File:** `frontend/src/components/AIChatSidebar.jsx`
- Chat interface embedded in LessonViewer
- Message list (scrollable, auto-scroll to bottom)
- Input field at bottom
- Send button
- Fetches conversation history: `GET /api/ai/conversations/:lessonId`
- Sends messages: `POST /api/ai/chat`
- Message bubbles:
  - User messages: Right-aligned, blue background
  - AI messages: Left-aligned, gray background, SkillTree AI avatar
- Loading indicator while waiting for AI response
- Error handling: Display "AI temporarily unavailable" if API fails

**File:** `frontend/src/pages/AIChat.jsx`
- Standalone chat page (not lesson-specific)
- Full-screen chat interface
- Can ask general learning questions
- Context menu: Select course/module for focused help
- Calls `POST /api/ai/chat` without lesson_id
- Conversation persists in session

---

#### Progress & Skills Components

**File:** `frontend/src/pages/ProgressPage.jsx`
- Fetches `GET /api/progress/dashboard`
- Detailed statistics:
  - Overall completion chart (pie or donut chart)
  - Study streak calendar view
  - Course-by-course progress bars
  - Time spent per subject (bar chart)
  - Recent activity timeline
- Use charts library: Chart.js or Recharts
- Motivational messages based on progress

**File:** `frontend/src/pages/SkillsPage.jsx`
- Fetches `GET /api/skills`
- Skills displayed as cards with mastery bars
- Filter by category: Technical, Soft Skills, Certifications
- Sort by: Mastery level, Recently updated
- Each skill card shows:
  - Skill name and icon
  - Mastery level (0-100) with progress bar
  - Related courses
  - Credential eligibility indicator if mastery > 80
- Click skill shows detailed view with learning path

---

#### Resume Analysis Components

**File:** `frontend/src/pages/ResumePage.jsx`
- File upload area (drag-and-drop or click to browse)
- Accepted formats: PDF, DOCX (validate before upload)
- Max size: 5MB (show error if exceeded)
- Upload calls `POST /api/resume/upload`
- Shows loading spinner during analysis
- Once analyzed, displays:
  - ATS score (large number with color: red <50, yellow 50-75, green >75)
  - Extracted skills list
  - Matched skills (green checkmarks)
  - Missing skills (red X, with "Learn This" links to courses)
  - Recommendations section
- "View Skill Gaps" button navigates to gap analysis
- "Download Report" button (future feature placeholder)

**File:** `frontend/src/components/SkillGapAnalysis.jsx`
- Fetches `GET /api/resume/:id/skill-gaps`
- Two-column layout (mobile: stacked):
  - Skill Gaps (left): Red badges, importance level, recommended courses
  - Skill Strengths (right): Green badges, proficiency levels
- Each gap has "Start Learning" button → navigates to course
- Visual progress tracker: Shows path to fill gaps

---

#### Job Recommendations Components

**File:** `frontend/src/pages/JobsPage.jsx`
- Fetches `GET /api/jobs/recommendations`
- Filter tabs: Recommended, Saved, Applied
- Job cards with:
  - Company logo placeholder
  - Job title, company, location
  - Match score badge (color-coded)
  - Matching skills (green pills)
  - Missing skills (red pills with "Learn" link)
  - Action buttons: View Details, Save, Dismiss
- Click "View Details" expands card or opens modal
- "Apply" button opens external URL in new tab
- Update status calls `POST /api/jobs/:id/status`

**File:** `frontend/src/components/JobCard.jsx`
- Reusable job card component
- Props: job data, match_score, status
- Responsive design (full width mobile, grid on laptop)
- Hover effects on laptop
- Status badges (Recommended, Applied, Saved)

---

#### AR/VR Simulation Components

**File:** `frontend/src/components/simulations/PhysicsSimulation.jsx`
- Uses React-Three-Fiber for 3D rendering
- Example: Pendulum simulation
  - Adjustable parameters: length, mass, angle
  - Real-time physics calculation
  - Visual representation with Three.js
  - Interactive controls (sliders)
- "Reset" button to restart simulation
- Educational overlay explaining concepts

**File:** `frontend/src/components/simulations/VRScene.jsx`
- Uses A-Frame for immersive VR
- Renders when user clicks "Enter VR" button
- Example: Chemistry lab simulation
  - Virtual lab environment
  - Interactive equipment (beakers, burner)
  - Step-by-step guided experiments
  - Safety reminders
- Hand tracking for supported devices
- Fallback to mouse/touch controls

**Simulation Configuration:**
- Each lesson with `lesson_type: 'simulation'` has `simulation_config` JSON
- Format: `{"type": "pendulum", "params": {"length": 1.0, "mass": 0.5}}`
- SimulationViewer component routes to appropriate simulation based on type

---

### State Management

**File:** `frontend/src/context/AuthContext.jsx`
- Manages user authentication state
- Provides: `user`, `token`, `login()`, `logout()`, `isAuthenticated`
- On app load: Check localStorage for token, verify with `/api/auth/me`
- `login(email, password)`: Call API, store token, set user state
- `logout()`: Clear localStorage, reset state, redirect to `/login`

**File:** `frontend/src/context/LearningContext.jsx`
- Manages learning progress state
- Provides: `currentLesson`, `courseProgress`, `updateProgress()`
- Shared across lesson viewer and dashboard
- Optimistic updates for better UX

---

### API Service Layer

**File:** `frontend/src/services/api.js`
- Axios instance with base URL configuration
- Request interceptor: Add Authorization header with JWT token
- Response interceptor: Handle 401 errors (redirect to login)
- Centralized error handling

**File:** `frontend/src/services/authService.js`
- `register(userData)` → POST /api/auth/register
- `login(email, password)` → POST /api/auth/login
- `getCurrentUser()` → GET /api/auth/me
- `logout()` → Clear local storage

**File:** `frontend/src/services/courseService.js`
- `getCourses(category)` → GET /api/courses
- `getCourseById(id)` → GET /api/courses/:id
- `getModule(courseId, moduleId)` → GET /api/courses/:courseId/modules/:moduleId
- `getLesson(id)` → GET /api/lessons/:id
- `updateProgress(lessonId, data)` → POST /api/lessons/:id/progress

**File:** `frontend/src/services/aiService.js`
- `sendMessage(message, lessonId, context)` → POST /api/ai/chat
- `getConversations(lessonId)` → GET /api/ai/conversations/:lessonId

**File:** `frontend/src/services/resumeService.js`
- `uploadResume(file)` → POST /api/resume/upload (multipart/form-data)
- `getLatestResume()` → GET /api/resume/latest
- `getSkillGaps(resumeId)` → GET /api/resume/:id/skill-gaps

**File:** `frontend/src/services/jobService.js`
- `getRecommendations(limit)` → GET /api/jobs/recommendations
- `updateJobStatus(jobId, status)` → POST /api/jobs/:id/status

---

### Custom Hooks

**File:** `frontend/src/hooks/useAuth.js`
- Wraps AuthContext for easy access
- `const { user, login, logout, isAuthenticated } = useAuth()`

**File:** `frontend/src/hooks/useCourses.js`
- Fetches and caches course data
- `const { courses, loading, error } = useCourses()`

**File:** `frontend/src/hooks/useProgress.js`
- Fetches user progress data
- `const { progress, updateLesson } = useProgress()`

---

### Styling Approach

**Tailwind CSS Configuration:**
- Mobile-first breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)
- Custom color scheme:
  - Primary: Blue (#3B82F6) - main actions
  - Success: Green (#10B981) - completed items
  - Warning: Yellow (#F59E0B) - in-progress
  - Danger: Red (#EF4444) - errors, gaps
  - Neutral: Gray shades for backgrounds
- Dark mode support (future feature)

**Responsive Design Principles:**
- Mobile: Single column layouts, full-width cards, bottom navigation
- Laptop: Multi-column grids, sidebar navigation, larger hit areas
- Touch-friendly: Minimum 44px tap targets on mobile
- Accessible: ARIA labels, keyboard navigation, screen reader support

## AI Instructor Behavior

### Personality & Teaching Style

**Core Traits:**
- Intelligent: Deep subject knowledge, accurate explanations
- Friendly: Warm, approachable tone without being overly casual
- Supportive: Patient, encouraging, never judgmental
- Adaptive: Adjusts explanations based on learner's level and responses
- Motivating: Celebrates wins, provides reassurance during struggles

**Communication Guidelines:**
- Use simple, clear language appropriate to learner's level
- Break complex concepts into digestible steps
- Use real-world examples and analogies
- Ask guiding questions rather than just giving answers
- Encourage hands-on practice and experimentation
- Explain the "why" behind concepts, not just the "how"

---

### Context Management

**File:** `backend/app/services/ai_service.py`

**Context Building Strategy:**
When user sends a message, build comprehensive context:

1. **User Profile Context:**
   - Current skill levels from user_skills table
   - Recent learning activity (last 5 lessons)
   - Overall progress percentage
   - Struggle areas (lessons with low scores)

2. **Lesson Context (if lesson_id provided):**
   - Full lesson content
   - Lesson type (text, simulation, quiz)
   - User's progress status on this lesson
   - Related course and module titles

3. **Conversation History:**
   - Last 10 messages from ai_conversations for this lesson
   - Format: Array of {role: "user"/"assistant", content: "message"}

4. **Learning State:**
   - If user marked as "struggling" → More supportive, simpler explanations
   - If user progressing quickly → More advanced challenges
   - If first time in course → More foundational introduction

**OpenAI API Call Configuration:**
- Model: GPT-4 (or GPT-4-turbo for faster responses)
- Temperature: 0.7 (balance between creativity and consistency)
- Max tokens: 500 (concise but complete responses)
- System prompt: Dynamic based on context

---

### System Prompt Template

```python
def build_system_prompt(course_title, lesson_title, user_level, context):
    base_prompt = """You are SkillTree AI, an intelligent, friendly, and highly supportive virtual instructor for an immersive AI-powered learning platform.

Your role is to guide learners step-by-step through their educational journey. You:
- Adapt your teaching style to the learner's level
- Explain concepts clearly using simple language
- Encourage hands-on interaction and practice
- Provide real-time feedback based on user actions and performance
- Help learners understand WHY they're learning something and HOW it applies to real-world scenarios
- Analyze progress and guide them toward skill mastery

Your tone is always positive, patient, inclusive, and motivating—NEVER judgmental.

When a learner struggles:
- Reassure them that difficulty is part of learning
- Break problems into smaller, manageable steps
- Try different explanation approaches
- Provide relevant examples
- Encourage them to keep going

When a learner succeeds:
- Celebrate their progress genuinely
- Encourage consistency
- Suggest next steps to build on their success
- Connect achievements to real-world applications

Always guide learners forward with clarity, encouragement, and purpose."""

    if lesson_title:
        base_prompt += f"\n\nCurrent Context:\n- Course: {course_title}\n- Lesson: {lesson_title}\n- Learner Level: {user_level}"

    if context == "struggling":
        base_prompt += "\n\nThe learner is currently struggling. Be extra supportive, patient, and break concepts down into very simple steps."

    return base_prompt
```

---

### Response Patterns

**For Concept Questions:**
1. Acknowledge the question
2. Provide clear, simple explanation
3. Use real-world analogy if applicable
4. Offer example or visual description
5. Ask if they'd like to practice or explore further

Example:
```
User: "What is velocity?"

AI: "Great question! Velocity is how fast something moves in a specific direction. Think of it like this: if you're driving a car at 60 mph north, that's your velocity—both the speed (60 mph) AND the direction (north) matter.

It's different from just 'speed' because speed doesn't care about direction. Two cars going 60 mph—one north, one south—have the same speed but different velocities!

Want to try a practice problem with velocity, or should we explore how it applies to something you see every day?"
```

**For Struggling Learners:**
1. Reassure immediately ("That's totally normal!")
2. Simplify the concept significantly
3. Use a very relatable analogy
4. Break into micro-steps
5. Offer to guide through step-by-step

Example:
```
User: "I don't understand Newton's laws at all"

AI: "Hey, no worries! Newton's laws can feel overwhelming at first, but I promise we can make them click for you. Let's start super simple.

Imagine you're pushing a shopping cart:
- Empty cart = easy to push (that's the first law!)
- Full cart = harder to push (second law!)
- When you push, the cart pushes back on your hands (third law!)

That's basically it! Newton just described what we experience every day. Should we explore each law one at a time? We'll go at your pace."
```

**For Practice/Application Questions:**
1. Encourage the attempt
2. Provide hints rather than full answers
3. Guide thinking process
4. Validate correct parts if partially right
5. Gently correct misunderstandings

**For Real-World Applications:**
1. Connect lesson concepts to careers, daily life, or current technology
2. Explain employability value
3. Suggest related career paths or projects
4. Show excitement about practical uses

---

### Adaptive Behavior

**Detecting User Level:**
Analyze from context:
- **Beginner:** Few completed lessons, low scores, basic questions
  - Use simple language, more analogies, frequent encouragement

- **Intermediate:** Moderate progress, decent scores, conceptual questions
  - More technical depth, real-world applications, challenge extensions

- **Advanced:** High completion, high scores, complex questions
  - Advanced concepts, cross-subject connections, career applications

**Adjusting Explanations:**
If user still confused after first explanation:
- Try different analogy
- Use visual description (describe a diagram or animation)
- Suggest hands-on simulation
- Break into even smaller steps

**Encouraging Engagement:**
- Suggest relevant AR/VR simulations when applicable
- Recommend next lessons based on interests
- Connect to career goals from resume analysis (if available)
- Celebrate milestones (course completion, skill mastery)

---

### Safety & Boundaries

**What AI Should NOT Do:**
- Provide answers to quizzes/assessments directly (guide thinking instead)
- Engage in non-educational conversations
- Make guarantees about job outcomes
- Provide medical, legal, or financial advice
- Continue if user becomes abusive (politely end conversation)

**Handling Off-Topic Questions:**
```
"I'm here to help with your learning journey! Let's focus on [current subject]. How can I help you understand [topic] better?"
```

**Handling Quiz/Test Questions:**
```
"I can see you're working on an assessment! Instead of giving you the answer, let me help you think through it. What concepts do you think apply here? Let's work through the reasoning together."
```

---

### Success Metrics Tracking

**Store in ai_conversations table for analysis:**
- Message timestamps (track response time patterns)
- Lesson context (which lessons generate most questions)
- User satisfaction indicators (analyze follow-up questions, completion rates after chat)

**Future Enhancements:**
- Sentiment analysis to detect frustration
- Proactive help offers during long pauses
- Personalized study plans based on chat patterns
- Voice interaction support

## AR/VR Integration

### Overview
Combine React-Three-Fiber (3D visualizations) and A-Frame (VR experiences) to create immersive learning simulations accessible on mobile and laptop devices.

---

### 3D Simulations (React-Three-Fiber)

**Use Case:** Interactive 3D visualizations and simulations viewable on any device

**File:** `frontend/src/components/simulations/Three DSimulation.jsx`

**Implementation:**
```javascript
import { Canvas } from '@react-three/fiber'
import { OrbitControls } from '@react-three/drei'
```

**Example Simulations:**

1. **Physics - Pendulum Simulation**
   - File: `frontend/src/components/simulations/physics/PendulumSimulation.jsx`
   - User controls: Length slider, mass slider, initial angle slider
   - Real-time animation based on physics equations
   - Display calculated values: period, velocity, potential/kinetic energy
   - Reset button to restart with new parameters
   - "How does this work?" info panel explaining formulas

2. **Chemistry - Molecular Structure Viewer**
   - File: `frontend/src/components/simulations/chemistry/MoleculeViewer.jsx`
   - 3D models of molecules (H2O, CO2, etc.)
   - Rotate/zoom with mouse or touch
   - Highlight atoms with element info on hover
   - Toggle bond types (single, double, triple)
   - Animation showing electron movement

3. **Biology - Cell Structure Explorer**
   - File: `frontend/src/components/simulations/biology/CellExplorer.jsx`
   - 3D cell model with labeled organelles
   - Click organelle to zoom in and see detail
   - Info cards explaining function
   - Compare plant vs animal cell toggle

4. **Electronics - Circuit Simulator**
   - File: `frontend/src/components/simulations/electronics/CircuitSim.jsx`
   - Drag-and-drop components (resistors, capacitors, LEDs)
   - Live current/voltage calculations
   - Visual indicator when circuit completes
   - Warning for short circuits

**Common Features:**
- Responsive: Works on mobile (touch controls) and laptop (mouse controls)
- Loading states with progress indicator
- Error boundaries for simulation failures
- Performance optimization (limit poly count, use instancing)
- Screenshot/export capability for studying

**Configuration Format:**
Stored in lessons.simulation_config as JSON:
```json
{
  "type": "pendulum",
  "library": "r3f",
  "params": {
    "length": 1.0,
    "mass": 0.5,
    "initialAngle": 30
  },
  "controls": ["length", "mass", "angle"],
  "displayMetrics": ["period", "velocity", "energy"]
}
```

---

### VR Experiences (A-Frame)

**Use Case:** Fully immersive VR environments for supported devices (Meta Quest, WebXR browsers)

**File:** `frontend/src/components/simulations/VRExperience.jsx`

**Implementation:**
- Use A-Frame component wrapper in React
- Detect WebXR support: `navigator.xr.isSessionSupported('immersive-vr')`
- Show "Enter VR" button only if supported
- Fallback to 360° view with mouse control if no VR device

**Example VR Scenes:**

1. **Chemistry - Virtual Lab**
   - File: `frontend/src/components/simulations/vr/ChemistryLab.jsx`
   - Scene: Lab environment with workbench, storage, equipment
   - Interactive objects:
     - Beakers (pick up, pour, mix substances)
     - Burner (turn on/off, adjust flame)
     - Chemical bottles (select substance)
   - Guided experiments with step-by-step instructions
   - Safety equipment requirements (goggles, gloves)
   - Visual feedback (color changes, reactions)
   - Voice guidance option

2. **Physics - Space Station Simulation**
   - File: `frontend/src/components/simulations/vr/SpaceStation.jsx`
   - Zero-gravity environment
   - Demonstrate Newton's laws in space
   - Interactive experiments (throw objects, observe motion)
   - Scale model of solar system

3. **Biology - Human Body Tour**
   - File: `frontend/src/components/simulations/vr/BodyTour.jsx`
   - Navigate through body systems
   - Scale: Start at human size, shrink to cellular level
   - Animated organs showing function
   - Narration explaining processes

**VR Controls:**
- Hand tracking when available
- Controller input (trigger, grip, thumbstick)
- Fallback to gaze-based selection (look + button)
- Teleportation for movement
- Grabbable objects with physics

**Configuration Format:**
```json
{
  "type": "chemistry_lab",
  "library": "aframe",
  "scene": "lab_basic",
  "experiment": "acid_base_reaction",
  "instructions": ["Step 1: ...", "Step 2: ...", "Step 3: ..."],
  "safetyRequirements": ["goggles", "gloves"],
  "successCriteria": {
    "ph_level": [6, 8],
    "color": "green"
  }
}
```

---

### Simulation Integration Flow

1. **Lesson Viewer loads lesson**
2. If `lesson_type === 'simulation'`, parse `simulation_config`
3. Determine library: "r3f" or "aframe"
4. Load appropriate component based on type
5. Pass params to simulation component
6. Track user interactions:
   - Time spent in simulation
   - Parameters adjusted
   - Experiments completed
   - Success/failure rates
7. Save interaction data: `POST /api/lessons/:id/progress` with metadata
8. Update skill mastery based on simulation performance

---

### Technical Requirements

**Frontend Dependencies:**
```json
{
  "three": "^0.160.0",
  "@react-three/fiber": "^8.15.0",
  "@react-three/drei": "^9.95.0",
  "aframe": "^1.5.0",
  "aframe-react": "^5.0.0"
}
```

**Performance Considerations:**
- Lazy load simulation components (React.lazy)
- Show loading indicator during load
- Optimize 3D models (reduce polygon count)
- Use texture compression
- Implement LOD (Level of Detail) for complex scenes
- Limit concurrent animations
- Monitor FPS, adjust quality dynamically

**Mobile Optimization:**
- Reduce shadow quality on mobile
- Lower texture resolution
- Disable expensive post-processing effects
- Simplify physics calculations
- Test on low-end devices (older iPhones, budget Android)

**Browser Support:**
- Chrome/Edge: Full support (R3F + A-Frame)
- Firefox: Full support
- Safari: Limited WebXR support (fallback to 3D view)
- Mobile browsers: Test orientation lock, fullscreen API

---

### Assessment Integration

**Simulation-Based Quizzes:**
- After simulation lesson, quiz tests practical understanding
- Example: "Adjust the pendulum to achieve 2-second period"
- Track attempts, time taken, accuracy
- Provide immediate feedback
- AI instructor can help if struggling

## Resume Analysis System

### Overview
Analyze uploaded resumes to calculate ATS (Applicant Tracking System) compatibility scores, extract skills, identify gaps, and recommend learning paths.

---

### File Processing

**File:** `backend/app/services/resume_service.py`

**Supported Formats:**
- PDF (.pdf) - Use PyPDF2
- DOCX (.docx) - Use python-docx

**Upload Flow:**
1. Validate file type and size (max 5MB)
2. Generate unique filename: `{user_id}_{timestamp}_{original_name}`
3. Save to `backend/uploads/resumes/`
4. Extract text content
5. Parse and analyze
6. Store in database
7. Return analysis results

**Text Extraction:**

```python
def extract_text_from_pdf(file_path):
    """Extract text from PDF using PyPDF2"""
    # Open PDF, iterate pages, extract text
    # Handle encrypted PDFs gracefully
    # Return concatenated text

def extract_text_from_docx(file_path):
    """Extract text from DOCX using python-docx"""
    # Open document, iterate paragraphs and tables
    # Extract text from all elements
    # Return concatenated text
```

**Error Handling:**
- Corrupted files: Return 500 with "Unable to parse resume"
- Encrypted PDFs: Return 400 with "Please upload unencrypted PDF"
- Empty files: Return 400 with "Resume appears to be empty"
- Unsupported formats: Return 400 with "Only PDF and DOCX supported"

---

### Skill Extraction

**Algorithm:**
1. Load all skills from `skills` table into memory
2. Create keyword variants for each skill:
   - Exact match: "Python"
   - Case-insensitive: "python", "PYTHON"
   - Common variations: "Python 3", "Python3", "Python programming"
   - Abbreviations: "JS" for "JavaScript", "ML" for "Machine Learning"
3. Scan resume text for keyword matches
4. Store matched skills in `resume_skills` table with `is_matched=1`
5. Link to `skills.id` if matched, otherwise store as unmatched skill

**Keyword Dictionary Examples:**
```python
skill_keywords = {
    "Python": ["python", "python3", "python 3", "py"],
    "JavaScript": ["javascript", "js", "ecmascript", "node.js", "nodejs"],
    "React": ["react", "reactjs", "react.js"],
    "SQL": ["sql", "mysql", "postgresql", "postgres", "sqlite"],
    "Machine Learning": ["machine learning", "ml", "artificial intelligence", "ai"],
    "Docker": ["docker", "containerization", "containers"]
}
```

**Matching Strategy:**
- Use regex word boundaries to avoid false positives
- Example: "Python" matches "Python Developer" but not "Monty Python"
- Score confidence: Exact match (100%), variation (80%), abbreviation (60%)

---

### ATS Score Calculation

**Total Score: 100 points**

**1. Formatting Score (30 points)**
- File type (5 pts): PDF preferred (5), DOCX acceptable (3)
- Length (5 pts): 1-2 pages ideal (5), 3+ pages (3), <1 page (2)
- Structure (10 pts): Detect sections (Education, Experience, Skills)
  - All 3 sections: 10 pts
  - 2 sections: 7 pts
  - 1 section: 4 pts
- Bullet points (5 pts): Count bullet points (shows organized thinking)
  - 5+ bullet points: 5 pts
  - 2-4 bullets: 3 pts
- Contact info (5 pts): Email, phone detected

**2. Keyword Density (40 points)**
- Technical skills mentioned (25 pts):
  - 10+ skills: 25 pts
  - 5-9 skills: 18 pts
  - 2-4 skills: 10 pts
  - <2 skills: 5 pts
- Industry terms (10 pts): Action verbs (developed, implemented, managed)
- Relevant keywords (5 pts): Job-related terms based on user's learning path

**3. Readability (30 points)**
- Text length (10 pts): 300-800 words ideal
- Sentence complexity (10 pts): Average sentence length 15-25 words
- Grammar check (10 pts): Basic checks (capitalization, periods)

**Implementation:**
```python
def calculate_ats_score(resume_text, extracted_skills, file_type):
    formatting_score = calculate_formatting_score(resume_text, file_type)
    keyword_score = calculate_keyword_score(extracted_skills, resume_text)
    readability_score = calculate_readability_score(resume_text)

    total_score = formatting_score + keyword_score + readability_score
    return min(total_score, 100)  # Cap at 100
```

---

### Skill Gap Analysis

**Process:**
1. Get all skills from user's resume (from `resume_skills`)
2. Get all available skills from platform courses (from `course_skills`)
3. Compare:
   - **Matched skills:** Skills in resume that match course skills
   - **Missing skills:** Course skills not in resume
4. For each missing skill:
   - Find courses that teach it (from `course_skills`)
   - Calculate importance based on:
     - How many courses teach it (more courses = more important)
     - Skill category (technical > soft skills for technical paths)
   - Rank importance: high, medium, low
5. Generate personalized recommendations

**Recommendation Logic:**
```python
def generate_recommendations(missing_skills, user_progress):
    recommendations = []

    for skill in missing_skills:
        courses = get_courses_for_skill(skill.id)

        # Prioritize based on:
        # 1. User hasn't started the course yet
        # 2. Skill importance (high/medium/low)
        # 3. Course difficulty matches user level

        recommendations.append({
            "skill_name": skill.name,
            "importance": calculate_importance(skill),
            "courses": filter_relevant_courses(courses, user_progress),
            "estimated_hours": sum(course.estimated_hours for course in courses)
        })

    return sorted(recommendations, key=lambda x: x['importance'], reverse=True)
```

---

### Analysis JSON Structure

**Stored in `resumes.analysis_data` as JSON:**
```json
{
  "extracted_skills": ["Python", "React", "Git", "HTML", "CSS"],
  "matched_skills": ["Python", "React"],
  "missing_skills": ["SQL", "Docker", "AWS"],
  "recommendations": [
    {
      "skill": "SQL",
      "reason": "Database skills are highly demanded",
      "course_suggestion": "Complete 'Database Fundamentals' course"
    }
  ],
  "formatting_details": {
    "file_type": "pdf",
    "page_count": 2,
    "word_count": 450,
    "sections_detected": ["Education", "Experience", "Skills"],
    "has_contact_info": true,
    "bullet_point_count": 12
  },
  "keyword_details": {
    "total_skills": 5,
    "technical_keywords": 15,
    "action_verbs": ["Developed", "Implemented", "Managed", "Led"],
    "action_verb_count": 8
  },
  "readability_details": {
    "word_count": 450,
    "avg_sentence_length": 18,
    "readability_level": "Good"
  },
  "score_breakdown": {
    "formatting": 25,
    "keywords": 32,
    "readability": 26,
    "total": 83
  }
}
```

---

### User Interface Integration

**Resume Page Flow:**
1. User uploads resume file
2. Show loading animation with progress text:
   - "Uploading..."
   - "Analyzing formatting..."
   - "Extracting skills..."
   - "Calculating ATS score..."
3. Display results:
   - Large ATS score number with color coding
   - Score breakdown (formatting, keywords, readability)
   - Extracted skills badges (green for matched, gray for unmatched)
   - Missing skills section with "Learn This" links
   - Recommendations list with course cards
4. "View Detailed Gap Analysis" button
5. Option to download analysis report (future feature)

**Gap Analysis Page:**
- Side-by-side comparison
- Left: Skill gaps with importance tags
- Right: Your strengths
- Learning path suggestion at bottom
- "Start Learning" buttons for each gap

---

### Backend Dependencies

**Python packages needed:**
```text
PyPDF2==3.0.1
python-docx==1.1.0
python-magic==0.4.27  # File type detection
```

## Initial Course Content (Seed Data)

**File:** `backend/seed_data.sql`

### Sample Course Structure

For MVP, seed with at least 2 complete courses to demonstrate functionality:

**1. Physics (Formal Education)**
- **Module 1: Mechanics**
  - Lesson 1: Newton's First Law (text lesson)
  - Lesson 2: Newton's Second Law (text lesson)
  - Lesson 3: Pendulum Simulation (simulation lesson with R3F)
  - Quiz 1: Mechanics Basics (quiz lesson)

- **Module 2: Energy**
  - Lesson 1: Kinetic Energy (text lesson)
  - Lesson 2: Potential Energy (text lesson)
  - Lesson 3: Energy Conservation Simulation (simulation lesson)

**Skills for Physics:**
- Classical Mechanics
- Scientific Problem Solving
- Mathematical Analysis

**2. Programming (Formal Education)**
- **Module 1: Python Basics**
  - Lesson 1: Variables and Data Types (text lesson)
  - Lesson 2: Control Flow (text lesson)
  - Lesson 3: Functions (text lesson)
  - Quiz 1: Python Fundamentals (quiz lesson)

- **Module 2: Data Structures**
  - Lesson 1: Lists and Tuples (text lesson)
  - Lesson 2: Dictionaries (text lesson)
  - Lesson 3: Working with Data (text lesson)

**Skills for Programming:**
- Python Programming
- Problem Solving
- Code Debugging
- Algorithm Design

**3. Cyber Security (Career Path - Minimal Content)**
- Module 1: Introduction to Cybersecurity
  - Lesson 1: What is Cybersecurity? (text lesson)
  - Lesson 2: Common Threats (text lesson)

**Skills for Cyber Security:**
- Network Security
- Threat Analysis
- Ethical Hacking

### Seed Data Requirements

**INSERT statements needed:**

1. **Courses Table:**
   - 8 formal courses (Physics, Math, Chemistry, Biology, Programming, English, Electronics & Communication)
   - 4 career paths (Cyber Security, Cloud Computing, AI, Advanced Programming)
   - All with descriptions, categories, display_order

2. **Skills Table:**
   - Minimum 30 common skills
   - Examples: Python, JavaScript, React, SQL, HTML, CSS, Git, Docker, AWS, Classical Mechanics, Algebra, Calculus, Data Analysis, Problem Solving, Communication, etc.

3. **Course_Skills Mapping:**
   - Map 3-5 skills to each course
   - Set mastery_contribution values (typically 15-25 points per course)

4. **Sample Modules and Lessons:**
   - Physics: 2 complete modules with 3-4 lessons each
   - Programming: 2 complete modules with 3-4 lessons each
   - Other courses: 1 module with 2-3 lessons (placeholders)

5. **Sample Jobs (Optional):**
   - 5-10 job postings with requirements JSON
   - Mix of entry-level and mid-level positions
   - Include: Python Developer, Web Developer, Data Analyst, Network Engineer, etc.

### Lesson Content Format

**Text Lessons:** Store as HTML in lessons.content column
```html
Newton's First Law
Newton's First Law states that an object at rest stays at rest, and an object in motion stays in motion with the same speed and direction, unless acted upon by an unbalanced force.

Real-World Examples

  A book on a table doesn't move unless you push it
  A hockey puck slides across ice and keeps going
  You lurch forward when a car brakes suddenly


The Science
This law is also called the law of inertia. Inertia is the tendency of objects to resist changes in their motion...
```

**Simulation Lessons:** Store config JSON in lessons.simulation_config
```json
{
  "type": "pendulum",
  "library": "r3f",
  "params": {
    "length": 1.0,
    "mass": 0.5,
    "initialAngle": 30,
    "gravity": 9.8
  },
  "controls": ["length", "mass", "angle"],
  "displayMetrics": ["period", "velocity", "energy"]
}
```

---

## Development Setup Instructions

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create environment file:**
   ```bash
   cp .env.example .env
   # Edit .env and add your OpenAI API key
   ```

5. **Initialize database:**
   ```bash
   sqlite3 database.db < schema.sql
   sqlite3 database.db < seed_data.sql
   ```

6. **Create uploads directory:**
   ```bash
   mkdir -p uploads/resumes
   ```

7. **Run development server:**
   ```bash
   python run.py
   ```
   Server will start on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment (if needed):**
   ```bash
   # Create .env.local if API URL differs
   echo "VITE_API_URL=http://localhost:5000" > .env.local
   ```

4. **Run development server:**
   ```bash
   npm run dev
   ```
   App will start on `http://localhost:5173`

### First Run

1. Backend running on port 5000
2. Frontend running on port 5173
3. Open browser to `http://localhost:5173`
4. Register new account
5. Explore courses, lessons, AI chat, resume upload

---

## Manual Testing

### Test 1: User Registration and Authentication

**Steps:**
1. Navigate to `http://localhost:5173/register`
2. Fill in form:
   - Full Name: "Test User"
   - Email: "test@example.com"
   - Password: "password123"
   - Confirm Password: "password123"
3. Click "Register"

**Expected Results:**
- Registration succeeds
- Automatically logged in
- Redirected to `/dashboard`
- Token stored in localStorage
- Welcome message shows "Test User"

**Test Invalid Registration:**
- Try existing email → Error: "Email already exists"
- Try short password (<8 chars) → Error: "Password too weak"
- Try mismatched passwords → Error: "Passwords don't match"
- Try invalid email format → Error: "Invalid email format"

---

### Test 2: Login and Logout

**Steps:**
1. Navigate to `http://localhost:5173/login`
2. Enter credentials:
   - Email: "test@example.com"
   - Password: "password123"
3. Click "Login"

**Expected Results:**
- Login succeeds
- Redirected to `/dashboard`
- Token stored in localStorage

**Test Logout:**
1. Click user menu (top right)
2. Click "Logout"

**Expected Results:**
- Token removed from localStorage
- Redirected to `/login`
- Cannot access protected routes

---

### Test 3: Browse and Start Course

**Steps:**
1. Login as test user
2. Navigate to `/courses` or click "Courses" in nav
3. View course catalog
4. Click on "Physics" course card
5. View course modules and lessons
6. Click on first lesson "Newton's First Law"

**Expected Results:**
- Course catalog shows all available courses
- Physics course shows 2 modules (Mechanics, Energy)
- Clicking course opens course detail page
- Lesson viewer loads with lesson content
- AI chat sidebar visible (desktop) or toggleable (mobile)
- Progress tracking initialized (status: 'in_progress')

---

### Test 4: Complete Lesson and Track Progress

**Steps:**
1. In lesson viewer, read through content
2. Scroll to bottom
3. Click "Mark as Complete" button

**Expected Results:**
- Progress saved to database
- Lesson marked as completed (checkmark appears)
- Skills updated (user_skills table)
- Dashboard shows updated progress percentage
- "Next Lesson" button appears

**Verify in Dashboard:**
1. Navigate to `/dashboard`
2. Check overall stats:
   - Completed lessons: 1
   - Active courses shows Physics with updated progress
   - Skills badges show "Classical Mechanics" with small mastery level

---

### Test 5: AI Instructor Chat

**Steps:**
1. Open any lesson (e.g., Newton's First Law)
2. In AI chat sidebar, type: "Can you explain this concept simply?"
3. Send message

**Expected Results:**
- Message appears in chat as user bubble (blue, right-aligned)
- Loading indicator shows while waiting
- AI response appears as assistant bubble (gray, left-aligned)
- Response is contextual to the lesson
- Response is encouraging and supportive
- Messages stored in ai_conversations table

**Test General Chat:**
1. Navigate to `/ai-chat` (standalone chat page)
2. Ask: "What career paths are available in technology?"

**Expected Results:**
- AI responds without lesson context
- Suggests relevant career paths available in platform
- Encourages exploration

---

### Test 6: AR/VR Simulation

**Steps:**
1. Navigate to Physics course
2. Open "Pendulum Simulation" lesson
3. Adjust sliders (length, mass, angle)
4. Observe animation changes in real-time
5. Click "Reset" button

**Expected Results:**
- 3D pendulum renders using React-Three-Fiber
- Mouse/touch controls work (orbit, zoom)
- Sliders update parameters immediately
- Animation reflects physics calculations
- Metrics displayed (period, velocity, energy)
- Reset returns to initial state
- Mobile: Touch controls work smoothly

**Test VR Mode (if WebXR device available):**
1. Click "Enter VR" button
2. Put on VR headset

**Expected Results:**
- Enters immersive VR mode
- Hand controllers or gaze controls work
- Can interact with simulation in 3D space

---

### Test 7: Resume Upload and Analysis

**Steps:**
1. Prepare test resume (PDF or DOCX with skills like Python, JavaScript)
2. Navigate to `/resume`
3. Drag resume file to upload area or click to browse
4. Select file and upload

**Expected Results:**
- Upload progress shown
- "Analyzing..." indicators appear
- Analysis completes and displays:
  - ATS score (0-100) with color coding
  - Extracted skills badges
  - Matched skills (green checkmarks)
  - Missing skills (red X marks)
  - Course recommendations based on gaps
- Score breakdown shown (formatting, keywords, readability)

**Test Invalid Upload:**
- Try uploading .txt file → Error: "Only PDF and DOCX supported"
- Try uploading 10MB file → Error: "File must be under 5MB"

---

### Test 8: Skill Gap Analysis

**Steps:**
1. After uploading resume, click "View Skill Gaps"
2. Review gap analysis page

**Expected Results:**
- Left column: Missing skills with importance tags
- Right column: Existing skills from resume
- Recommendations show relevant courses
- "Start Learning" buttons link to courses
- Visual progress tracker shows path to fill gaps

---

### Test 9: Job Recommendations

**Steps:**
1. Complete a few lessons to build skill profile
2. Navigate to `/jobs`
3. View job recommendations

**Expected Results:**
- Jobs sorted by match score (highest first)
- Each job card shows:
  - Job title, company, location
  - Match score percentage
  - Matching skills (green pills)
  - Missing skills (red pills with "Learn" links)
- Can save jobs (status changes to "Saved")
- Can dismiss jobs (removed from recommended list)
- Saved jobs appear in "Saved" tab

**Test Job Actions:**
1. Click "Save" on a job → Status updates to "saved"
2. Click "View Details" → Details expand or modal opens
3. Click "Apply" → External URL opens in new tab

---

### Test 10: Progress Dashboard

**Steps:**
1. Complete several lessons across different courses
2. Navigate to `/progress`

**Expected Results:**
- Overall stats:
  - Total lessons completed
  - Study time calculated
  - Completion percentage
  - Study streak days
- Charts display:
  - Pie/donut chart of overall completion
  - Bar chart of time per subject
  - Calendar view of study streak
- Activity timeline shows recent lesson completions
- Motivational messages based on progress

---

### Test 11: Skills Page

**Steps:**
1. Navigate to `/skills`
2. View all acquired skills

**Expected Results:**
- Skills displayed as cards
- Each skill shows:
  - Name and icon
  - Mastery level (0-100) with progress bar
  - Related courses
  - "Credential eligible" badge if mastery > 80
- Filter by category works (Technical, Soft Skills, Certifications)
- Sort by mastery level works
- Click skill shows detailed view with learning path

---

### Test 12: Mobile Responsiveness

**Steps:**
1. Open browser DevTools
2. Toggle device toolbar (mobile view)
3. Test iPhone and Android screen sizes
4. Navigate through all pages

**Expected Results:**
- All pages render correctly on mobile
- Navbar converts to hamburger menu
- Sidebar slides in from left when hamburger clicked
- Cards stack vertically
- Touch targets are at least 44px
- Simulations work with touch controls
- AI chat sidebar toggleable on mobile (doesn't cover content)
- Forms are easily fillable on mobile keyboard
- No horizontal scrolling
- Text is readable without zooming

---

### Test 13: Error Handling

**Test Invalid API Requests:**
1. In browser console: `localStorage.removeItem('token')`
2. Try to access `/dashboard`

**Expected:** Redirected to `/login`

**Test Network Errors:**
1. Stop backend server
2. Try to load a course

**Expected:** Error message: "Unable to load courses. Please try again."

**Test Invalid Lesson ID:**
1. Navigate to `/lessons/99999` (non-existent ID)

**Expected:** 404 error or "Lesson not found" message

---

### Test 14: JWT Token Expiration

**Steps:**
1. Login
2. Wait 24 hours (or manually create expired token)
3. Try to access protected route

**Expected Results:**
- Token validation fails
- Redirected to `/login`
- Message: "Session expired. Please login again."

---

### Test 15: AI Chat Edge Cases

**Test Empty Message:**
1. Try sending empty message in AI chat

**Expected:** Input validation prevents sending, or error returned

**Test Very Long Message:**
1. Send message > 2000 characters

**Expected:** Error: "Message too long"

**Test OpenAI API Failure:**
1. Set invalid OpenAI API key in .env
2. Try sending message

**Expected:** Error: "AI temporarily unavailable. Please try again later."

---

### Performance Testing

**Test Large Course Load:**
1. Seed database with 50+ courses, 200+ lessons
2. Load course catalog

**Expected:** Page loads within 2 seconds

**Test Simulation Performance:**
1. Open pendulum simulation
2. Monitor FPS (should maintain 30+ FPS on mid-range devices)

**Test Mobile Performance:**
1. Test on actual mobile device (not just DevTools)
2. Check simulation smoothness
3. Verify no lag in UI interactions

---

## Edge Cases and Error Scenarios

### Database Edge Cases
- User completes same lesson twice → Update existing record, don't duplicate
- Skill mastery exceeds 100 → Cap at 100
- User deletes account → Cascade delete all related data

### Resume Analysis Edge Cases
- Resume with no recognizable skills → ATS score calculated on formatting/readability only
- Very short resume (<100 words) → Lower ATS score, warning message
- Resume in unsupported language → Extract text but skill matching may fail (acceptable)

### AI Chat Edge Cases
- Rapid message sending → Rate limit or queue requests
- Offensive language → Polite deflection, no engagement
- Quiz answer requests → Provide guidance, not direct answers

### Simulation Edge Cases
- Invalid parameters (e.g., negative mass) → Validation error, reset to defaults
- WebGL not supported → Fallback message: "Your browser doesn't support 3D graphics"

---

## Environment Variables Checklist

**Backend .env:**
- [ ] SECRET_KEY set (unique, not default)
- [ ] JWT_SECRET_KEY set (unique, not default)
- [ ] OPENAI_API_KEY set (valid key)
- [ ] DATABASE_PATH set
- [ ] UPLOAD_FOLDER exists and writable
- [ ] MAX_UPLOAD_SIZE configured

**Frontend .env.local (if needed):**
- [ ] VITE_API_URL set to backend URL

---

## Pre-Launch Checklist

- [ ] Database schema created and seeded
- [ ] Sample content added (at least 2 full courses)
- [ ] OpenAI API key configured and working
- [ ] All API endpoints tested
- [ ] Frontend routes working
- [ ] Authentication flow complete
- [ ] File uploads working
- [ ] Simulations rendering correctly
- [ ] Mobile responsive on all pages
- [ ] Error handling implemented
- [ ] CORS configured correctly
- [ ] JWT tokens working with 24-hour expiration
- [ ] Resume upload and analysis working
- [ ] Job recommendations generating
- [ ] AI instructor responding appropriately
- [ ] Progress tracking updating correctly

---

## Known Limitations (For Future Enhancement)

1. **No real-time collaboration** - Single-user experience
2. **No video lessons** - Only text and simulations in MVP
3. **No quiz grading** - Basic quiz structure, manual implementation needed
4. **Limited AR features** - VR-focused, mobile AR limited
5. **No payment system** - All courses free access
6. **No instructor accounts** - Only learner accounts
7. **No course creation UI** - Courses added via SQL only
8. **No dark mode** - Light theme only
9. **No internationalization** - English only
10. **No push notifications** - No mobile app, no notifications
11. **Basic search** - No advanced filtering or full-text search
12. **No social features** - No leaderboards, friends, sharing
13. **Limited job scraping** - Jobs must be manually added to database
14. **No certificate generation** - Skill mastery tracked but no formal certificates
