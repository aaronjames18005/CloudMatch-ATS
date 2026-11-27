# CloudMatch ATS

> Status: Active prototype — local sandbox. Firebase and authentication are mocked unless a real backend is explicitly configured.

CloudMatch ATS is a React/TypeScript applicant-tracking dashboard concept. It demonstrates job posting, candidate pipelines, resume upload, AI-assisted resume analysis, role coaching, API documentation views, architecture views, and a setup wizard.

## Live demo

[View the deployed prototype](https://cloudmatch-ats.vercel.app)

## Architecture

```mermaid
flowchart LR
  User --> UI[React + Vite UI]
  UI --> Router[App views]
  Router --> Jobs[Job manager]
  Router --> Candidates[Upload + results]
  Jobs --> Sandbox[Local sandbox state]
  Candidates --> Sandbox
  Candidates --> Gemini[Gemini analysis service]
  UI --> AuthMock[Mock auth mode]
  UI --> Firebase[Optional Firebase adapter]
```

## Sandbox behavior

- `services/authMock.ts` supplies mock authentication.
- `services/firebase.ts` reports Firebase as unconfigured and exports undefined services in sandbox mode.
- `services/gemini.ts` uses `process.env.API_KEY` for job extraction and resume analysis.
- No candidate data is sent to a backend in the default sandbox flow.

## Getting started

```bash
npm install
npm run dev
```

Set a Gemini API key in your local environment before using AI-assisted features. Do not commit real keys.

Built by [Aaron James](https://www.linkedin.com/in/aaron-james-9703a6388/).
