# 📋 LaunchPadAI — Sprint 3 Actionable Master Tasklist (/100 Pts | 5% Grade)

> **Sprint Weight:** 5% of Course Grade (100 Points Total)  
> **Evaluation Mode:** Evaluated directly from GitHub repository & live software demonstration in lab  
> **Submission Format:** One-page Sprint 3 Summary Report + Fully maintained GitHub repo & logs  
> **Grading Scheme:** Core Feature Development 20 · Acceptance Tests 20 · Unit Testing 20 · CI Pipeline 10 · Project Management & GitHub Usage 10 · Individual Contribution 10 · Meeting Minutes 5 · Contribution Logs 5  
> **Team Feature Assignments:**  
> • **Feature 1:** Ahcene Chouyoukh (Posting Management) & Cheyma Abidi (Applications Received & Status Updates)  
> • **Feature 2:** Othmane Balmouddane  
> • **Feature 3:** Sudhansu Mohanty  
> • **Feature 4 (AI):** Fatmagul Dedek  
> • **CI & Report:** Ahcene Chouyoukh (CI assisted by Sudhansu Mohanty)  

---

### 1. 📊 Feature 1: Recruiter Dashboard and Posting Management (Core Dev + Acceptance & Unit Tests)
*Assigned Leads:* **Ahcene Chouyoukh & Cheyma Abidi**

#### 👤 Ahcene Chouyoukh (Posting Management: Create, Edit, Archive)
- [ ] **[TASK-3.01]** Execute Supabase SQL migration (committed under `supabase/migrations/`) adding `archived_at TIMESTAMPTZ` to `public.jobs`: archived postings are hidden from the public job catalog but stay readable by their owner and by seekers who already applied (the tracker join `applications` → `jobs` must keep working), and the `applications` INSERT policy rejects new applications to closed or archived postings.
- [ ] **[TASK-3.02]** Build Archive / Restore actions and `Active`, `Closed`, `Archived` tabs (with counts) on the Recruiter Dashboard (`/recruiter`); archived postings keep their applicant history.
- [ ] **[TASK-3.03]** Refine the posting create / edit form: inline per-field validation, application deadline cannot be in the past, and confirmation dialogs before closing or archiving a posting.
- [ ] **[TEST-3.01]** File and complete 2 GitHub Acceptance Test issues for `US-16` (Recruiter Posting Archive & Restore).
- [ ] **[UNIT-3.01]** Write unit tests for posting form validation (required fields, past deadline) and for posting visibility rules (`open`, `closed`, `archived`) in the catalog and the seeker tracker.

#### 👤 Cheyma Abidi (Applications Received, Filters & Status Updates)
- [ ] **[TASK-3.04]** Execute Supabase SQL migration adding an `UPDATE` policy on `public.applications` so a recruiter can change only applications to jobs they posted (`jobs.posted_by = auth.uid()`), restricted to the `status` column with a column-level grant (`GRANT UPDATE (status)`); seekers must not be able to change status (resolves the Sprint 3 note in `supabase/applications/application.sql`).
- [ ] **[TASK-3.05]** Extend the Recruiter Applicant Review panel so each posting shows the applications received (candidate summary, resume access via signed URL, current status badge) with per-status counts, plus dashboard summary cards (`Active postings`, `Total applicants`, `Awaiting review` = `Applied`).
- [ ] **[TASK-3.06]** Implement applicant filters using server-side Supabase query filters: status (`All`, `Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`), date range (applied from / to), and sort by newest / oldest.
- [ ] **[TASK-3.07]** Wire the status update dropdown (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`) to the database mutation with optimistic UI, rollback on failure, and success / error toasts; agree the allowed status transitions at Meeting 3.1 and keep them in `lib/applicationStatus.ts`.
- [ ] **[TEST-3.02]** File and complete 2 GitHub Acceptance Test issues for `US-10` (Recruiter Candidate Status Transitions & Update Policy Enforcement).
- [ ] **[TEST-3.03]** File and complete 2 GitHub Acceptance Test issues for `US-17` (Recruiter Applicant Filtering by Status & Date).
- [ ] **[UNIT-3.02]** Write unit tests for applicant filter logic (status, date-range boundaries, combined filters, empty result, sort order) and for the allowed status transition rules.

---

### 2. 📈 Feature 2: Application Analytics and History Dashboard (Core Dev + Acceptance & Unit Tests)
*Assigned Lead:* **Othmane Balmouddane**

- [ ] **[TASK-3.08]** Execute Supabase SQL migration creating `public.application_status_history` (`application_id`, `from_status`, `to_status`, `changed_at`), populated by a trigger on `public.applications` (on insert and on status change); RLS lets a seeker read only the history of their own applications.
- [ ] **[TASK-3.09]** Build the analytics data layer (`lib/analytics.ts`) as pure, testable functions: counts per status, applications per week / month, interview rate, offer rate, and average days to first status change (all safe against division by zero).
- [ ] **[TASK-3.10]** Build the Application History view on a new `/dashboard/analytics` route: every application with company, role, submission date, and current stage pill, with an expandable status timeline from `application_status_history` and a date-range filter.
- [ ] **[TASK-3.11]** Build the Status Breakdown chart (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`) with a "Pending" summary counting `Applied` + `Under Review`.
- [ ] **[TASK-3.12]** Build Job-Search Activity Metrics: an applications-submitted-over-time chart (weekly by default, monthly toggle) and KPI cards (total applications, interview rate, offer rate, average days to first update).
- [ ] **[TASK-3.13]** Add navigation entry points (Navbar link and a link from `/dashboard/applications`) and implement loading, empty, and error states with a responsive layout.
- [ ] **[TEST-3.04]** File and complete 2 GitHub Acceptance Test issues for `US-18` (Seeker Application History & Status Breakdown).
- [ ] **[TEST-3.05]** File and complete 2 GitHub Acceptance Test issues for `US-19` (Seeker Job-Search Activity Metrics Over Time).
- [ ] **[UNIT-3.03]** Write unit tests for the analytics data layer (zero applications, single application, all five statuses, week / month bucketing across month boundaries, rate calculations).
- [ ] **[UNIT-3.04]** Write component unit tests for the history view and charts (loading, empty, and populated states; status timeline expansion).

---

### 3. 🔔 Feature 3: Notifications and Reminders (Core Dev + Acceptance & Unit Tests)
*Assigned Lead:* **Sudhansu Mohanty**

- [ ] **[TASK-3.14]** Execute Supabase SQL migration creating `public.notifications` (`user_id`, `type` as enum `notification_type`: `status_update`, `interview_invitation`, `new_application`; `job_id`, `application_id`, `message`, `read_at`, `created_at`) with RLS: users can read and mark as read only their own rows, and clients cannot insert.
- [ ] **[TASK-3.15]** Implement `SECURITY DEFINER` database triggers on `public.applications`: a new application creates a `new_application` notification for the job's recruiter (`jobs.posted_by`); a status change creates a `status_update` notification for the seeker, or an `interview_invitation` when the new status is `Interview` (depends on `TASK-3.04`).
- [ ] **[TASK-3.16]** Implement deadline reminders (`US-14`): a query plus a pure helper in `lib/notifications.ts` selecting saved jobs the seeker has not applied to whose current `deadline` (read from `jobs`, not the saved snapshot) falls within the next 48 hours; external listings without a deadline are skipped, and reminders disappear once the seeker applies or the deadline passes.
- [ ] **[TASK-3.17]** Build the Navbar notification bell (both roles) with an unread counter badge and a popover listing stored notifications and deadline reminders (icon per type, message, relative time, deep link to the application, job, or applicant list), with "Mark as read", "Mark all as read", and an empty state.
- [ ] **[TASK-3.18]** Add `public.notifications` to the `supabase_realtime` publication and subscribe to the user's rows so the badge and list update without a page refresh (re-fetch on window focus as a fallback).
- [ ] **[TEST-3.06]** File and complete 2 GitHub Acceptance Test issues for `US-14` (Deadline Reminder Notifications Within 48 Hours).
- [ ] **[TEST-3.07]** File and complete 2 GitHub Acceptance Test issues for `US-20` (Seeker Application Update & Interview Invitation Notifications).
- [ ] **[TEST-3.08]** File and complete 2 GitHub Acceptance Test issues for `US-21` (Recruiter New Application Notifications).
- [ ] **[UNIT-3.05]** Write unit tests for the deadline reminder helper (exactly 48 hours, just over 48 hours, already past, no deadline, already applied).
- [ ] **[UNIT-3.06]** Write unit tests for notification mapping (type → icon, message, link), unread counting, and mark-as-read state updates, plus bell / popover component tests.

---

### 4. ✨ Feature 4: AI-Powered Resume Feedback (Start in Sprint 3, Complete in Sprint 4)
*Assigned Lead:* **Fatmagul Dedek**

- [ ] **[TASK-3.19]** Create the Supabase Edge Function `analyze-resume` (Deno, same pattern as `supabase/functions/search-jobs`): verify the caller's JWT, download the caller's own PDF from the private `resumes` bucket, extract its text, call the LLM API with the ATS system prompt, and return validated JSON. Next.js API routes are not available because the site is a static export (`output: "export"`), so the LLM API key lives only in Edge Function secrets, never in `NEXT_PUBLIC_*` variables.
- [ ] **[TASK-3.20]** Design the ATS prompt and strict JSON response contract (composite score 0–100, per-metric scores, categorized feedback with concrete wording suggestions); treat resume text as untrusted input (prompt-injection guard), cap input length, and handle empty text from scanned / image-only PDFs.
- [ ] **[TASK-3.21]** Reconcile the two existing score models (`ScoreResult` in `ScoreCard.tsx` and `ScoreData` in `ScoreContext.tsx`, both using six categories: Skills, Experience, Projects, Education, Impact, Formatting) with the `US-12` acceptance criteria (composite 0–100 plus Structure, Keywords, Clarity, Impact): decide at Meeting 3.1 which metric set ships, align the types or the story criteria, and remove the mock data from `ScoreContext.tsx`.
- [ ] **[TASK-3.22]** Build the `lib/resumeFeedback.ts` service (invoke the Edge Function, loading / timeout / error mapping) and replace the "Analysis coming soon" placeholder on `/score` with a stored-resume selector (`listResumes`), an "Analyze" action, and loading / error states.
- [ ] **[TASK-3.23]** Build the results UI by extending the existing `ScoreCard`: composite score meter, per-metric gauges, and categorized bullet-point feedback with concrete wording suggestions.
- [ ] **[TASK-3.24]** Validate the LLM output on a varied set of sample resumes (strong, weak, multi-page, scanned / image-only) and record the prompts, generated outputs, modifications, validation steps, and final decisions in your AI log as required evidence of AI usage.
- [ ] **[TASK-3.25]** Write the Sprint 4 completion plan for this feature in `docs/` (remaining scope, known limitations, and open questions) so the feature can be finished next sprint.
- [ ] **[TEST-3.09]** File and complete 2 GitHub Acceptance Test issues for `US-12` (ATS Score & Metric Generation; Feedback Display & Failure Handling).
- [ ] **[UNIT-3.07]** Write `deno test` unit tests for the Edge Function logic: prompt builder, response validator (score range, missing fields, invalid JSON), and empty-text handling.
- [ ] **[UNIT-3.08]** Write unit tests for the `lib/resumeFeedback.ts` service (success, timeout, error mapping) and for the results UI at score boundaries (0 and 100).

---

### 5. ⚙️ Continuous Integration (CI) Pipeline (10 pts)
*Assigned Lead:* **Ahcene Chouyoukh** (Assisted by Sudhansu Mohanty)

- [ ] **[CI-3.01]** Maintain `.github/workflows/ci.yml` so it stays green on all Pull Requests targeting `main` and pushes to `main`; fix any failing lint, type-check, or test step before merging Sprint 3 work.
- [ ] **[CI-3.02]** Extend the Vitest setup (jsdom environment and `@testing-library/react`) so the Sprint 3 component unit tests run under `npm test`.
- [ ] **[CI-3.03]** Add a `deno test` step to the workflow for the Supabase Edge Function unit tests (`supabase/functions/analyze-resume`).
- [ ] **[CI-3.04]** Add a coverage step (`vitest run --coverage`) and print the coverage summary in the CI log to show Sprint 3 code is covered by unit tests.
- [ ] **[CI-3.05]** Add an `npm run build` step (passing the `NEXT_PUBLIC_SUPABASE_*` secrets as in `deploy.yml`) so static-export failures are caught on Pull Requests before they reach `main`.
- [ ] **[CI-3.06]** Confirm branch protection on `main` still requires the `checks` job of the `CI` workflow to pass (including the new steps) and at least 1 peer approval before merging.

---

### 6. 📅 Sprint Planning, Agile Backlog & GitHub Usage (10 pts)
*Assigned Leads:* **Cheyma Abidi & Sudhansu Mohanty** (Whole Team Review)

- [ ] Create GitHub Milestone: `Sprint 3` with exact deadline set.
- [ ] Create the new Sprint 3 user stories `US-16` to `US-21` as GitHub Issues (labels `user-story` and provenance label, acceptance criteria, child tasks) and add them to the product backlog document `AI_Log/userstories.md` (see the appendix below for the story list).
- [ ] Transition active user stories (`US-10`, `US-12`, `US-14`, `US-16` to `US-21`) from `Backlog` to the `Sprint 3` milestone on the GitHub Project Board.
- [ ] Review the Sprint 2 task list and move any unfinished items to the `Sprint 3` milestone.
- [ ] Ensure every Sprint 3 user story is decomposed into granular, trackable child task issues assigned to individual members.
- [ ] Ensure **every Sprint 3 user story** has **at least 1 acceptance test GitHub issue** (course minimum; the team files 2 per story, as in Sprint 2), labeled (`acceptance-test`) and linked directly to its parent story.
- [ ] Run an integration and regression pass over the Sprint 1–2 features (registration / login, profile and resume, job search, apply, application tracker, saved jobs) and log any defects as issues.
- [ ] Update team capacity, effort estimates (story points), and Definition of Done (DoD) in `docs/` or README for Sprint 3.
- [ ] Maintain the GitHub Project Board (Todo, In Progress, Done), backlog, sprint plan, and task assignments so they reflect live sprint progress daily.
- [ ] Ensure 100% of code merged to `main` passes through peer-reviewed Pull Requests with closing keywords (e.g., `Closes #XX`) and at least 1 peer approval.

---

### 7. 🤖 AI Usage Logs & Validation Evidence (Required Deliverable — not a separate grading category)
*Assigned Lead:* **All Individual Members**

- [ ] **Cheyma Abidi:** Commit `AI_Log/cheyma_abidi/Sprint3_AILog.pdf` documenting all Sprint 3 prompts, generated outputs, modifications, validation steps, and final decisions, in the same format as Sprint 2.
- [ ] **Sudhansu Mohanty:** Commit `AI_Log/sudhansu_mohanty/Sprint3_AILog.pdf` documenting all Sprint 3 prompts, generated outputs, modifications, validation steps, and final decisions, in the same format as Sprint 2.
- [ ] **Othmane Balmouddane:** Commit `AI_Log/othmane_balmouddane/Sprint3_AILog.pdf` documenting all Sprint 3 prompts, generated outputs, modifications, validation steps, and final decisions, in the same format as Sprint 2.
- [ ] **Fatmagul Dedek:** Commit `AI_Log/fatmagul_dedek/Sprint3_AILog.pdf` documenting all Sprint 3 prompts, generated outputs, modifications, validation steps, and final decisions, in the same format as Sprint 2.
- [ ] **Ahcene Chouyoukh:** Commit `AI_Log/ahcene_chouyoukh/Sprint3_AILog.pdf` documenting all Sprint 3 prompts, generated outputs, modifications, validation steps, and final decisions, in the same format as Sprint 2.
- [ ] Members who did not use AI in Sprint 3 must still commit a PDF stating so (team rule from Meeting 2.2).

---

### 8. ⏱️ Detailed Individual Contribution Logs (5 pts)
*Assigned Lead:* **All Individual Members**

- [ ] **Cheyma Abidi:** Commit `sprints-details/sprint-3/contributions/Sprint3_Contributions_Cheyma_Abidi.pdf` logging hours spent per date, with direct URLs to commits, PRs, and issues.
- [ ] **Sudhansu Mohanty:** Commit `sprints-details/sprint-3/contributions/Sprint3_Contributions_Sudhansu_Mohanty.pdf` logging hours spent per date, with direct URLs to commits, PRs, and issues.
- [ ] **Othmane Balmouddane:** Commit `sprints-details/sprint-3/contributions/Sprint3_Contributions_Othmane_Balmouddane.pdf` logging hours spent per date, with direct URLs to commits, PRs, and issues.
- [ ] **Fatmagul Dedek:** Commit `sprints-details/sprint-3/contributions/Sprint3_Contributions_Fatmagul_Dedek.pdf` logging hours spent per date, with direct URLs to commits, PRs, and issues.
- [ ] **Ahcene Chouyoukh:** Commit `sprints-details/sprint-3/contributions/Sprint3_Contributions_Ahcene_Chouyoukh.pdf` logging hours spent per date, with direct URLs to commits, PRs, and issues.

---

### 9. 📝 Meeting Minutes (5 pts)
*Assigned Leads:* **Fatmagul Dedek & Ahcene Chouyoukh**

- [ ] Conduct and document Team Meeting 3.1 (Sprint 3 Planning & Feature Allocation): confirm the AI feature choice and the metric set (`TASK-3.21`), and agree the allowed status transitions (`TASK-3.07`).
- [ ] Conduct and document Team Meeting 3.2 (Mid-Sprint Progress Check & CI/CD Review).
- [ ] Conduct and document Team Meeting 3.3 (Sprint 3 Review & Acceptance Test Verification).
- [ ] Commit all Sprint 3 minutes as markdown files to the repository under `meeting_minutes/` (recording attendance, agendas, discussions, decisions, and action items) and mirror them on the wiki `Meeting-Minutes` page.
- [ ] Ensure every member takes minutes at each meeting, then compile one consolidated report at the end of the sprint (team rule from Meeting 2.2).

---

### 10. 🧑‍💻 Individual Contribution & Lab Evaluation Readiness (10 pts)
*Assigned Lead:* **All Individual Members**

- [ ] **Cheyma Abidi:** Be ready to demo applicant filters and status updates (Feature 1), and to explain the `UPDATE` policy and column-level grant and the AI-assisted decisions behind them.
- [ ] **Sudhansu Mohanty:** Be ready to demo notifications and deadline reminders (Feature 3), and to explain the triggers, Realtime subscription, and the AI-assisted decisions behind them.
- [ ] **Othmane Balmouddane:** Be ready to demo the analytics and history dashboard (Feature 2), and to explain the status-history trigger, the data layer, and the AI-assisted decisions behind them.
- [ ] **Fatmagul Dedek:** Be ready to demo the AI resume feedback flow (Feature 4), and to explain the Edge Function, prompt design, output validation, and the AI-assisted decisions behind them.
- [ ] **Ahcene Chouyoukh:** Be ready to demo posting archive / restore (Feature 1) and the CI pipeline, and to explain the archive migration, visibility rules, and the AI-assisted decisions behind them.
- [ ] **All members:** Make sure your commits, PRs, and issues are visible in GitHub Insights and linked to your tasks, and be ready to present evidence of AI usage (prompts, outputs, modifications, validation steps, final decisions).

---

### 11. 📄 One-Page Sprint 3 Summary Report & Lab Demo (Evaluation Deliverable)
*Assigned Lead:* **Ahcene Chouyoukh** (Reviewed by all members)

- [ ] Author the official **One-Page Sprint 3 Summary Report** (concise; do not duplicate detail already in the GitHub repository) covering:
  - **Sprint Objectives:** Goals and planned outcomes for Sprint 3 (complete the core functionality, strengthen quality through testing, start the Generative AI requirement).
  - **Features and Functionality Implemented:** Overview of completed features (Features 1–3 + Feature 4 started).
  - **Team Innovation and Original Features:** Highlight the AI-Powered Resume Feedback (`US-12`), deadline reminders (`US-14`), and other team-original features (e.g., `US-13`, `US-15`).
  - **Challenges and Resolutions:** Technical hurdles encountered (e.g., recruiter `UPDATE` policy and column-level grants, Edge Function secrets with a static-export frontend, notification triggers, CI test setup) and how they were resolved.
  - **Team Contributions:** High-level summary of each member's contributions.
  - **Repository Reference:** Accessible link to remote GitHub repository.
- [ ] Submit the one-page report according to course guidelines.
- [ ] Prepare development environment and rehearse the live demo of all Sprint 3 functionality for the TA lab evaluation session, with the repository (source code, issues, project board, minutes, tests, AI usage logs, CI/CD configuration) up to date beforehand.

---

### 📚 Appendix: Sprint 3 User Stories

| ID | User Story | Feature | Backlog Status |
| :--- | :--- | :--- | :--- |
| `US-10` | As a recruiter, I want to review incoming candidate applications and transition their progress stages, so that our hiring pipeline reflects current evaluations. | 1 | Existing (`Sprint 3` milestone) |
| `US-16` | As a recruiter, I want to archive and restore job postings, so that my dashboard stays organized without losing applicant history. | 1 | New |
| `US-17` | As a recruiter, I want to filter the applications for a posting by status and date, so that I can quickly find the candidates that need action. | 1 | New |
| `US-18` | As a job seeker, I want to see my full application history with a breakdown of statuses, so that I understand where each application stands. | 2 | New |
| `US-19` | As a job seeker, I want job-search activity metrics such as applications submitted over time, so that I can monitor my search progress. | 2 | New |
| `US-14` | As a job seeker, I want to receive notification alerts for approaching application closing dates, so that I submit my applications before deadlines expire. | 3 | Existing (`Sprint 3` / `Sprint 4` milestone) |
| `US-20` | As a job seeker, I want in-app notifications when my application status changes or I am invited to an interview, so that I can react quickly. | 3 | New |
| `US-21` | As a recruiter, I want in-app notifications when candidates apply to my postings, so that I can review them promptly. | 3 | New |
| `US-12` | As a job seeker, I want to scan my uploaded resume against an ATS evaluation model, so that I can receive a score and actionable recommendations to improve it. | 4 | Existing (`Sprint 3` milestone) |