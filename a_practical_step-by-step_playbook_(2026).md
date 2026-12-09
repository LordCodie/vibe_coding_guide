# Full-Stack Application Development with AI Coding Agents
**A Practical Step-by-Step Playbook (2026)**

> **Purpose:** A reusable guide for planning, building, testing, debugging, and deploying full-stack applications using AI coding agents such as Claude Code, Cursor, and GitHub Copilot.

---

## Table of Contents
1. [The Right Mindset](#1-the-right-mindset)
2. [Understanding AI Coding Agents](#2-understanding-ai-coding-agents)
3. [Phase 1: Plan Your Application](#3-phase-1-plan-your-application)
4. [Phase 2: Design the Architecture](#4-phase-2-design-the-architecture)
5. [Phase 3: Set Up the Project](#5-phase-3-set-up-the-project)
6. [Phase 4: Build the Backend](#6-phase-4-build-the-backend)
7. [Phase 5: Build the Frontend](#7-phase-5-build-the-frontend)
8. [Phase 6: Connect Frontend and Backend](#8-phase-6-connect-frontend-and-backend)
9. [Phase 7: Test and Debug](#9-phase-7-test-and-debug)
10. [Phase 8: Security and Validation](#10-phase-8-security-and-validation)
11. [Phase 9: Deploy the Application](#11-phase-9-deploy-the-application)
12. [Working Effectively with AI Agents](#12-working-effectively-with-ai-agents)
13. [Reusable AI Prompt Library](#13-reusable-ai-prompt-library)
14. [Project Development Checklist](#14-project-development-checklist)
15. [The Golden Rules](#15-the-golden-rules)

---

## 1. The Right Mindset

Building a full-stack application with AI is not about asking an AI to build an entire application in one prompt. It is about directing an AI coding agent through a structured development process.

Think of the AI as a very capable junior developer:
* It can write code.
* It can create and modify files.
* It can inspect your project.
* It can execute terminal commands.
* It can run tests.
* It can investigate errors.
* It can suggest architectural improvements.

However, **you** remain responsible for:
* Deciding what the application should do.
* Approving the architecture.
* Defining the expected behaviour.
* Reviewing important code changes.
* Testing the application.
* Making sure the final product solves the intended problem.

> **The golden principle:** You provide direction. The AI handles implementation. You verify the results.

The development cycle should always look like this:

```text
PLAN
  ↓
DESIGN
  ↓
IMPLEMENT
  ↓
REVIEW
  ↓
TEST
  ↓
FIX
  ↓
APPROVE
  ↓
NEXT FEATURE
```

Never skip directly from planning to building everything.

---

## 2. Understanding AI Coding Agents

An AI coding agent is different from ordinary code autocomplete. Instead of suggesting the next line of code, an agent can work across your entire project.

**Examples:**
* Claude Code
* Cursor
* GitHub Copilot

A coding agent can:
* Read your existing project.
* Understand relationships between files.
* Propose an implementation plan.
* Create or modify multiple files.
* Execute terminal commands.
* Run your application.
* Execute automated tests.
* Investigate and fix errors.

### How to communicate with an AI agent

Avoid vague instructions.

**Bad prompt:**
```text
Build me a complete application.
```

**Better prompt:**
```text
Build the task creation feature.

Requirements:
- Users must be able to create a task.
- Every task must have a title.
- A description is optional.
- The task must belong to the authenticated user.
- Validate all incoming data.
- Save the task in PostgreSQL.
- Return the created task as JSON.
- Include appropriate error handling.
- Write tests for the endpoint.

Before modifying files, explain your implementation plan.
```

The more specific your instructions, the more predictable the results.

---

## 3. Phase 1: Plan Your Application

Never start coding before understanding what you are building. Start with a simple application brief.

### 3.1 Define the application

Answer these questions:

| Question | Description |
| :--- | :--- |
| **What am I building?** | Describe the application in one sentence. |
| **Who is it for?** | Define the target users. |
| **What problem does it solve?** | Identify the main problem. |
| **What are the core features?** | List 3–5 essential features. |
| **Does it need authentication?** | Determine whether users need accounts. |
| **Does it need a database?** | Identify what information needs storing. |
| **Does it need payments?** | Determine whether payment functionality is required. |

### 3.2 Create an application brief

Use this template for every new project:

```markdown
# Application Brief

## Application Name
[Name]

## Application Overview
[Explain what the application does.]

## Problem Being Solved
[What problem does this application solve?]

## Target Users
[Who will use this application?]

## Core Features
1. [Feature one]
2. [Feature two]
3. [Feature three]
4. [Feature four]
5. [Feature five]

## User Authentication
[Yes / No]

## Database Requirements
[Describe the information that needs to be stored.]

## External Integrations
[List APIs or external services.]

## Preferred Technology Stack
[Your preferred technologies, if any.]

## Additional Requirements
[Any special requirements.]
```

### 3.3 Separate essential features from future features

Do not attempt to build everything immediately. Divide features into three categories:

* **MVP — Must Have:** Features required for the application to work.
* **Version 2 — Should Have:** Useful improvements that can be added after the MVP.
* **Future Features — Could Have:** Optional functionality that is not necessary initially.

**Example:**

```text
MVP
- User registration
- User login
- Create tasks
- View tasks
- Update tasks
- Delete tasks

VERSION 2
- Email notifications
- Task categories
- Task filtering

FUTURE
- Team collaboration
- Analytics dashboard
- Mobile application
```

> **Deliverable:** A clear application brief and prioritised feature list.

---

## 4. Phase 2: Design the Architecture

This is one of the most important stages. Before writing code, ask the AI agent to design the application's architecture. Do not allow it to immediately start implementing everything.

### 4.1 Ask for a technical architecture

Use this prompt:

```text
I am planning to build an application.

Here is my application brief:

[PASTE APPLICATION BRIEF]

Before writing any code, analyse the requirements and propose:

1. Recommended technology stack.
2. Frontend architecture.
3. Backend architecture.
4. Database structure.
5. Database relationships.
6. API endpoints.
7. Authentication approach.
8. Main application pages.
9. Recommended folder structure.
10. External services and integrations.

Explain the purpose of each component in simple language.

Identify any architectural risks or missing requirements.

Do not write code yet.
```

### 4.2 Choose your technology stack

A practical default stack for many modern applications is:

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js + React | User interface |
| **Styling** | Tailwind CSS | Application styling |
| **Backend** | Next.js API routes or FastAPI | Business logic and APIs |
| **Database** | PostgreSQL | Persistent data storage |
| **ORM** | Prisma or SQLAlchemy | Database interaction |
| **Authentication** | Auth.js or another suitable provider | User authentication |
| **Validation** | Zod or Pydantic | Validate incoming data |
| **Version control** | Git + GitHub | Track code changes |
| **Frontend hosting** | Vercel | Deploy frontend |
| **Backend hosting** | Railway or another suitable host | Deploy backend |
| **Database hosting** | Managed PostgreSQL | Store application data |

You do not need every technology listed above. Choose one suitable option per requirement. For example, Next.js can handle frontend and backend functionality without requiring a separate FastAPI or Express application. Avoid unnecessary complexity.

### 4.3 Review the database schema

Ask the agent to explain the proposed database tables.

**Example:**

```text
Users
-----
id
name
email
password_hash
created_at

Tasks
-----
id
user_id
title
description
completed
created_at
updated_at
```

**Understand:**
* What information is stored?
* Which tables are connected?
* Which fields are required?
* Which fields are optional?
* What happens when a record is deleted?
* How are users prevented from accessing another user's information?

Do not approve a database schema you do not understand.

### 4.4 Review the API endpoints

**Example:**

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register user |
| `POST` | `/api/auth/login` | Authenticate user |
| `GET` | `/api/tasks` | Retrieve tasks |
| `POST` | `/api/tasks` | Create task |
| `GET` | `/api/tasks/:id` | Retrieve individual task |
| `PATCH` | `/api/tasks/:id` | Update task |
| `DELETE` | `/api/tasks/:id` | Delete task |

Make sure every essential feature has a corresponding backend operation where required.

> **Deliverable:** An approved architecture, database schema, API specification, and project structure.

---

## 5. Phase 3: Set Up the Project

Once the architecture has been approved, initialise the project.

Ask the agent to:
* Create the project directory.
* Initialise the frontend.
* Initialise the backend if separate.
* Configure database connectivity.
* Create environment variable templates.
* Install required dependencies.
* Configure development scripts.
* Create a README.
* Verify that the application starts.

### 5.1 Initial setup prompt

```text
Implement the approved project architecture.

Requirements:

1. Create the agreed folder structure.
2. Initialise the frontend framework.
3. Initialise the backend framework if required.
4. Configure database connectivity.
5. Create environment variable templates.
6. Install only the required dependencies.
7. Add a README with setup instructions.
8. Configure development commands.
9. Ensure the application starts successfully.

Important rules:

- Do not change the approved architecture without asking.
- Do not implement application features yet.
- Do not hardcode secrets or credentials.
- Explain the files and folders created.
- Run the necessary checks to verify the setup.

At the end, report what was created and whether everything works.
```

### 5.2 Example project structure

A possible structure for a Next.js application:

```text
my-app/
│
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── login/
│   ├── register/
│   └── dashboard/
│
├── components/
│   ├── ui/
│   ├── forms/
│   └── layout/
│
├── lib/
│   ├── db.ts
│   ├── auth.ts
│   └── utils.ts
│
├── prisma/
│   └── schema.prisma
│
├── public/
│
├── tests/
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

The actual structure should follow the approved architecture. Do not force this example onto every project.

### 5.3 Environment variables

Store configuration and secrets in environment variables.

**Example:**

```env
DATABASE_URL=
AUTH_SECRET=
API_BASE_URL=
```

**Important:**
* Never commit real secrets to GitHub.
* Keep `.env` files out of version control.
* Provide an `.env.example` file.
* Use separate development and production credentials.
* Configure production secrets through your hosting provider.

> **Deliverable:** A working project skeleton that starts successfully.

---

## 6. Phase 4: Build the Backend

The backend handles the application's logic and data. This includes:
* API endpoints.
* Database operations.
* Authentication.
* Authorisation.
* Business rules.
* Input validation.
* Error handling.

### 6.1 Build one feature at a time

Never ask the AI to implement the entire backend in one prompt. Use this development cycle:

```text
SELECT FEATURE
     ↓
EXPLAIN REQUIREMENTS
     ↓
AI PROPOSES IMPLEMENTATION
     ↓
REVIEW PLAN
     ↓
AI WRITES CODE
     ↓
RUN TESTS
     ↓
REVIEW RESULTS
     ↓
APPROVE FEATURE
```

**Example: Creating a task.**

```text
Implement the task creation feature.

Requirements:

1. Create a POST /api/tasks endpoint.
2. Require authentication.
3. Accept a task title and optional description.
4. Validate incoming data.
5. Associate the task with the authenticated user.
6. Save the task in PostgreSQL.
7. Return the created task.
8. Handle invalid input and database errors.
9. Write automated tests.

Before coding:
- Explain which files need changing.
- Explain how the endpoint will work.
- Identify any database changes.

After coding:
- Run the tests.
- Report the results.
- Explain what changed.

Do not modify unrelated functionality.
```

### 6.2 Follow the CRUD development pattern

Most applications have CRUD functionality:

| Operation | Meaning | Example |
| :--- | :--- | :--- |
| **Create** | Add information | Create a task |
| **Read** | Retrieve information | View tasks |
| **Update** | Modify information | Edit a task |
| **Delete** | Remove information | Delete a task |

For every major database entity, consider whether these operations are required. Do not automatically implement all four if the feature does not need them.

### 6.3 Backend review checklist

Before approving a backend feature, check:
- [ ] Does the endpoint perform the correct operation?
- [ ] Is incoming data validated?
- [ ] Are required fields checked?
- [ ] Are database errors handled?
- [ ] Are appropriate HTTP status codes returned?
- [ ] Is authentication enforced where required?
- [ ] Is user ownership verified?
- [ ] Are sensitive fields excluded from responses?
- [ ] Are automated tests included?
- [ ] Do the tests pass?

> **Deliverable:** A working backend feature with validated API behaviour and passing tests.

---

## 7. Phase 5: Build the Frontend

The frontend is the part of the application users interact with (e.g., login pages, registration pages, dashboards, forms, tables, navigation menus, profile pages, settings pages).

### 7.1 Describe user experiences, not implementation details

Instead of telling the AI how to code a component, describe what the user should experience.

**Bad prompt:**
```text
Create a React component using useState.
```

**Better prompt:**
```text
Create a task dashboard.

The user should be able to:

- View all their tasks.
- Create a new task.
- Mark a task as complete.
- Edit an existing task.
- Delete a task.

The interface should be clean and easy to understand.

Include:
- A page heading.
- A task creation form.
- A list of task cards.
- Completion indicators.
- Loading states.
- Empty states.
- Error messages.
- Success notifications.

Make sure the layout works on desktop and mobile.
```

### 7.2 Build pages individually

Do not build the entire frontend in one request. A sensible order might be:
1. Application layout.
2. Navigation.
3. Authentication pages.
4. Dashboard.
5. Main feature pages.
6. Forms and modals.
7. Settings pages.

The order should follow the application's actual dependencies.

### 7.3 Frontend review checklist

- [ ] Does the page display correctly?
- [ ] Are all buttons functional?
- [ ] Are forms validated?
- [ ] Are loading states implemented?
- [ ] Are error messages understandable?
- [ ] Are success messages displayed?
- [ ] Are empty states handled?
- [ ] Does the layout work on mobile?
- [ ] Is navigation intuitive?
- [ ] Does the interface match the intended design?

> **Deliverable:** Functional frontend pages with working user interactions.

---

## 8. Phase 6: Connect Frontend and Backend

A frontend that looks good is not necessarily a working application. The frontend must communicate with the backend to retrieve and manipulate real data.

### 8.1 Understand the data flow

**Example: Creating a task.**

```text
USER
  |
  | Enters task details
  v
FRONTEND FORM
  |
  | Sends HTTP POST request
  v
BACKEND API
  |
  | Validates request
  v
DATABASE
  |
  | Saves task
  v
BACKEND API
  |
  | Returns response
  v
FRONTEND
  |
  | Updates task list
  v
USER SEES NEW TASK
```

### 8.2 Integration prompt

```text
Connect the task dashboard frontend to the existing backend API.

Requirements:

1. Retrieve tasks from the backend.
2. Display the retrieved tasks.
3. Connect the task creation form.
4. Connect task editing.
5. Connect task deletion.
6. Update the interface after successful operations.
7. Display loading states while requests are processing.
8. Display understandable error messages.
9. Handle expired authentication sessions.
10. Avoid duplicating business logic in the frontend.

Important:
- Use the existing API endpoints.
- Do not create unnecessary duplicate endpoints.
- Do not use hardcoded sample data as production data.
- Verify that all operations work end to end.

Explain any files that need modification before implementation.
```

### 8.3 Test real application behaviour

Test the complete user journey. For example:

```text
1. Open the application.
2. Register an account.
3. Log in.
4. Navigate to the dashboard.
5. Create a task.
6. Refresh the browser.
7. Confirm the task still exists.
8. Edit the task.
9. Mark it as complete.
10. Delete the task.
11. Log out.
```

A successful integration means the application works as one system, not merely that individual components work.

> **Deliverable:** A connected application that successfully communicates with its database through the backend.

---

## 9. Phase 7: Test and Debug

Errors are a normal part of software development. The goal is not to avoid every error. The goal is to identify and resolve errors systematically.

### 9.1 Never give vague error reports

**Bad prompt:**
```text
The application is broken. Fix it.
```

**Better prompt:**
```text
I encountered the following error:

[PASTE EXACT ERROR]

What I was doing:
[EXPLAIN THE ACTION]

Expected behaviour:
[WHAT SHOULD HAVE HAPPENED]

Actual behaviour:
[WHAT HAPPENED INSTEAD]

Please:

1. Investigate the root cause.
2. Identify the file responsible.
3. Explain why the error occurred.
4. Propose a solution.
5. Implement the smallest appropriate fix.
6. Run relevant tests.
7. Check that the fix does not break existing functionality.

Do not make unrelated changes.
```

### 9.2 Debugging procedure

Follow these steps:
1. Reproduce the error.
2. Capture the exact error message.
3. Identify when the error occurs.
4. Inspect relevant files.
5. Ask the AI to explain the root cause.
6. Approve the proposed fix.
7. Run the relevant tests.
8. Verify the original functionality.
9. Check for regressions.

### 9.3 Types of testing

| Test Type | Purpose |
| :--- | :--- |
| **Unit testing** | Tests individual functions |
| **Integration testing** | Tests how components work together |
| **API testing** | Tests backend endpoints |
| **End-to-end testing** | Tests complete user journeys |
| **Manual testing** | Checks actual user experience |

### 9.4 Testing prompt

```text
Review the current application and identify areas that need testing.

For the existing functionality:

1. Identify critical user journeys.
2. Identify missing automated tests.
3. Test important backend operations.
4. Test frontend interactions.
5. Check error handling.
6. Check authentication flows.
7. Identify potential regressions.

Run the available test suites.

Do not modify application functionality unless a defect is identified.

Provide a report showing:
- Tests performed.
- Tests passed.
- Tests failed.
- Issues discovered.
- Recommended fixes.
```

> **Deliverable:** A tested application with identified and resolved critical issues.

---

## 10. Phase 8: Security and Validation

Security should not be postponed until deployment. It must be considered throughout development.

### 10.1 Essential security checks

* Validate all incoming user data.
* Hash passwords using an appropriate password-hashing algorithm.
* Never store passwords as plain text.
* Protect authenticated routes.
* Enforce authorisation on the backend.
* Prevent users from accessing other users' records.
* Store secrets in environment variables.
* Avoid exposing sensitive information in API responses.
* Apply appropriate API rate limiting.
* Use HTTPS in production.
* Protect against SQL injection.
* Configure secure session and cookie settings.
* Review file upload functionality if the application supports uploads.
* Use appropriate CORS settings when applicable.

### 10.2 Security review prompt

```text
Perform a security review of the current application.

Inspect:

1. Authentication.
2. Authorisation.
3. Password handling.
4. Database queries.
5. Input validation.
6. API endpoints.
7. Environment variables.
8. Session management.
9. Rate limiting.
10. Sensitive information exposure.

Identify security weaknesses and explain their impact.

Prioritise findings by severity.

Do not automatically make risky architectural changes.

Propose a remediation plan and wait for approval before making significant changes.
```

> **Deliverable:** An application that has undergone a basic security review.

---

## 11. Phase 9: Deploy the Application

Your application should be deployed before the entire project is finished. Early deployment helps identify problems that might not appear in your local development environment.

### 11.1 Common deployment options

| Service | Common Purpose |
| :--- | :--- |
| **Vercel** | Next.js frontend and full-stack deployment |
| **Railway** | Backend services and databases |
| **Render** | Backend and web services |
| **VPS** | More control over infrastructure |
| **Managed PostgreSQL** | Production database |

Choose hosting based on your architecture, budget, regional availability, and operational requirements.

### 11.2 Pre-deployment checklist

- [ ] Application runs locally.
- [ ] Production build succeeds.
- [ ] Automated tests pass.
- [ ] Database is configured.
- [ ] Production environment variables are configured.
- [ ] No secrets are committed to Git.
- [ ] Authentication works.
- [ ] API endpoints work.
- [ ] Database migrations are ready.
- [ ] Error handling is implemented.
- [ ] Application works on mobile.
- [ ] Production URLs are configured.

### 11.3 Deployment prompt

```text
Prepare this application for production deployment.

First inspect the existing architecture and recommend an appropriate deployment strategy.

Then:

1. Run the production build.
2. Run relevant automated tests.
3. Identify deployment configuration requirements.
4. Identify required environment variables.
5. Verify database migration requirements.
6. Check frontend and backend production URLs.
7. Identify potential deployment risks.
8. Prepare deployment instructions.

Do not expose secrets.

Do not deploy until I approve the deployment plan.
```

### 11.4 Post-deployment checklist

After deploying:
- [ ] Homepage loads.
- [ ] Registration works.
- [ ] Login works.
- [ ] Logout works.
- [ ] Dashboard loads.
- [ ] Database operations work.
- [ ] Forms work.
- [ ] API requests succeed.
- [ ] No critical browser console errors.
- [ ] No unexpected server errors.
- [ ] Mobile layout works.
- [ ] Production environment variables are correct.

> **Deliverable:** A live application that has passed production smoke tests.

---

## 12. Working Effectively with AI Agents

These rules should guide every interaction with your coding agent.

### Rule 1: Small requests beat large requests

**Bad:**
```text
Finish the entire application.
```

**Good:**
```text
Implement the user registration feature.
```

Smaller requests are easier to review, test, and debug.

### Rule 2: Ask for a plan before implementation

For complex tasks, first ask:

```text
Analyse the requirement.

Explain:
- What needs to change.
- Which files are affected.
- How the implementation will work.
- What could go wrong.
- How we will test it.

Do not modify any files yet.
```

### Rule 3: Give the agent project context

At the beginning of a new session, make sure the agent understands:
* What the application does.
* Which technology stack is being used.
* What has already been implemented.
* Which features are currently being developed.
* Which architectural decisions must not change.

Maintain project documentation to avoid repeatedly explaining everything.

### Rule 4: Review code changes

You do not need to understand every line of code. However, you should understand:
* Which files were modified.
* What the changes accomplish.
* What dependencies were added.
* Whether the database changed.
* Whether existing functionality was affected.

### Rule 5: Test after every feature

Do not wait until the application is complete. Test every meaningful feature immediately after implementation.

### Rule 6: Keep documentation updated

Maintain documentation as the application evolves.

**Recommended documentation:**

```text
docs/
│
├── PROJECT_BRIEF.md
├── ARCHITECTURE.md
├── DATABASE_SCHEMA.md
├── API_DOCUMENTATION.md
├── DEVELOPMENT_PLAN.md
├── IMPLEMENTATION_STATUS.md
└── KNOWN_ISSUES.md
```

The documentation should reflect the actual application, not an outdated original plan.

### Rule 7: Use Git checkpoints

Commit working changes regularly.

**A practical sequence:**

```text
Initial project setup
    ↓
Authentication implemented
    ↓
Core backend implemented
    ↓
Core frontend implemented
    ↓
Frontend/backend integration
    ↓
Testing and bug fixes
    ↓
Production deployment
```

Use descriptive commit messages. Never let an AI agent make large, unreviewed changes without a way to recover a known-good version.

---

## 13. Reusable AI Prompt Library

These prompts can be reused throughout different projects.

### A. Project understanding
```text
Analyse the entire existing project.

Explain:
1. What the application does.
2. Which technologies it uses.
3. How the frontend is structured.
4. How the backend is structured.
5. How the database is connected.
6. How authentication works.
7. How the main features communicate.

Identify incomplete functionality and architectural concerns.

Do not modify any files.
```

### B. Feature planning
```text
I want to implement the following feature:

[FEATURE DESCRIPTION]

Analyse the existing application and explain how this feature should fit into the current architecture.

Identify:
- Required frontend changes.
- Required backend changes.
- Required database changes.
- API endpoints.
- Validation requirements.
- Security considerations.
- Testing requirements.

Do not write code yet.
```

### C. Feature implementation
```text
Implement the approved feature:

[FEATURE DESCRIPTION]

Follow the existing project architecture and coding conventions.

Requirements:
- Reuse existing components and utilities where appropriate.
- Avoid unnecessary dependencies.
- Validate inputs.
- Handle errors.
- Maintain security.
- Do not modify unrelated functionality.
- Add appropriate tests.

After implementation, run the relevant tests and explain all changes.
```

### D. Code review
```text
Review the recent code changes.

Look for:
- Logic errors.
- Security issues.
- Missing validation.
- Poor error handling.
- Duplicated code.
- Unnecessary complexity.
- Performance problems.
- Broken existing functionality.

Prioritise issues by severity.

Do not modify files yet. Explain the findings and proposed fixes.
```

### E. Refactoring
```text
Review the following code or feature:

[FILE OR FEATURE]

Identify opportunities to improve:
- Readability.
- Maintainability.
- Reusability.
- Performance.
- Separation of concerns.

Preserve existing behaviour.

Explain the proposed changes before implementation.

Run relevant tests after refactoring.
```

### F. Database changes
```text
I need to modify the database to support:

[REQUIREMENT]

Inspect the existing database schema.

Explain:
- Required table changes.
- New relationships.
- Required migrations.
- Data integrity considerations.
- Potential impact on existing functionality.

Propose a migration plan before implementing it.

Do not delete or overwrite existing production data.
```

### G. Fixing bugs
```text
Investigate this bug:

[ERROR OR DESCRIPTION]

Expected behaviour:
[EXPECTED RESULT]

Actual behaviour:
[ACTUAL RESULT]

Identify the root cause.

Explain why it happens.

Implement the smallest safe fix.

Run relevant tests and check for regressions.
```

### H. Updating documentation
```text
Review the current implementation and update the relevant project documentation.

Ensure documentation reflects:
- Current architecture.
- Implemented features.
- Database changes.
- API endpoints.
- Environment variables.
- Setup instructions.
- Known limitations.

Do not document functionality that has not actually been implemented.
```

---

## 14. Project Development Checklist

Use this checklist whenever starting a new full-stack application.

### Phase 1 — Planning
- [ ] Application idea clearly defined.
- [ ] Target users identified.
- [ ] Problem identified.
- [ ] Core features listed.
- [ ] MVP scope defined.
- [ ] Application brief written.

### Phase 2 — Architecture
- [ ] Technology stack selected.
- [ ] Frontend architecture approved.
- [ ] Backend architecture approved.
- [ ] Database schema reviewed.
- [ ] API endpoints defined.
- [ ] Authentication approach decided.
- [ ] Folder structure approved.

### Phase 3 — Setup
- [ ] Repository created.
- [ ] Project initialised.
- [ ] Dependencies installed.
- [ ] Database connection configured.
- [ ] Environment variables configured.
- [ ] README created.
- [ ] Application starts successfully.

### Phase 4 — Backend
- [ ] Database models implemented.
- [ ] API endpoints implemented.
- [ ] Validation implemented.
- [ ] Error handling implemented.
- [ ] Authentication implemented where required.
- [ ] Authorisation implemented where required.
- [ ] Backend tests passing.

### Phase 5 — Frontend
- [ ] Application layout implemented.
- [ ] Navigation implemented.
- [ ] Main pages implemented.
- [ ] Forms implemented.
- [ ] Loading states implemented.
- [ ] Error states implemented.
- [ ] Responsive layout implemented.

### Phase 6 — Integration
- [ ] Frontend connected to backend.
- [ ] API requests working.
- [ ] Database operations working.
- [ ] Authentication flow working.
- [ ] Main user journeys tested.
- [ ] No critical integration issues.

### Phase 7 — Quality Assurance
- [ ] Unit tests passing.
- [ ] Integration tests passing.
- [ ] End-to-end tests performed.
- [ ] Security review completed.
- [ ] Performance issues reviewed.
- [ ] Browser console checked.
- [ ] Critical bugs resolved.

### Phase 8 — Deployment
- [ ] Production build successful.
- [ ] Hosting configured.
- [ ] Production database configured.
- [ ] Environment variables configured.
- [ ] Domain configured if required.
- [ ] Application deployed.
- [ ] Production smoke tests passed.
- [ ] Backup and recovery considerations reviewed.

---

## 15. The Golden Rules

Keep these principles in mind throughout development.

1. **Plan before coding.** A clear brief prevents unnecessary rework.
2. **Architecture before implementation.** Understand how the pieces fit together.
3. **Build one feature at a time.** Avoid giant implementation requests.
4. **Ask before making significant changes.** Review plans before allowing architectural modifications.
5. **Test continuously.** Every feature should be tested before moving forward.
6. **Understand your own application.** Do not blindly accept generated code.
7. **Keep documentation updated.** Your AI agent needs accurate project context.
8. **Use Git regularly.** Always have a way to recover working code.
9. **Prioritise security.** Authentication, validation, and authorisation are not optional when required by the application.
10. **Deploy early.** Catch production problems before the project becomes complicated.
11. **Avoid unnecessary complexity.** Choose the simplest architecture that satisfies the requirements.
12. **Stay in control.** AI is responsible for assisting with implementation, not making every product and architectural decision.

---

## Final Development Philosophy

Building a full-stack application with AI should be treated as a structured engineering process. You do not need to write every line of code yourself, but you do need to understand what you are building and verify that it works.

The most reliable workflow is:

```text
1. DEFINE THE PROBLEM
2. WRITE THE APPLICATION BRIEF
3. DESIGN THE ARCHITECTURE
4. APPROVE THE DATABASE AND API DESIGN
5. SET UP THE PROJECT
6. BUILD THE BACKEND FEATURE BY FEATURE
7. BUILD THE FRONTEND PAGE BY PAGE
8. CONNECT FRONTEND AND BACKEND
9. TEST EVERY FEATURE
10. REVIEW SECURITY
11. DEPLOY EARLY
12. CONTINUE IMPROVING
```

> **Remember:** Don't ask AI to build your entire application. Direct it to build your application one verified feature at a time. That is how you maintain control, reduce errors, understand your codebase, and consistently turn ideas into working full-stack applications.
