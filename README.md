# 🚀 Talent Hub – Full Stack Job Portal

Talent Hub is a modern full-stack recruitment platform that bridges the gap between job seekers and recruiters. Built with React, Supabase, Clerk Authentication, Tailwind CSS, and Shadcn UI, the platform enables seamless job discovery, application tracking, company management, and hiring workflows through a secure role-based system.

🔗 **Repository:** https://github.com/theashuspeaks/TalentHub.git

---

## 🌟 Features

### 👤 Authentication & User Management

- Secure authentication with Clerk
- Sign Up & Sign In
- Protected Routes
- User onboarding process
- Candidate and Recruiter roles
- Role-based access control

### 💼 Job Discovery

- Browse available jobs
- Search jobs by title, company, or keywords
- Filter jobs by category and location
- Detailed job information page
- Save and unsave jobs
- Responsive job browsing experience

### 📝 Application Management

- Apply to jobs directly
- Track application status
- View submitted applications
- Manage job applications
- Recruiters can review applicants

### 🏢 Company Management

- Add new companies
- Manage company profiles
- Associate jobs with companies
- Company-based job listings

### 📊 Recruiter Dashboard

- Post new job openings
- Manage created jobs
- View applicant details
- Delete job listings
- Monitor hiring activities

### 🎨 Modern User Experience

- Fully responsive design
- Built with Shadcn UI components
- Tailwind CSS styling
- Clean and intuitive interface
- Optimized user workflows

---

## 🛠️ Tech Stack

### Frontend

- React.js
- React Router DOM
- Tailwind CSS
- Shadcn UI
- React Hook Form
- Zod

### Backend & Database

- Supabase
- PostgreSQL

### Authentication

- Clerk

### Deployment

- Vercel
- Supabase

---

## 📂 Project Structure

```bash
TalentHub/
├── public/
├── src/
│   ├── api/
│   ├── components/
│   ├── data/
│   ├── hooks/
│   ├── layouts/
│   ├── lib/
│   ├── pages/
│   ├── utils/
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── .env
├── .gitignore
├── package.json
├── vite.config.js
├── tailwind.config.js
├── vercel.json
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/theashuspeaks/TalentHub.git
cd TalentHub
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Start Development Server

```bash
npm run dev
```

Application will be available at:

```bash
http://localhost:5173
```

---

## 🗄️ Database Schema

### Users

- id
- name
- email
- role

### Companies

- id
- company_name
- logo_url
- description

### Jobs

- id
- title
- description
- location
- salary
- company_id
- recruiter_id

### Applications

- id
- applicant_id
- job_id
- resume_url
- application_status

### Saved Jobs

- id
- user_id
- job_id

---

## 🔐 Authentication Flow

1. User signs up using Clerk.
2. User completes onboarding.
3. User selects Candidate or Recruiter role.
4. Protected routes are enabled.
5. Users can apply for jobs or post jobs based on their role.

---

## 📸 Core Pages

- Home / Landing Page
- Job Listings
- Job Details
- Saved Jobs
- My Applications
- My Posted Jobs
- Add Company
- Post Job
- User Onboarding

---

## 🚀 Key Highlights

- Secure role-based authentication using Clerk.
- Real-time database powered by Supabase PostgreSQL.
- Advanced job search and filtering system.
- Job application tracking workflow.
- Recruiter hiring dashboard and applicant management.
- Save-job functionality for candidates.
- Responsive design across desktop, tablet, and mobile devices.
- Form validation using React Hook Form and Zod.
- Modern UI built with Shadcn UI and Tailwind CSS.

---

## 📈 Key Achievements

- Built a production-ready job portal supporting both candidates and recruiters.
- Implemented secure authentication and role-based authorization using Clerk.
- Designed and integrated a PostgreSQL database using Supabase.
- Developed job posting, application tracking, and applicant management workflows.
- Implemented advanced search, filtering, and saved-job functionality.
- Created a responsive UI using Tailwind CSS and Shadcn UI.
- Deployed the application using Vercel with cloud-hosted backend services.

---

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

Deploy the frontend on Vercel and connect it with Supabase for database and backend services.

---

## 🔒 Environment Variables

Ensure your `.env` file is added to `.gitignore`:

```gitignore
.env
.env.local
.env.production
```

If the file was previously committed:

```bash
git rm --cached .env
git commit -m "Remove env file"
git push origin main
```

---

## 👨‍💻 Author

**Ashutosh Mishra**

- GitHub: https://github.com/theashuspeaks

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, consider giving the repository a star!