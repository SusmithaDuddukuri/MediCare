# Local Storage - MediCare Pro

## Purpose
Record focused manual regression checks for the MediCare Pro application.

## Test Scenarios
- Inspect browser local storage for medicare-prefixed keys.
- Verify stored values can be parsed as JSON.
- Test setting a sample value through Utils.storage.set.
- Retrieve the sample using Utils.storage.get.
- Remove the sample using Utils.storage.remove.
- Verify Utils.storage.clear only affects medicare-prefixed keys.
- Perform destructive storage checks in a disposable browser profile only.

## Expected Result
The relevant MediCare Pro page or utility should display the expected information and respond consistently to supported user interactions.

## Test Notes
- Use disposable sample data for destructive testing.
- Do not use real patient information during manual QA.
- The current project includes demo data and demo interface actions. Do not treat a displayed success message as proof of backend persistence.
- Record browser, test date, observed behavior, and any defects found.

## Scope
This document describes manual QA scenarios only. It does not change application functionality.
