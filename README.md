# IMS App (Institute Management System)

Native Android prototype of an Institute Management System built with Kotlin and Jetpack Compose. This project demonstrates role-based workflows, modular navigation, and analytics-focused UI using seeded in-memory data.

## Design Reference

- Figma Design: [IMS - DASS A3](https://www.figma.com/design/rHrrqD9yt2mnE8xjrQEQFV/IMS---DASS-A3?node-id=123-2770&t=6LaAmkwmOPRKKKFE-0)

## Why this project stands out

- Designed and implemented a complete multi-module IMS experience in modern Android (Compose-first, no XML screens).
- Built realistic academic workflows: dashboard insights, student management, examination lifecycle, analytics, and regional settings.
- Structured with clean repository + ViewModel + StateFlow patterns for predictable UI state management.
- Developed with an emphasis on product thinking: empty states, validation, filters, contextual actions, and drill-down detail views.

## Key Features

### 1) Role-Based Dashboard
- Splash -> role selection (Admin/Faculty) -> personalized dashboard.
- Dashboard summary stats, quick navigation cards, and latest news spotlight.
- Contextual sheets/actions for account, notifications, and capability info.

### 2) Student Management
- Searchable student directory with batch and status filters.
- Advanced filters (course label and category).
- Grouped student lists and detailed student profile drill-down.
- Meaningful empty states for no-result scenarios.

### 3) Examinations Module
- Exam listing with search + assessment-group filters.
- Create-exam flow with input validation and configurable assessment modes:
	- Marks
	- Grade-based
	- Custom
- Exam detail page with result handling (with/without results).
- Report/analytics page with summary metrics and distribution visualization.

### 4) Unified Search + News + Settings
- Global search experience spanning students, exams, and news.
- News module with pre-filled search/query support.
- Regional settings (language, currency, country, time zone) with in-memory preference updates.

## Tech Stack

- Language: Kotlin
- UI: Jetpack Compose + Material 3
- Architecture: Repository pattern + ViewModel + StateFlow
- Navigation: Navigation Compose
- Build: Gradle Kotlin DSL
- Toolchain: Android Gradle Plugin 8.7.2, Kotlin 2.0.21, Java 17

## Project Scope

This is a high-fidelity prototype and intentionally uses seeded in-memory data.

- Included:
	- Rich UI/UX flows across core IMS modules
	- Modular navigation and state management
	- Demo analytics and reporting views
- Not included:
	- Backend APIs
	- Persistent database
	- Production authentication

## Architecture Snapshot

The codebase is organized by domain and UI modules:

- `Task3/app/src/main/java/com/institute/ims/data`
	- `model`: domain models (students, exams, dashboard, settings)
	- `repository`: repository interfaces + fake/in-memory implementations
- `Task3/app/src/main/java/com/institute/ims/ui`
	- feature-first Compose screens (dashboard, examinations, settings, studentdetails, common)
- `Task3/app/src/main/java/com/institute/ims/navigation`
	- typed routes and navigation host
- `Task3/app/src/main/java/com/institute/ims/utils`
	- analytics and formatting helpers

## Getting Started

### Prerequisites
- Android Studio (latest stable recommended)
- JDK 17
- Android SDK with API 35

### Run locally
1. Clone the repository.
2. Open `Task3` in Android Studio.
3. Sync Gradle.
4. Run the `app` configuration on an emulator/device.

Alternatively, from terminal at `Task3`:

```bash
./gradlew :app:installDebug
```

On Windows PowerShell:

```powershell
.\gradlew.bat :app:installDebug
```

## Demo Credentials / Data

No credentials are required. The app boots into a role-selection flow and uses in-memory seeded demo data for all modules.

## Resume-Ready Highlights

If you want to reference this project in your resume, you can use points like:

- Built a production-style Android IMS prototype in Kotlin + Jetpack Compose with role-based flows and feature modularity.
- Implemented state-driven UI architecture using ViewModel + StateFlow and repository abstractions.
- Developed examination analytics dashboards with distribution buckets, summary metrics, and conditional empty-state handling.
- Created advanced filtering/search experiences across student and exam domains for realistic usability.

## Future Improvements

- Integrate REST backend and authentication
- Add Room persistence and offline-first sync
- Add unit/UI tests and CI pipeline
- Improve accessibility coverage and localization depth

## Repository

Root assignment app lives in `Task3`.

---

If you want, I can also generate a compact one-page "Recruiter Version" README with fewer sections and stronger impact-oriented wording.
