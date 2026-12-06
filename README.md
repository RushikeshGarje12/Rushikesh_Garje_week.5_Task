# OrangeHRM Manual Testing Execution (Week 3)

## Overview
This repository contains the **Week 3 Manual Testing Execution** deliverable for the **OrangeHRM Open Source** web application (`https://opensource-demo.orangehrmlive.com/`), completed as part of my Manual QA Engineer Internship at **YuvaIntern**.

In this phase, all **32 test cases** created in Week 2 were manually executed step-by-step on Google Chrome (Windows 11), with observed **Actual Results**, **Status** (`Pass`, `Fail`, `Blocked`), and **Bug Reports** documented.

---

## Test Execution Summary

| Metric | Count |
| :--- | :---: |
| **Total Test Cases** | 32 |
| **Passed** | 29 |
| **Failed** | 2 |
| **Blocked** | 1 |
| **Pass Percentage** | 90.6% (29 out of 32) |

---

## Modules Tested
1. **Login & Session Management (`TC-001` – `TC-006`)** – Valid/invalid login, blank field validation, logout, browser back-button check, and session controls.
2. **Admin & User Management (`TC-007` – `TC-010`)** – Admin vs. ESS user access, creating ESS accounts, and password validation.
3. **PIM / Employee Management (`TC-011` – `TC-015`)** – Adding employees, mandatory field checks, profile photo upload validation, and searching/editing records.
4. **Leave Management (`TC-016` – `TC-020`)** – Assigning leave entitlements, applying for leave, date validation, exceeding balance checks, and supervisor leave approval.
5. **Time & Attendance (`TC-021` – `TC-023`)** – Punch In/Punch Out flow, invalid punch-out time validation, and weekly timesheet submission.
6. **Recruitment (`TC-024` – `TC-027`)** – Creating job vacancies, adding candidates with resume uploads, file validation, and progressing candidates to Hired.
7. **Basic Website Checks (`TC-028` – `TC-032`)** – Page load speed, search filter speed, HTTPS/comment box check, toast notifications, and cross-browser/mobile layout checks.

---

## Bugs Found During Execution

| Bug ID | Test Case ID | Module | Summary | Severity |
| :--- | :--- | :--- | :--- | :---: |
| **Bug-01** | `TC-014` | PIM | Uploading a profile photo larger than 1 MB does not show a proper size warning and gets stuck while saving. | Medium |
| **Bug-02** | `TC-019` | Leave | Employee is able to submit a leave request for more days than available leave balance (balance goes into negative). | High |

---

## Files Included
- `Rushikesh_Garje_Week3_Test_Execution_OrangeHRM-v3.docx` – Complete Week 3 manual test execution table (`TC-001` to `TC-032`) and bug log.
- `README.md` – Project summary and execution overview.

---

