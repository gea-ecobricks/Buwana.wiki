# Buwana Signup Flow Breakdown

The Buwana signup process consists of a series of seven steps that incrementally collect, validate, and verify user information while integrating with newsletter systems and client applications. This document outlines each step in the process, its purpose, data handled, and key backend operations.

---

## 🧩 Step 1: `signup-1.php` — Initial User Info Collection

### Purpose:
Capture the user’s basic identity and login preference.

### Information Collected:
- `first_name`
- `credential_type` (email or phone)

### Backend Actions:
- Validates input for length and special characters
- Uses JavaScript validation before submission
- Proceeds to `signup-2.php` upon validation

---

## 🧩 Step 2: `signup-2.php` — Credential Input

### Purpose:
Capture the user’s preferred login method (email or phone).

### Information Collected:
- `credential_key` (e.g., email address or phone number)

### Backend Actions:
- Validates format of input
- Checks for existing user in the Buwana system
- Proceeds to `signup-3.php` if input is valid and unique

---

## 🧩 Step 3: `signup-3.php` — Bot Detection & Honeypot

### Purpose:
Prevent spam or bot submissions.

### Information Collected:
- Hidden honeypot field

### Backend Actions:
- If honeypot field is filled, the user is flagged as a bot and submission is rejected
- Proceeds to `signup-4.php` for valid users

---

## 🧩 Step 4: `signup-4.php` — Verification Code

### Purpose:
Authenticate the user’s control over their submitted credential.

### Information Collected:
- `verification_code`

### Backend Actions:
- Compares submitted code to one sent via email/SMS
- Fails gracefully with error if code is invalid
- Proceeds to `signup-5.php` upon successful verification

---

## 🧩 Step 5: `signup-5.php` — Newsletter Subscription

### Purpose:
Allow user to opt into various newsletters (e.g., Earthen).

### Information Collected:
- `subscribed_newsletters`
- `ghost_member_id` (if already registered with Ghost CMS)

### Backend Actions (`signup-5_process.php`):
- Calls Ghost API to subscribe user or update their subscriptions
- Sets `terms_of_service = 1`
- Updates `users_tb.account_status = 'registered and subscribed, no login'`
- Redirects to `signup-6.php`

---

## 🧩 Step 6: `signup-6.php` — Final Account Setup

### Purpose:
Finalize user account with location, language, and community settings.

### Information Collected:
- `country_id`
- `language_id`
- `community_name`
- `earthling_emoji`

### Backend Actions (`signup-6_process.php`):
- Updates `users_tb` with final profile data
- Loads client app config and DB connection (e.g., GoBrik, Earthcal)
- Creates matching user in client app's database via `create_user.php`
- Updates `user_app_connections_tb` with `status=registered` and timestamp
- Redirects to `signup-7.php` for confirmation

---

## 🧩 Step 7: `signup-7.php` — Confirmation & Redirect

### Purpose:
Inform user of successful signup and redirect them to the client app.

### Information Displayed:
- Welcome message including:
  - `first_name`
  - `earthling_emoji`
  - `app_display_name`
- Countdown-based redirect to the client app login

### Backend Actions:
- Fetches `users_tb.first_name` and `app_info`
- JavaScript displays a 5-second countdown before redirect

---

## 🔒 Additional Systems Integrated

### Earthen Newsletter
- Ghost CMS integration via API
- Email confirmation + `ghost_member_id` used for updates

### App Provisioning
- Custom config files per app (e.g., `gobrik_env.php`)
- Dynamic account creation in client app DB

---

## 📂 Related Files

- `create_user.php`
- `fetch_app_info.php`
- `app-modals.php` (modal UI logic)
- `buwana-terms-<lang>.js` (privacy policy translations)

---

## ✍️ Maintainers
Developed and maintained by the [Global Ecobrick Alliance](https://ecobricks.org) in support of regenerative apps.

