# Defect / Bug Reports: Digital Banking & Checkout Web Application

## BUG-01: Rapid double-click on "Confirm Transfer" submits duplicate transaction
* **Severity:** Critical (S1) | **Priority:** P1 (Immediate Fix)
* **Environment:** Staging v1.4 | Chrome (latest) | Windows 11
* **Steps to Reproduce:**
  1. Log in and navigate to **Fund Transfer**.
  2. Select an active beneficiary, enter ₹1,000, and complete OTP entry.
  3. Rapidly double-click **Confirm Transfer**.
* **Expected Result:** Button disables immediately on the first click; only one ₹1,000 transaction is processed.
* **Actual Result:** Two identical ₹1,000 debit entries appear in Transaction History and the SQL `transactions` table within 1 second.
* **Suggested Fix:** Disable the submit button client-side on click and enforce an idempotency key on the transfer API.

## BUG-02: Transaction date filter resets silently after clearing search box
* **Severity:** Medium (S3) | **Priority:** P2
* **Environment:** Staging v1.4 | Edge (latest) | Windows 11
* **Steps to Reproduce:**
  1. Go to **Transactions** and apply a date filter (e.g., last 7 days).
  2. Type a keyword into the Search box, then delete the text.
* **Expected Result:** Results revert to all transactions within the selected 7-day range.
* **Actual Result:** The entire unfiltered transaction history loads even though the date picker still displays the 7-day range.

## BUG-03: "Download Receipt" button wraps awkwardly on 1366×768 viewport
* **Severity:** Low (S4) | **Priority:** P3
* **Environment:** Staging v1.4 | Firefox (latest) | Windows 11 (1366×768)
* **Steps to Reproduce:**
  1. Complete a transfer on a 1366×768 screen in Firefox.
  2. Observe the action buttons at the bottom of the confirmation card.
* **Expected Result:** **Download Receipt** and **Back to Dashboard** align on a single horizontal row with consistent padding.
* **Actual Result:** **Download Receipt** wraps slightly below and overlaps the card border by ~4px.

## BUG-04: Error message exposes whether username exists on login screen
* **Severity:** High (S2) | **Priority:** P2
* **Environment:** Staging v1.4 | Chrome (latest) | Windows 11
* **Steps to Reproduce:**
  1. On the Login screen, enter an unregistered email with any password.
  2. Submit and compare the message to using a valid email with an incorrect password.
* **Expected Result:** Both cases return the same generic message ("Invalid email or password").
* **Actual Result:** Unregistered email displays "Account not found," allowing user enumeration.
