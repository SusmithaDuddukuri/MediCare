# Authentication Interface - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Open the login modal.
- Verify the login form fields.
- Open the registration modal.
- Verify the registration form fields.
- Switch between supported authentication modals.
- Close each modal using its close control.
- Verify keyboard Escape dismissal.
- Treat authentication outcomes as unverified until tested against an actual authentication service.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
