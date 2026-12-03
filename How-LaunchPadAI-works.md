**Goal:** show how LaunchPadAI works and that each of us understands the whole project.
Speaker assignments are a proposal. Confirm them as a team.
 
## Run of show (about 18 min)
 
| # | Segment | Speaker | Backup | Min |
|---|---------|---------|--------|-----|
| 1 | Intro, team, repo structure | Sudhansu | Cheyma | 2 |
| 2 | Architecture | Fatmagul | Sudhansu | 3 |
| 3 | Project board, issues, 2 user stories | Cheyma | Ahcene | 4 |
| 4 | Live app walkthrough | Sudhansu + Fatmagul | Othmane | 4 |
| 5 | CI pipeline and SonarQube | Ahcene + Othmane | Sudhansu | 2 |
| 6 | Testing: break and fix | Othmane | Ahcene | 2 |
| 7 | Who did what, pair programming, questions | Everyone | | 1+ |
 
## 1. Intro and repo structure
- Problem and solution (from the README).
- `frontend/` Next.js app, `backend/` FastAPI resume service, `supabase/` migrations and edge functions
- `.github/workflows/` CI and deploy, `sprints-details/` plans and contributions, `meeting-minutes`, `AI_Log/`
- Wiki: meeting minutes, task breakdowns, team process, user story template
 
## 2. Architecture
 
```mermaid
flowchart LR
  U[Job seeker / Recruiter] --> F[Next.js static site<br/>GitHub Pages]
  F --> A[Supabase Auth]
  F --> D[(Supabase Postgres + RLS<br/>triggers, Realtime)]
  F --> S[Supabase Storage<br/>resumes]
  F --> E[Edge functions<br/>search-jobs, network-contacts]
  E --> X[External search APIs]
  E --> D
  F --> P[FastAPI backend<br/>/resume/extract, pdfplumber]
  P --> G[Groq LLM API]
```
 
Be ready to explain:
- Why a static export means secrets live in edge functions or the backend
- What Row Level Security stops a seeker or recruiter from doing
- How a status change becomes a notification (database trigger, then Realtime)
- Resume scoring uses an LLM. Check how job matches are scored before calling it "AI": the commit says keyword based.
 
## 3. Issues and 2 user stories
For each story show: story, acceptance criteria, sub-issues, milestone, PR, tests.
 
- **US 4.04, Recruiter filter and sort applicants (Ahcene):** issue #153, acceptance tests #154, PR #155, `applicantFilters.ts` and its tests
- **US 3.04, Deadline reminders (Othmane):** issue #119, acceptance tests #120, `sync_deadline_reminders()`
 
## 4. Live app walkthrough
1. Recruiter creates a posting.
2. Seeker finds it and applies with a resume.
3. Recruiter filters applicants and changes a status.
4. Seeker sees the notification and the tracker.
5. Resume score, job matches, Network button.
 
**Run the resume scoring locally.** The frontend defaults to `localhost:8000` and the Pages deploy workflow sets no backend URL.
 
## 5. CI pipeline
`ci.yml`, on pushes and pull requests to `main`: install, lint, type check, tests, coverage, SonarQube Cloud scan, build.
`deploy.yml`, on pushes to `main`: build, then deploy to GitHub Pages.
 
Limits to state if asked: coverage measures `frontend/src/lib` only, and CI runs no Python backend tests.
 
## 6. Testing: break and fix
1. `cd frontend && npm test` (81 tests passed on Dec 3).
2. In `src/lib/applicantFilters.ts`, change `order === "oldest" ? diff : -diff` to `order === "oldest" ? -diff : diff`.
3. Run `npm test` again. Show the failing test and explain expected vs. actual.
4. Undo with `git checkout src/lib/applicantFilters.ts` and rerun.
 
Do this locally. Do not push the broken line.
 
## 7. Who did what
From the committed contribution files. Each person checks their own row.
 
| Member | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|--------|----------|----------|----------|----------|
| Sudhansu | Repo, frontend, CI/CD, auth, upload | Find Jobs, job detail, SerpAPI, planning | Resume scoring, CI fixes, planning | AI job recommendations (planned, with Fatmagul) |
| Cheyma | Review and testing | Resume and profile management, planning | Tracking metrics and graphs, planning | Profiles, planning |
| Othmane | Repo organization, reviews, stories | Applications database and tracker | Notifications and reminders | SonarQube, 41 fixes, unit tests |
| Fatmagul | README, minutes | Application modal and toasts | Network feature, minutes | AI job recommendations (planned, with Sudhansu) |
| Ahcene | Team process, reviews, stories | Recruiter dashboard, saved jobs, CI | Posting archive/restore, CI | Applicant filter and sort, refactor |
 
Before the demo, each owner walks one other person (the backup above) through their part.
Everyone should be able to answer: how does auth work, what happens when someone applies, what does CI check, how do we test.
 