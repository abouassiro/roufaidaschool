# Architecture

roufaidaschool is organized as a modular school ERP.

## Core modules

- Authentication and permissions
- Students and guardians
- Teachers and staff
- Groups and branches
- Attendance
- Payments and cashboxes
- Teacher salaries
- Schedules
- Cards and certificates
- Communication
- Reports
- Backup and update workflow
- Demo mode

## Data model overview

The platform treats students, guardians, teachers, groups, payments, attendance records, messages, and user accounts as connected records. A student can belong to more than one group, and payment/attendance logic is connected to the correct group rather than only to the student profile.

## Demo isolation

The public demo intentionally uses temporary data. It allows judges to experience the product without exposing production records or changing the real institution database.

## Deployment model

The hosted version is deployed as a web application. Update packages are used to upgrade the hosted program while preserving active school data.