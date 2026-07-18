# roufaidaschool

roufaidaschool is a multilingual school management platform designed for support-course schools and language learning centers. It brings together students, teachers, guardians, groups, attendance, payments, schedules, cards, reports, communication, role-based permissions, update packages, and a safe public demo mode.

## Live demo

Demo URL: https://roufaidainsalah.com/demo

Demo credentials:

- Username: `demo`
- Password: `demo`

The demo environment is isolated from the real institution data. Judges can create students, groups, payments, attendance records, cards, and messages without affecting the production system.

## Why this project matters

Many small and medium education centers manage students, payments, attendance, and communication through paper notebooks, spreadsheets, or disconnected messaging apps. roufaidaschool gives those institutions a single ERP-style workspace that is easier to operate, multilingual, and accessible from desktop, mobile, and tablet.

## Main features

- Real login with role-based permissions.
- Student, guardian, teacher, administrator, and branch supervisor management.
- Students can belong to multiple groups.
- Attendance and absence tracking per group.
- Student payments linked to groups.
- Cashboxes, financial movements, and teacher salary workflows.
- Printable student, teacher, and staff cards with QR/barcode logic.
- Schedules, session cycles, and group timetable views.
- Communication center for administration, teachers, guardians, students, and groups.
- Reports and CSV export workflows.
- Safe demo mode for judges and public testing.
- Internal update package workflow for hosted deployments.

## How Codex and GPT-5.5 were used

OpenAI Codex and GPT-5.5 were used as a product design and engineering partner throughout the project. The workflows were described in natural language, mostly in Arabic, and Codex helped transform those ideas into a working multilingual school management system.

Codex assisted with:

- Turning spoken and written requirements into product architecture.
- Designing the ERP modules and their relationships.
- Building and refining the HTML/CSS/JavaScript interface.
- Implementing role-based permissions and demo isolation.
- Creating update packages compatible with the hosted version.
- Improving multilingual support in Arabic, English, and French.
- Planning the Android companion application.
- Debugging interaction issues, update flows, access problems, and UI consistency.
- Preparing the Devpost project description and presentation assets.

The important point is that the project was guided by a real education workflow, while Codex helped make the implementation possible for a non-traditional developer.

## Repository note

This repository contains a public, sanitized version of the project code for review. Production credentials, database passwords, private backups, real student data, and hosting secrets are intentionally excluded.

## Tech stack

- HTML
- CSS
- JavaScript
- PHP hosting support for update workflows
- JSON update packages
- Hostinger deployment
- Android/Flutter prototype planning
- OpenAI Codex and GPT-5.5 assisted development

## Testing instructions for judges

1. Demo URL: https://roufaidainsalah.com/demo
2. Choose a device layout.
3. Log in with `demo` / `demo`.
4. Explore Dashboard, Students, Teachers, Groups, Attendance, Payments, Schedules, Cards, Reports, and Communication.
5. Add or edit demo data freely. It is not connected to real institution records.

## Status

The web system is functional and hosted. The Android app is an active companion-app direction intended to provide a more native mobile experience in later versions.
