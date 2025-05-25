# Buwana App Manager Requirements

## 1. Executive Summary

### 1.1 The Basic Concept
The Buwana authentication system addresses the need for a secure, fun and human and earth-friendly login system that resonates with the core principles of regenerative apps. It provides a resonant alternative to third-party corporate SSO login systems by offering an open, not-for-profit alternative that embodies the core tenets of Earthen ethics.

### 1.2 Recommended Solution
Buwana accounts will serve as core credentials across regenerative applications. Stored in a dedicated `EarthenAuth_db`, this system allows flexible integration while safeguarding user privacy and maintaining organizational integrity.  It enables app developers to out-source the deployment a complex app-registration flow and user-management system to the buwana platform and protocol.

### 1.3 Scope
- Global scope for regenerative app users.
- Centralized identity across regenerative apps (like GoBrik, EarthCal, EarthBooks, OpenBooks and others to come).
- Independent signup infrastructure.
- Independent login infrastructure.
- Central maintenance of identity, community, bioregion, and earth cycle data in the Buwana app

### 1.4 Benefits
- Privacy and security aligned with for-Earth principles.
- Remove dependency on corporate authentication platforms.
- Seamless app-to-app credential usage and sharing.
- Encourages App ecosystem integration through a common login framework and core bioregional localization.

## 2. Process Requirements

### 2.1 General Guidelines
- Users log in via unified Buwana accounts.
- Data stored in `EarthenAuth_db`.
- System designed to support multi-app access.

### 2.2 Updating
- Status indicators required for app and database record activity.
- Modification logs necessary for future traceability.

### 2.3 Functions
| Function | Description |
|----------|-------------|
| Account Registration | Create new Buwana account |
| Credential Management | Store and manage login data |
| Community Linking | Associate users with communities |
| Identity Validation | Ensure integrity of user credentials |
| Secure Access | Authenticate users across apps |

## 3. User Interface

### 3.1 Backend
- Admin and developer access to user and app records.

### 3.2 GoBrik Page
- Integration with GoBrik via external credential flow.

### 3.3 Front End
- Simple registration and login interface for users.
- Minimal branding to emphasize ecosystem neutrality.

## 4. Notifications

### 4.1 To the Dev Team
- Logs and alerts when app access or data anomalies occur.

### 4.2 To the User
- Account creation and login notifications.

## 5. Operational Requirements

### 5.1 GitHub Connection
- None currently required, but GitHub issues may track dev tasks.

## 6. Connections

### 6.1 GitHub
- Used for development tracking and documentation (planned).

### 6.2 Knack
- Currently not planned, but reserved for front-end administration.

## 7. Security Requirements
- All credentials encrypted at rest.
- Authentication tokens managed with expiry logic.
- Admin access limited to verified Dev Circle members.

## 8. Open Issues
- Finalize schema for ayyew_score_tb.
- Determine external apps' access protocols.

## 9. Future Enhancements
- OAuth integration for optional compatibility.
- Account linking with ecosystem partner platforms.

## 10. Modification Log
| Date | Change | Author |
|------|--------|--------|
| 22-May-2025 | Initial restructure to project format | Assistant |

## 11. Appendices

### 11.1 Appendix A: Database Tables Overview

| Table Name | Purpose | Status |
|------------|---------|--------|
| apps_tb | App metadata and login tracking | Pending |
| ayyew_score_tb | Ayyew metrics | Pending |
| communities_tb | Community metadata | Active |
| continents_tb | Continent info | Active |
| conversations_tb | Message threading | Active |
| countries_tb | Country info | Active |
| credentials_tb | Login data | Active |
| languages_tb | Language metadata | Active |
| messages_tb | Stored messages | Active |
| message_status_tb | Message delivery/read state | Active |
| participants_tb | Conversation participants | Active |
| users_tb | User core identity and metadata | Active |
| watersheds_countries | Watershed-country links | Paused |
| watersheds_tb | Watershed metadata | Paused |

### 11.2 Appendix B: Nomenclature Notes
- Buwana uses suffix `_tb` for table names (e.g. `users_tb`).
- GoBrik uses prefix `tb_` for internal-only tables.
- Shared tables retain Buwana's naming style across both platforms.