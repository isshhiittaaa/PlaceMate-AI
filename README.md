# PlaceMate AI – Intelligent Placement Assistance Platform

**PlaceMate AI** is a full-stack, AI-powered placement assistance platform designed to streamline campus recruitment by connecting students, recruiters, and administrators through a centralized system.

The platform simplifies the placement lifecycle through intelligent resume analysis, job matching, skill-gap identification, career recommendations, and recruitment management. It also integrates generative AI to provide personalized career guidance and learning roadmaps, helping students make informed career decisions.

## Key Features

### 1. Student Module
- Student registration, login, and profile management.
- Browse and explore available job opportunities.
- Apply for jobs and track application statuses.
- Upload and analyze resumes.
- View resume-to-job matching scores.
- Identify missing skills through skill-gap analysis.
- Manage projects, internships, and professional skills.
- Access personalized career recommendations.

### 2. Recruiter Module
- Dedicated recruiter dashboard.
- Create, update, and manage job postings.
- View applicants and their resume match scores.
- Review student profiles and applications.
- Update application statuses.
- Manage recruitment rounds and interview feedback.

### 3. Admin Module
- Centralized administrative dashboard.
- Manage student and recruiter accounts.
- Manage companies and job postings.
- Monitor applications and recruitment activities.
- Manage user and job statuses.

### 4. AI-Powered Features

**Resume Intelligence**
- Resume parsing and information extraction.
- Skill extraction using NLP techniques.
- Resume-to-job matching using TF-IDF and cosine similarity.
- Automated skill-gap identification.

**AI Career Mentor**
- AI-powered career guidance using Groq integration.
- Personalized career recommendations.
- Career assistance based on student profiles and skills.

**Personalized Career Roadmaps**
- AI-assisted learning roadmap generation.
- Personalized skill-development planning.
- Structured roadmap tasks and learning resources.
- Career-oriented guidance based on skill gaps.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, CSS |
| Build Tool | Vite |
| Backend | Python, Flask |
| Database | PostgreSQL, SQLAlchemy |
| Authentication | JWT |
| AI Integration | Groq API |
| Machine Learning | Scikit-learn, TF-IDF, Cosine Similarity |
| NLP | Python NLP techniques |
| Resume Processing | PDF and TXT parsing |
| API Communication | REST APIs |
| Version Control | Git, GitHub |

## Project Structure

```text
PlaceMate-AI/
│
├── backend/
│   ├── app/
│   │   ├── ai/
│   │   │   ├── career_mentor.py
│   │   │   ├── groq_service.py
│   │   │   ├── roadmap_generator.py
│   │   │   └── skill_gap_analyzer.py
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── utils/
│   ├── migrations/
│   ├── .env.example
│   ├── requirements.txt
│   └── run.py
│
├── database/
│   ├── schema.sql
│   └── seed_data.py
│
├── docs/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── pages/
│   │   ├── services/
│   │   └── utils/
│   ├── package.json
│   └── package-lock.json
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.12+
- Node.js and npm
- PostgreSQL
- Git
- Groq API key for AI-powered features

### 1. Clone the Repository

```bash
git clone https://github.com/isshhhiittaaa/PlaceMate-AI.git
cd PlaceMate-AI
```

### 2. Backend Setup

Navigate to the backend directory:

```powershell
cd backend
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory using `.env.example` as a reference.

Configure the following variables:

```env
SECRET_KEY=your_flask_secret_key
JWT_SECRET_KEY=your_jwt_secret_key
DATABASE_URL=your_postgresql_connection_string
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder values with your actual credentials.

**Important:** Never commit your `.env` file or expose API keys and database credentials publicly.

### 4. Database Setup

- Create a PostgreSQL database.
- Configure `DATABASE_URL` in your backend `.env` file.
- Apply the database migrations using Flask-Migrate:

```powershell
flask db upgrade
```

### 5. Run the Backend

From the backend directory:

```powershell
python run.py
```

Backend URL:

`http://127.0.0.1:5000`

### 6. Run the Frontend

Open a separate terminal:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

Frontend URL:

`http://localhost:5173`

## Current Development Status

- [x] Student registration, authentication, and profile management.
- [x] Recruiter and administrator modules.
- [x] Role-based access control.
- [x] Job posting and application management.
- [x] Resume parsing and skill extraction.
- [x] Resume-to-job similarity scoring.
- [x] Skill-gap analysis and career recommendations.
- [x] Recruitment round management.
- [x] Student projects and internship management.
- [x] Groq-powered AI integration.
- [x] AI Career Mentor.
- [x] Personalized AI Career Roadmap Generator.
- [x] Learning resources and roadmap tasks.
- [ ] AI-driven mock interview preparation.
- [ ] Advanced RAG-based contextual career assistance.

## Future Enhancements

- AI-assisted resume improvement and job-description tailoring.
- AI-generated mock interview questions and personalized feedback.
- Retrieval-Augmented Generation (RAG) for context-aware career guidance.
- Advanced analytics for placement trends and student performance.
- Personalized career development recommendations.

## Author

**Ishita Srivastava**  
B.Tech – Computer Science and Engineering  
KIIT University

GitHub: [@isshhhiittaaa](https://github.com/isshhhiittaaa)

**Project Repository:** [PlaceMate AI](https://github.com/isshhhiittaaa/PlaceMate-AI)

---

*PlaceMate AI – Making campus placements smarter, more organized, and more accessible.*
