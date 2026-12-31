# AI Job Tracker with Resume Match

I am building this project to track job applications and compare my resume with a job description.

## Planned features
- Add, edit, and delete job applications
- Track application status
- Compare resume skills with job skills
- Show missing skills
- Dashboard with application progress

## Planned pages
- Login page
- Dashboard page: see all saved jobs
- Add Job page: save one new job
- Resume Match page: paste a job description and get a match score and edit ideas

## One job will save
- Company name
- Job title
- Job link
- Location
- Date applied
- Status: Saved, Applied, Interview, Offer, or Rejected
- Notes

## Dashboard will show
- Total jobs saved
- Jobs by status: Saved, Applied, Interview, Offer, Rejected
- Recent jobs
- One simple progress chart

## Resume Match will show
- Match score in percent
- Skills that match
- Missing skills
- Edit ideas for the resume

## How the data will be saved
I will use MongoDB. It will save three kinds of data.

### User
- Name
- Email
- Password saved in a safe, hidden form

### Job
- Company name
- Job title
- Job link
- Location
- Date applied
- Status: Saved, Applied, Interview, Offer, or Rejected
- Notes

### Resume Match
- Job description
- Match score in percent
- Skills that match
- Missing skills
- Edit ideas for the resume

Each job and each resume match will belong to one user.

## Tech stack
- React
- Node.js
- Express
- MongoDB
- OpenAI API

## Status
Day 1: December 27, 2026 — project started and README created.
Day 2: December 28, 2026 — planned the app pages and job details.
Day 3: December 29, 2026 — planned what the Dashboard and Resume Match page will show.
Day 4: December 30, 2026 — planned how user, job, and resume match data will be saved in MongoDB.
Features are planned and will be built step by step.
