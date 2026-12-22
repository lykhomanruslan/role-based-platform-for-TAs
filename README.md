# Educable

Educable is a role-based learning management platform for university courses and exercise sessions. It brings course enrollment, session scheduling, QR attendance, task submissions, automatic points calculation, and student reporting into one responsive web application.

## Features

### For students
- Browse, enroll in, and leave available courses
- View enrolled course details and registered sessions
- Register for exercise sessions
- Receive a personal QR code for attendance
- Complete task submission forms with support for skipped questions and multiple selections
- View accumulated points in the profile

### For instructors
- Create and manage courses and exercise sessions
- Upload course materials
- Build task forms with custom questions, options, and points per option
- Review every student's submitted answers and calculated grade
- Monitor enrolled students, attendance, and course points
- Export student names, email addresses, and points as a PDF
- Open the QR attendance scanner

### For teaching assistants
- Access a dedicated dashboard with assigned courses
- Assist with attendance, submissions, and course activities according to assigned permissions

### For administrators
- Manage registered users from a dedicated dashboard
- Assign student, instructor, teaching assistant, and administrator roles
- Assign instructor or teaching assistant roles for specific courses

## Tech stack

- **Frontend:** React 18, TypeScript, Vite 5
- **Routing:** React Router
- **UI:** Tailwind CSS, shadcn/ui, Radix UI, Lucide icons
- **Server state:** TanStack Query
- **Backend:** Supabase authentication, Postgres, row-level security, and migrations
- **Documents and reports:** jsPDF, jsPDF-AutoTable, SheetJS
- **Attendance:** QR code generation and scanning

## Application roles and routes

| Role | Default dashboard | Main purpose |
| --- | --- | --- |
| Student | `/student` | Courses, sessions, tasks, attendance, and personal points |
| Instructor | `/instructor` | Course, session, task, student, and attendance management |
| Teaching assistant | `/ta` | Assigned courses and permitted teaching-support activities |
| Administrator | `/admin` | User and course-specific role management |

Shared authenticated routes include `/profile` and, for authorized staff, `/scanner`. The `/auth` page handles sign-in and registration.

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm
- A configured Supabase project, or Lovable Cloud, for authentication and data storage

### Installation

```bash
git clone https://github.com/lykhomanruslan/educable.git
cd educable
npm install
npm run dev
```

Vite serves the application locally and prints the local URL in the terminal.

### Backend configuration

1. Apply the SQL files in `supabase/migrations/` in filename order to create the tables, role logic, and row-level security policies.
2. Configure email authentication and the application URLs in the authentication provider.
3. Connect the frontend to the backend through Lovable, or update the generated client in `src/integrations/supabase/client.ts` for the intended project.
4. Create an account through `/auth`. New accounts use the default role logic defined in the database migrations; an administrator can subsequently assign elevated roles.

> Keep private API keys, service-role credentials, and local `.env` files out of version control. Browser configuration must use publishable keys only.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run build:dev` | Create a development-mode build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

## Project structure

```text
src/
├── assets/                  # Static images and visual assets
├── components/
│   ├── admin/               # Administrator role-assignment tools
│   ├── instructor/          # Course, session, task, and reporting tools
│   ├── student/             # Student task submission tools
│   └── ui/                  # Reusable shadcn/ui components
├── hooks/                   # Authentication and shared UI hooks
├── integrations/supabase/   # Generated Supabase client and database types
├── lib/                     # Shared utilities
└── pages/                   # Route-level application screens
supabase/
└── migrations/              # Ordered database schema and security migrations
```

## Deployment

Run `npm run build` and deploy the generated `dist/` directory to a static hosting provider, or publish directly from Lovable. Configure the host to serve `index.html` for application routes, and add the deployed URL to the authentication provider's allowed site and redirect URLs.

## Data and security

Authorization is enforced through protected frontend routes and Supabase row-level security policies. Database migrations contain the authoritative role and course-assignment rules. Review those policies before connecting the repository to a production backend or importing real student data.

## Contributing

1. Create a focused branch for the change.
2. Keep database changes in new, ordered migration files rather than editing applied migrations.
3. Run `npm run lint` and `npm run build` before submitting changes.
4. Test each affected role with its own account and permissions.

## License

No open-source license has been specified for this repository.
