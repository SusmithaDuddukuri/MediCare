# Date and Time - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Verify date formatting uses the expected Indian locale.
- Test dates near month boundaries.
- Test dates near year boundaries.
- Verify appointment time values remain readable.
- Test missing or invalid date values.
- Compare displayed dates with source data.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
