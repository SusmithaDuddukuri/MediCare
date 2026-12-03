# Currency Formatting - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Format a positive whole-number amount.
- Format a zero amount.
- Format a large amount.
- Verify Indian digit grouping.
- Verify the INR currency symbol.
- Check behavior with numeric values supplied by APP_DATA.
- Record unexpected values or formatting differences.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
