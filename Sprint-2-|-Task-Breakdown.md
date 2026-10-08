# 📋 LaunchPadAI — Sprint 2 Actionable Master Tasklist (/100 Pts | 5% Grade)

> **Sprint Weight:** 5% of Course Grade (100 Points Total)[cite: 1]  
> **Evaluation Mode:** Evaluated directly from GitHub repository & live software demonstration in lab[cite: 1]  
> **Submission Format:** One-page Sprint 2 Summary Report + Fully maintained GitHub repo & logs[cite: 1]  
> **Team Feature Assignments:**  
> • **Feature 1:** Cheyma Abidi[cite: 1]  
> • **Feature 2:** Sudhansu Mohanty[cite: 1]  
> • **Feature 3:** Fatmagul Dedek & Othmane Balmouddane[cite: 1]  
> • **Feature 4 + CI & Governance:** Ahcene Chouyoukh[cite: 1]  

---

### 1. 🚀 Feature 1: User Profile and Resume Management (Core Dev - 25 pts total)
*Assigned Lead:* **Cheyma Abidi**[cite: 1]

- [ ] **[TASK-2.01]** Build Job Seeker Profile View & Edit form (full name, headline, bio, contact details, LinkedIn URL, dynamic skill chips)[cite: 1, 4].
- [ ] **[TASK-2.02]** Implement Supabase update mutations and Row Level Security (RLS) policies securing `public.profiles` (`auth.uid() = id`)[cite: 1, 4].
- [ ] **[TASK-2.03]** Build Resume Management UI: Display uploaded resume metadata, instant file preview/download trigger, and one-click "Replace Resume" dropzone modal[cite: 1].
- [ ] **[TASK-2.04]** Implement storage cleanup handler to automatically purge overwritten or replaced resume PDF files from Supabase Storage[cite: 1, 4].
- [ ] **[TEST-2.01]** File and complete 2 GitHub Acceptance Test issues for `US-01` (Account Registration & Role Enforcement)[cite: 1, 4].
- [ ] **[TEST-2.02]** File and complete 2 GitHub Acceptance Test issues for `US-02` (Login Session Persistence & Logout Token Purge)[cite: 1, 4].
- [ ] **[TEST-2.03]** File and complete 2 GitHub Acceptance Test issues for `US-03` (Profile Update Validation & RLS Isolation)[cite: 1, 4].
- [ ] **[TEST-2.04]** File and complete 2 GitHub Acceptance Test issues for `US-04` (Resume Upload File Constraints & Replacement)[cite: 1, 4].

---

### 2. 🔍 Feature 2: Job Search and Job Listing Interface (Core Dev - 25 pts total)
*Assigned Lead:* **Sudhansu Mohanty**[cite: 1]

- [ ] **[TASK-2.05]** Build Job Catalog Feed Component rendering active job listings with metadata chips (salary, employment type, location, posted date)[cite: 1, 4].
- [ ] **[TASK-2.06]** Build Multi-Filter Toolbar UI: Keyword text search, location dropdown, category selector, and workplace mode toggle (Remote, Hybrid, On-site)[cite: 1, 4].
- [ ] **[TASK-2.07]** Implement dynamic Supabase PostgreSQL query filters with PostgreSQL text search index and client debouncing[cite: 1, 4].
- [ ] **[TASK-2.08]** Build Detailed Job Description view/modal displaying full responsibilities, requirements, company overview, and closing deadline countdown[cite: 1, 4].
- [ ] **[TEST-2.05]** File and complete 2 GitHub Acceptance Test issues for `US-05` (Recruiter Job Posting Creation & Field Validation)[cite: 1, 4].
- [ ] **[TEST-2.06]** File and complete 2 GitHub Acceptance Test issues for `US-06` (Recruiter Job Management Status Toggle Open/Closed)[cite: 1, 4].
- [ ] **[TEST-2.07]** File and complete 2 GitHub Acceptance Test issues for `US-07` (Job Search Keyword Debouncing & Multi-Filter Chaining)[cite: 1, 4].

---

### 3. 📥 Feature 3: Job Application Submission and Tracking (Core Dev - 25 pts total)
*Assigned Leads:* **Fatmagul Dedek & Othmane Balmouddane**[cite: 1]

#### 👤 Fatmagul Dedek (Application Modals & Original Feature UI)
- [ ] **[TASK-2.09]** Build Application Submission Modal: Active resume selector dropdown, cover note text area, and confirmation dialog[cite: 1, 4].
- [ ] **[TASK-2.10]** Implement Submission Confirmation Banner & Toast system confirming application submission and routing to the tracker[cite: 1].
- [ ] **[TASK-2.11]** Advance Team Original Feature: Tinder-style Swipe Discovery Deck (`US-11`) layout, gesture bindings, and save/dismiss cache[cite: 1, 4].
- [ ] **[TEST-2.08]** File and complete 2 GitHub Acceptance Test issues for `US-08` (Application Submission Confirmation & Resume Attachment)[cite: 1, 4].
- [ ] **[TEST-2.09]** File and complete 2 GitHub Acceptance Test issues for `US-11` (Swipe Discovery Deck Interactions & Exclusion Caching)[cite: 1, 4].
- [ ] **[TEST-2.10]** File and complete 2 GitHub Acceptance Test issues for `US-12` (ATS Scorer Baseline Structure)[cite: 1, 4].

#### 👤 Othmane Balmouddane (Application Schema, Duplicate Prevention & Tracking Dashboard)
- [ ] **[TASK-2.12]** Execute Supabase SQL migration creating `public.applications` table with composite unique key on `(job_id, seeker_id)` and status enum (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`)[cite: 1, 4].
- [ ] **[TASK-2.13]** Build Seeker Application Tracker Dashboard: Query joining `applications` and `jobs`, displaying role, company, submission timestamp, and current stage pill[cite: 1, 4].
- [ ] **[TASK-2.14]** Implement tabbed status filter on Seeker Application Tracker (`All`, `Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`)[cite: 1, 4].
- [ ] **[TEST-2.11]** File and complete 2 GitHub Acceptance Test issues for `US-09` (Seeker Tracking Dashboard Stage Lifecycle)[cite: 1, 4].
- [ ] **[TEST-2.12]** File and complete 2 GitHub Acceptance Test issues for Duplicate Application Prevention Constraints[cite: 1, 4].

---

### 4. 📊 Feature 4: Recruiter Dashboard & Postings Kickoff (Core Dev - 25 pts total)
*Assigned Lead:* **Ahcene Chouyoukh**[cite: 1]

- [ ] **[TASK-2.15]** Build Recruiter Dashboard Kickoff View: Table listing all postings authored by the recruiter with applicant counts[cite: 1, 4].
- [ ] **[TASK-2.16]** Build Recruiter Applicant Review Modal: Display candidate list per posting, resume viewing action via signed URL, and initial status badges[cite: 1, 4].
- [ ] **[TASK-2.17]** Implement Saved Jobs / Favorites Drawer UI (`US-15`) allowing job seekers to bookmark jobs and apply later[cite: 1, 4].
- [ ] **[TEST-2.13]** File and complete 2 GitHub Acceptance Test issues for `US-10` (Recruiter Candidate Pipeline Dashboard)[cite: 1, 4].
- [ ] **[TEST-2.14]** File and complete 2 GitHub Acceptance Test issues for `US-13` (External Aggregation Framework)[cite: 1, 4].
- [ ] **[TEST-2.15]** File and complete 2 GitHub Acceptance Test issues for `US-15` (Saved Jobs Drawer & Bookmark Persistence)[cite: 1, 4].

---

### 5. ⚙️ Continuous Integration (CI) Pipeline (10 pts)
*Assigned Lead:* **Ahcene Chouyoukh** (Assisted by Sudhansu Mohanty)[cite: 1]

- [ ] **[CI-2.01]** Create `.github/workflows/ci.yml` pipeline triggering on all Pull Requests targeting `main` and pushes to `main`[cite: 1, 4].
- [ ] **[CI-2.02]** Add automated Linting step (`npm run lint` / ESLint) into the CI pipeline[cite: 1, 4].
- [ ] **[CI-2.03]** Add automated TypeScript compilation check (`npx tsc --noEmit`) to verify zero type mismatches[cite: 1, 4].
- [ ] **[CI-2.04]** Add automated test execution step (`npm test`) running frontend component and unit test suites[cite: 1, 2].
- [ ] **[CI-2.05]** Configure repository branch protection rules on `main` to enforce passing CI checks before pull requests can be merged[cite: 1, 4].

---

### 6. 📅 Sprint Planning & Agile Backlog Management (30 pts: Planning 15 pts + Task Breakdown 15 pts)
*Assigned Leads:* **Cheyma Abidi & Sudhansu Mohanty** (Whole Team Review)[cite: 1]

- [ ] Create GitHub Milestone: `Sprint 2` with exact deadline set[cite: 1].
- [ ] Transition active user stories from `Backlog` to `Sprint 2` milestone on GitHub Project Board[cite: 1, 4].
- [ ] Ensure every user story is decomposed into granular, trackable child task issues assigned to individual members[cite: 1, 4].
- [ ] Ensure **every user story from Sprint 1 and Sprint 2** has **at least 2 acceptance test GitHub issues** created, labeled (`acceptance-test`), and linked directly to parent stories[cite: 1].
- [ ] Update team capacity, effort estimates (story points), and Definition of Done (DoD) in `docs/` or README[cite: 1, 4].
- [ ] Maintain GitHub Project Board (Todo, In Progress, Done) reflecting live sprint progress daily[cite: 1, 4].

---

### 7. 🤖 AI Usage Logs & Validation Evidence (5 pts)
*Assigned Lead:* **All Individual Members**[cite: 1]

- [ ] **Cheyma Abidi:** Commit `AI_Log/Cheyma_Abidi/Sprint2_AILog.pdf` documenting all Sprint 2 prompts, outputs, validations, decisions, and reflections using the mandatory 8-field format[cite: 1].
- [ ] **Sudhansu Mohanty:** Commit `AI_Log/Sudhansu_Mohanty/Sprint2_AILog.pdf` documenting all Sprint 2 prompts, outputs, validations, decisions, and reflections using the mandatory 8-field format[cite: 1].
- [ ] **Othmane Balmouddane:** Commit `AI_Log/Othmane_Balmouddane/Sprint2_AILog.pdf` documenting all Sprint 2 prompts, outputs, validations, decisions, and reflections using the mandatory 8-field format[cite: 1].
- [ ] **Fatmagul Dedek:** Commit `AI_Log/Fatmagul_Dedek/Sprint2_AILog.pdf` documenting all Sprint 2 prompts, outputs, validations, decisions, and reflections using the mandatory 8-field format[cite: 1].
- [ ] **Ahcene Chouyoukh:** Commit `AI_Log/Ahcene_Chouyoukh/Sprint2_AILog.pdf` documenting all Sprint 2 prompts, outputs, validations, decisions, and reflections using the mandatory 8-field format[cite: 1].

---

### 8. ⏱️ Detailed Individual Contribution Logs (5 pts)
*Assigned Lead:* **All Individual Members**[cite: 1]

- [ ] **Cheyma Abidi:** Commit `AI_Log/Cheyma_Abidi/Sprint2_ContributionLog.md` logging hours spent per date, with direct URLs to commits, PRs, and issues[cite: 1].
- [ ] **Sudhansu Mohanty:** Commit `AI_Log/Sudhansu_Mohanty/Sprint2_ContributionLog.md` logging hours spent per date, with direct URLs to commits, PRs, and issues[cite: 1].
- [ ] **Othmane Balmouddane:** Commit `AI_Log/Othmane_Balmouddane/Sprint2_ContributionLog.md` logging hours spent per date, with direct URLs to commits, PRs, and issues[cite: 1].
- [ ] **Fatmagul Dedek:** Commit `AI_Log/Fatmagul_Dedek/Sprint2_ContributionLog.md` logging hours spent per date, with direct URLs to commits, PRs, and issues[cite: 1].
- [ ] **Ahcene Chouyoukh:** Commit `AI_Log/Ahcene_Chouyoukh/Sprint2_ContributionLog.md` logging hours spent per date, with direct URLs to commits, PRs, and issues[cite: 1].

---

### 9. 📝 Meeting Minutes & Governance (10 pts: Minutes 5 pts + Project Mgmt 10 pts)
*Assigned Leads:* **Fatmagul Dedek & Ahcene Chouyoukh**[cite: 1]

- [ ] Conduct and document Team Meeting 2.1 (Sprint 2 Planning & Feature Allocation)[cite: 1, 4].
- [ ] Conduct and document Team Meeting 2.2 (Mid-Sprint Progress Check & CI/CD Review)[cite: 1].
- [ ] Conduct and document Team Meeting 2.3 (Sprint 2 Review & Acceptance Test Verification)[cite: 1].
- [ ] Commit all minutes markdown files under `meeting_minutes/` recording attendance, agendas, discussions, decisions, and action items[cite: 1, 4].
- [ ] Ensure 100% of code merged to `main` passes through peer-reviewed Pull Requests with closing keywords (e.g., `Closes #XX`) and at least 1 peer approval[cite: 1, 4].

---

### 10. 📄 One-Page Sprint 2 Summary Report & Lab Demo (Evaluation Deliverable)
*Assigned Lead:* **Ahcene Chouyoukh** (Reviewed by all members)[cite: 1]

- [ ] Author the official **One-Page Sprint 2 Summary Report** covering:
  - **Sprint Objectives:** Goals and target outcomes for Sprint 2[cite: 1].
  - **Features and Functionality Implemented:** Overview of completed features (Features 1–3 + Feature 4 start)[cite: 1].
  - **Team Innovation & Original Features:** Highlight Swipe Discovery Deck (`US-11`) and Saved Jobs (`US-15`)[cite: 1, 4].
  - **Challenges and Resolutions:** Technical hurdles encountered (e.g., Supabase RLS, CI pipeline checks) and how they were resolved[cite: 1].
  - **Team Contributions:** High-level summary of each member's contributions[cite: 1].
  - **Repository Reference:** Accessible link to remote GitHub repository[cite: 1].
- [ ] Submit the one-page report according to course guidelines[cite: 1].
- [ ] Prepare development environment and rehearse the live software demo for the TA lab evaluation session[cite: 1, 4].