This page is used to store the template for creating User stories.

We all have to create the user stories, I **generated** a template using Gemini for us to use.  This is US-00 (User Story 00) but we all have to come up with user stories. Mention your story as part of this issue and mention the ordinal number (Sudhansu Mohanty - US-01 etc)


## 📌 User Story | US-00 | [Your-Name]
**As a** [Job Seeker | Recruiter],  
**I want to** [action / goal],  
**So that** [value / benefit / justification][cite: 1].

---

### 🎯 Acceptance Criteria
> *Conditions that must be met for this story to be marked complete (Definition of Done):*
- [ ] User can [action, e.g., register with email, password, and role selector][cite: 1, 3].
- [ ] System validates [e.g., minimum 8 character passwords, valid email format][cite: 3].
- [ ] System handles edge cases [e.g., duplicate email throws a user-friendly error][cite: 3].
- [ ] Data persists to Supabase with proper RLS and trigger execution[cite: 3].

---

### 🛠️ Subtasks (Task Breakdown)
> *Trackable tasks assigned to individual team members (Appendix B format):*
- [ ] **Task [X].1:** [Backend / Schema task title] (@assignee)
- [ ] **Task [X].2:** [API / Endpoint implementation] (@assignee)
- [ ] **Task [X].3:** [Frontend UI component & state handling] (@assignee)

---

### ℹ️ Metadata & Traceability
* **Epic / Feature Area:** [Authentication | Profile Management | Job Board | Tracker][cite: 1]
* **Target Sprint:** Sprint 1[cite: 1]
* **Origin:** [AI-Generated | Team-Original][cite: 1]
* **Estimated Effort:** [1 / 2 / 3 / 5 Story Points]## 📌 User Story
**As a** platform visitor,  
**I want to** register for an account and designate whether I am a Job Seeker or Recruiter,  
**So that** I can access the correct dashboard and role-specific features[cite: 1, 3].

---

### 🎯 Acceptance Criteria
- [ ] Registration page accepts `email`, `password`, `full_name`, and a `role` dropdown/toggle (`job_seeker` vs. `recruiter`)[cite: 3].
- [ ] Form blocks submission and displays inline errors if email is invalid or password is under 8 characters.
- [ ] Submitting invokes Supabase auth and triggers a record creation in the public `profiles` table[cite: 3].
- [ ] Upon successful signup, user is routed to the appropriate dashboard (`/seeker/dashboard` or `/recruiter/dashboard`)[cite: 3].
- [ ] Duplicate registrations show an informative error banner without crashing.

---

### 🛠️ Subtasks (Task Breakdown)
- [ ] **Task 1.1:** Write and run SQL migration for `profiles` table, role enums, and `handle_new_user` trigger (@brian)[cite: 1, 3].
- [ ] **Task 1.2:** Build responsive signup UI form with validation states and role selector (@annabel)[cite: 1, 3].
- [ ] **Task 1.3:** Connect signup component to `supabase.auth.signUp()` and configure post-auth redirect (@david)[cite: 1, 3].

---

### ℹ️ Metadata & Traceability
* **Epic / Feature Area:** Authentication & Account Management[cite: 1]
* **Target Sprint:** Sprint 1[cite: 1]
* **Origin:** AI-Generated (Refined during Team Meeting 1.1)[cite: 1]
* **Estimated Effort:** 3 Story Points

---

Example:

## 📌 User Story | US-03 | Sudhansu Mohanty
**As a** platform visitor,  
**I want to** register for an account and designate whether I am a Job Seeker or Recruiter,  
**So that** I can access the correct dashboard and role-specific features[cite: 1, 3].

---

### 🎯 Acceptance Criteria
- [ ] Registration page accepts `email`, `password`, `full_name`, and a `role` dropdown/toggle (`job_seeker` vs. `recruiter`)[cite: 3].
- [ ] Form blocks submission and displays inline errors if email is invalid or password is under 8 characters.
- [ ] Submitting invokes Supabase auth and triggers a record creation in the public `profiles` table[cite: 3].
- [ ] Upon successful signup, user is routed to the appropriate dashboard (`/seeker/dashboard` or `/recruiter/dashboard`)[cite: 3].
- [ ] Duplicate registrations show an informative error banner without crashing.

---

### 🛠️ Subtasks (Task Breakdown)
- [ ] **Task 1.1:** Write and run SQL migration for `profiles` table, role enums, and `handle_new_user` trigger (@brian)[cite: 1, 3].
- [ ] **Task 1.2:** Build responsive signup UI form with validation states and role selector (@annabel)[cite: 1, 3].
- [ ] **Task 1.3:** Connect signup component to `supabase.auth.signUp()` and configure post-auth redirect (@david)[cite: 1, 3].

---

### ℹ️ Metadata & Traceability
* **Epic / Feature Area:** Authentication & Account Management[cite: 1]
* **Target Sprint:** Sprint 1[cite: 1]
* **Origin:** AI-Generated (Refined during Team Meeting 1.1)[cite: 1]
* **Estimated Effort:** 3 Story Points