# Release Smoke Testing - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Load the home page.
- Navigate through all primary pages.
- Open the doctors directory and apply filters.
- Inspect the appointment records and cancellation workflow.
- Inspect patient, billing, pharmacy and reports pages.
- Test the login and registration interfaces.
- Verify CSV export actions where available.
- Check browser console errors.
- Repeat core navigation checks at mobile width.
- Record any demo-only behavior separately from verified functionality.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
