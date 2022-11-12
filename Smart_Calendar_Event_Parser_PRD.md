# Product Requirements Document (PRD)

**Project Title:** Smart Calendar Event Parser
**Category:** Vanilla JS & Node.js - AI Frontend/Backend Utilities
**Target Audience:** Busy Professionals.

## 1. Executive Summary & Objective
A quick productivity tool. The user pastes an unstructured email (e.g., "Let's grab coffee next Tuesday at 3pm near the Starbucks on 5th") into the UI. The Node.js backend uses an LLM to parse the date, time, location, and intent, returning an exact `.ics` calendar file for a 1-click add to Google Calendar.

## 2. Core Features & Capabilities
- **Semantic Date Parsing:** The backend LLM translates "next Tuesday" into a strict ISO date based on the current server timestamp.
- **ICS Generation:** The Node.js server dynamically generates a `text/calendar` response so the browser initiates a file download.
- **Validation:** Frontend prevents submission if the text is too short to contain event details.

## 3. Technical Specifications & Architecture
- **Language:** HTML, CSS, Vanilla JS, Node.js.
- **Paradigm:** NLP to File Generation.
- **Dependencies (Backend):** `express`, `openai`, `ics` (npm package).

### 3.1 Required Directory Structure
```text
Smart_Calendar_Event_Parser/
├── Smart_Calendar_Event_Parser_PRD.md
├── README.md
├── package.json
├── .gitignore
├── LICENSE
├── src/
│   ├── index.js
│   ├── public/
│   │   ├── index.html
│   │   ├── style.css
│   │   └── app.js
└── tests/
    └── test.js
```

## 4. Organic Git & Anti-Bot Strategy
- **README Style:** "Productivity Tool" style.
- **Commit Strategy (Backdating Script):**
  - **Commit 1:** Message: `Init Calendar Event Parser`.
  - **Commit 2:** Message: `Add LLM entity extraction for dates and locations`.
  - **Commit 3:** Message: `Integrate ICS generator and file download response`.

## 5. Security & Edge Cases
- **Timezone Context:** If the user is in NY but the server is in UTC, "3pm" will be wrong. The frontend JS must capture the user's local timezone (`Intl.DateTimeFormat().resolvedOptions().timeZone`) and send it to the backend.
