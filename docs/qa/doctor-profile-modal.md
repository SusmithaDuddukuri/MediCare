# Doctor Profile - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Open a doctor profile from the directory.
- Verify the correct doctor details are displayed.
- Open a doctor profile using its query parameter.
- Close the profile using its close control.
- Verify the directory remains accessible after closing.
- Try a query parameter containing an unknown doctor ID.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
