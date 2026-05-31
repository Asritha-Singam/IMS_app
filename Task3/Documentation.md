# Institute IMS — DASS Assignment 3

Native Android prototype built in **Jetpack Compose**. All data is **in-memory seeded demo data** (no backend + no database).

## What this project demonstrates

- A role-based IMS-style UI with realistic screens, filters, empty states, and analytics
- End-to-end navigation between modules (Dashboard → Students/Exams/News/Search/Settings)
- Clean UI state handling (loading/empty/content) using ViewModel + StateFlow

## Selected modules

1. **Dashboard** — role-aware hub with quick search, summary stats, module cards, latest news  
2. **Student Details** — student directory with batch/status filters, advanced filters, profile drill-down  
3. **Examinations** — exam list, create exam, exam detail/results, reports & analytics (stats + bucket bars)

## Tech stack

- Kotlin, Jetpack Compose, Material 3, Navigation Compose  
- ViewModel + StateFlow UI state  
- No Room / Hilt / Koin / Dagger; no XML layouts for screens

## Implemented functionality (screens + flows)

- **App entry**
  - Splash → Role selection (Admin/Faculty) → Dashboard
- **Dashboard**
  - Role-aware greeting + quick stats
  - Tap stats to open context actions (open Students/Exams, or show explainer sheets)
  - Module shortcuts (Students, Exams)
  - Latest news preview/spotlight + open News search; in-dashboard news detail sheet
  - Global actions: **switch role** and **sign out**
  - Search entry; account/notifications bottom sheets; entry points to Regional Settings and capability stubs
- **Search**
  - Unified search with inline grouped suggestions; can open Students, Exams, News, and detail pages directly (includes news detail sheet)
- **News**
  - News list with query/search (can open with a pre-filled query)
- **Student Details**
  - Directory list with batch chips + status chips (current/former)
  - Advanced filters panel (course label + category) + search
  - Students grouped by batch; student profile drill-down
  - Empty states for no matches
- **Examinations**
  - Exam list: search + assessment-group filter strip + grouped cards; create via FAB
  - Create exam: identity fields (title/category/batch/subject/group) + assessment mode (Marks / Grade-based / Custom) + evaluation method; basic validation with inline error
  - Exam detail: summary chips + results section; publish draft exam / add demo results; supports exams with and without results
  - Report/analytics: summary stats, grade/bucket distribution, top results, export button; handles empty analytics; shows custom-scheme summary when mode is Custom
- **Regional Settings**
  - Language/country/currency/time-zone selectors (demo, in-memory) + sign out shortcut

Seeded data includes an exam **without** results to demo empty report/analytics sections.

## Data & scope notes (important)

- **Data source**: seeded in-memory demo data (users, students, exams, news, dashboard stats)
- **Not included**: backend APIs, database persistence, real authentication