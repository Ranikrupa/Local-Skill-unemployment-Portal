LOCAL SKILL DEVELOPMENT AND EMPLOYMENT INFORMATION PORTAL
=========================================================

FEATURES
- Separate Student/Job Seeker and Company/Training Provider registration.
- Secure password hashing and login sessions.
- Browse and search Job, Internship and Training opportunities.
- Filter opportunities by C, C++, Java, Python, JavaScript, HTML, CSS, SQL and other skill categories.
- Company posting form includes a main skill selector and optional additional skills.
- Students and companies use the same login page; the system recognises the account type automatically.
- Company dashboard to publish opportunities.
- Student dashboard to view submitted applications.
- Company dashboard to view applicants.
- SQLite database is created automatically (no MySQL or XAMPP required).

REQUIREMENTS
- Python 3.10 or newer
- VS Code (recommended)

RUN ON WINDOWS
1. Extract this ZIP file.
2. Open the extracted LocalSkillPortal folder in VS Code.
3. Open Terminal > New Terminal.
4. Run:
      py -m venv venv
      .\venv\Scripts\Activate.ps1
      py -m pip install -r requirements.txt
      py app.py
   If PowerShell blocks activation, run:
      Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   Then activate the environment again.
5. Open this address in your browser:
      http://127.0.0.1:5000

FIRST TEST
1. Register as Student / Job seeker.
2. Log out.
3. Register a second account as Company / Training provider.
4. Login as company and select Post opportunity.
5. Publish a Job, Internship or Training.## PROJECT WORKFLOW

The Local Skill Development and Employment Information Portal connects students and job seekers with companies and training providers.

### 1. Student / Job Seeker
- Register using personal details.
- Login to the portal.
- Browse available jobs, internships and training programs.
- Search and filter opportunities based on skills.
- View opportunity details and apply.
- Track submitted applications through the student dashboard.

### 2. Company / Training Provider
- Register as a company or training provider.
- Login to the portal.
- Access the company dashboard.
- Post new job opportunities, internships and training programs.
- Specify required skills and eligibility criteria.
- View applications submitted by students.

### 3. Application Process
- Students select an opportunity.
- Students submit their application.
- Application details are stored in the database.
- Companies can view applicants through their dashboard.

### 4. System Workflow

Registration → Login → Dashboard → Browse / Post Opportunities → Apply → Manage Applications

### 5. Main Objective

The main objective of this project is to provide a simple and accessible platform where students can discover local employment opportunities, improve their skills and connect with potential employers.

This portal helps reduce the gap between job seekers and companies by bringing employment and training information into one platform.
6. Log out and login as student; open the listing and apply.
7. Check each dashboard.

DATABASE
- portal.db is created in the project folder the first time app.py runs.
- Tables: users, opportunities, applications.
- Keep portal.db safe; it contains your local test data.

IMPORTANT
- This is a student project starter, not production-ready software.
- Before deployment, set a strong secret key using an environment variable,
  add email verification/password reset, validate uploads if added, add CSRF
  protection, HTTPS, rate limiting, and company verification.
- Do not commit real user data or passwords to a public repository.
PROJECT WORKFLOW

1. Student Registration
- Students register using their personal details.
- Students log in to browse available opportunities.

2. Company Registration
- Companies register on the portal.
- Companies can post jobs, internships and training programs.

3. Search Opportunities
- Students can search opportunities by skills.
- Students can view job and training details.

4. Apply for Opportunities
- Students submit applications.
- Application details are stored in the database.

5. Manage Applications
- Students can view their submitted applications.
- Companies can view applications received.

PROJECT OBJECTIVE

The main objective is to connect students and job seekers
with local companies and training providers through a
simple employment information platform.

FUTURE ENHANCEMENTS

1. Email notifications for application updates.
2. Advanced skill-based opportunity search.
3. Company verification system.
4. Application status tracking.
5. Improved mobile-friendly interface.
