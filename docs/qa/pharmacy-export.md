# Pharmacy Export - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Open the pharmacy page.
- Trigger the export action.
- Verify a CSV download is initiated.
- Inspect the exported headers and sample rows.
- Compare the export with the pharmacy collection.
- Verify the export filename.
- Test behavior when pharmacy records are unavailable.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
