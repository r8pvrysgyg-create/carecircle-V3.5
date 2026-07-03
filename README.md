# CareCircle v3.5 - Transportation & Appointment Workflow

This release builds on v3.4.1 and improves the appointment workflow for transportation coordination.

## New in v3.5

- Appointment Type dropdown
- Appointment start and optional end time
- Driver / transportation dropdown remains: Brent, Dean, Para Transit, Other
- Other driver field still appears only when Other is selected
- Maple Ridge pickup window
- Appointment-location pickup window
- Expanded appointment statuses:
  - Scheduled
  - Picked Up
  - At Appointment
  - Waiting for Ride
  - Returned to Maple Ridge
  - Completed
  - Cancelled
- Dashboard card for Today's Transportation
- Dashboard card for appointments Waiting for Ride
- Search includes appointment type, status, and transportation times

## Deployment

1. Upload all files to your GitHub repository root.
2. Let GitHub Pages deploy.
3. Hard refresh the browser with Ctrl + Shift + R.

## Firebase Rules

No Firestore rule changes are required if v3.4.1 is already working.
