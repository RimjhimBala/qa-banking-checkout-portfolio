​Test Plan: Digital Banking & Checkout Web Application
​Document Version: 1.0
Author: Rimjhim Bala
Target Environment: Staging / UAT Web Portal
Status: Ready for Portfolio Publication
​1. Objective
​Verify that core user flows—authentication, account/beneficiary management, fund transfer / checkout, and transaction history—function accurately, securely, and reliably across supported browsers before production release.
​2. Scope
​In Scope
​User Authentication: Sign in, invalid credential handling, session timeout, and logout.
​Dashboard & Search: Account balance display, transaction search, and date/status filters.
​Core Transaction Flow: Adding a beneficiary/payee (or cart item), amount validation, OTP/confirmation step, and receipt generation.
​Error Handling & Boundary Values: Zero/negative amounts, exceeding daily limits, empty required fields, and duplicate submissions.
​Basic UI & Cross-Browser Checks: Layout alignment and responsive rendering on desktop browsers.
​Out of Scope
​Load, stress, and performance testing (e.g., JMeter).
​Native iOS/Android mobile app testing.
​Third-party payment gateway internal infrastructure.
​Penetration / deep security auditing.
​3. Test Strategy & Types
​Smoke Testing: Quick verification of login, dashboard load, and navigation after each build deployment.
​Functional Testing (Manual): End-to-end verification of positive, negative, and boundary test cases against business requirements.
​Regression Testing: Re-running critical-path test cases (login, transfer/checkout, receipt) after bug fixes.
​Automation Testing (Java + Selenium): Automating stable, repetitive high-priority smoke flows (login, search/filter, form validation) to reduce manual effort.
​4. Test Environment & Tools
​Browsers: Google Chrome (latest), Microsoft Edge (latest), Mozilla Firefox (latest)
​OS: Windows 11
​Manual Test Management: Notion / Excel / Google Sheets
​Automation Stack: Java, Selenium WebDriver, TestNG / JUnit, Maven
​Defect Tracking: GitHub Issues / Jira-style Defect Log
​Database Validation: SQL (verifying transaction status, timestamps, and duplicate record checks)
​5. Entry & Exit Criteria
​Entry Criteria:
​Staging build is deployed and accessible.
​Test data (valid/invalid accounts, sufficient and insufficient balance scenarios) is prepared.
​Requirements/user stories are reviewed and approved.
​Exit Criteria:
​100% of planned high-priority test cases are executed.
​At least 95% overall pass rate across functional test cases.
​Zero open Critical or Blocker defects.
​All remaining low-priority defects are documented with workarounds.
​6. Test Deliverables
​Test Plan (this document)
​Test Cases Sheet (15–20 structured positive, negative, and boundary cases)
​Defect / Bug Report Log (with severity, priority, steps to reproduce, and screenshots)
​Java + Selenium Automation Repository (README.md + scripts)
​Test Summary Report (pass/fail metrics and release recommendation)
​7. Defect Severity & Priority Definitions
​Critical (S1): System crash, data corruption, or blocked core transaction/login flow with no workaround.
​High (S2): Major feature broken (e.g., incorrect balance calculation or failed receipt generation) with a difficult workaround.
​Medium (S3): Non-critical functional issue (e.g., filter resets unexpectedly or unclear error message).
​Low (S4): Minor UI/cosmetic issue (e.g., typo, slight misalignment, button padding).
​8. Risks & Mitigation
​Incomplete requirements or changing UI selectors: Mitigation: Maintain clean, centralized locators (Page Object Model) in Selenium and flag ambiguous rules early.
​Environment downtime or slow staging APIs: Mitigation: Log environment blockers separately from code defects and maintain mock/fallback test data.
​Insufficient test data edge cases: Mitigation: Prepare dedicated accounts for zero balance, locked account, and high-volume transaction history
