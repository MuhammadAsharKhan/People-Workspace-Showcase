# People Workspace

People Workspace is a human capital management platform that runs employee records, attendance, leave, payroll and reporting for one company per installation.

**[Open the live demo](https://peopleworkspace-demo.vercel.app)**

The demo runs on sample data with no backend. On the sign-in screen, choose Admin, HR or Employee to explore that role.

## Top 10 Features

- **Employee 360 records.** A single profile holds identity, contact details, department, designation, work site, contract dates, salary history, documents and expiry dates.
- **CSV people import with a dry run.** Upload a staff file, review row-level errors, then import only when the file is clean.
- **Attendance tracking.** Check-in and check-out, a month calendar with day statuses, an HR board and a correction request flow with approval.
- **Leave management.** Balances, working-day preview, application, approval or rejection with a comment, and notifications.
- **Payroll runs.** Data-driven salary rules, monthly drafts, recalculation, Admin-only finalization, locked payslips, PDF payslips and a CSV register.
- **Role-scoped access.** Separate Admin, HR and Employee workspaces, plus a vendor console for the platform operator.
- **Company data isolation.** Every company-owned record is scoped to its company and to the signed-in user's role and ownership.
- **English and Arabic.** Full interface translation with right-to-left layout, localized numbers, dates and Gulf currencies.
- **Append-only audit trail.** Administrative and HR actions are recorded with field names and identifiers, not secrets.
- **Account security.** TOTP two-factor authentication, recovery codes, session listing and revocation, password policy and login lockout.

## Screenshots

### Admin dashboard

![Admin dashboard showing headcount, attendance, leave approvals and payroll totals](assets/01-admin-dashboard.png)

### Employee 360 profile

![Employee 360 profile with identity, employment, contact and document data](assets/02-employee-360.png)

### Payroll

![Payroll screen with monthly runs, statuses, gross, net, deductions and tax](assets/03-payroll.png)

### Arabic interface (RTL)

![Arabic dashboard with right-to-left layout and translated navigation](assets/04-arabic-rtl.png)

## Feature Breakdown

### Data isolation

The company record is the tenant root. Company-owned collections (people, attendance, leave, payroll, meetings, documents, notifications and audit entries) carry a company identifier that is applied by the data layer, not by the caller. A request never supplies its own company identifier; the server derives it from the authenticated account.

Reads are narrowed a second time by role and ownership. An employee sees only their own attendance, leave, payslips and profile. An HR user sees the full company register but cannot read another company's data, and the vendor console is blocked from every company route. Requests for a record that belongs to someone else return 404 rather than 403, so the API does not confirm that the record exists.

Sensitive fields follow the same rule. The national ID value is optional and company-labelled: it appears in full only in Admin and HR detail responses, is masked to its last four characters in lists, and is omitted entirely from an employee's own profile. Response shapes are explicit serializers, so a new field is not exposed until it is added to a serializer on purpose.

### Multi-role access

The product has four roles with different scopes.

| Role | What they can do |
| --- | --- |
| **Admin** | Company settings, organization structure, HR logins, payroll finalization, audit review, privacy export and erasure, retention policy. An Admin has no employee record. |
| **HR** | Employee register, attendance board and corrections, leave decisions, payroll drafts, announcements, plus their own self-service. |
| **Employee** | Own attendance, leave requests, finalized payslips, profile and privacy acceptance. |
| **Superadmin** | Vendor console only: aggregate overview, AI configuration, support settings, legal publishing and problem-report triage. |

Permissions are enforced in the API on every request. Client-side route guards only control navigation; they are not the security boundary. Separation of duties is built into the rules: HR cannot approve their own leave or attendance correction, HR cannot change their own salary, and payroll finalization belongs to the Admin. Those cases route to another authorized person so work is never blocked.

Access can be revoked without deleting history. Accounts are activated and deactivated, sessions are listed and revoked individually or across all devices, and a temporary password forces a change at first sign-in. A password change gate and a versioned privacy acceptance gate are enforced by the server, not only by the interface.

### Payroll logic

Payroll is rule driven. A company defines its salary components, allowances, deductions and tax behavior once, and each monthly run calculates payslips from those rules plus the attendance and leave data already stored for that month.

1. HR creates or recalculates a draft for a month. Draft figures can change while the month is open.
2. The Admin reviews the totals and finalizes the run. Finalization locks the month, so later recalculation cannot alter a finalized payslip.
3. Stored payslips are snapshots. They keep the currency, exchange treatment and the identity values used at finalization, even if the employee record changes later.
4. Employees see only their own finalized payslips. Draft figures are never shown to them.
5. Payslips are available as PDF, and the full register exports to CSV.

One employee per month can also be previewed against the current confirmed rules without creating or changing a draft, which is useful for checking a rule change before committing to a run.

Money is calculated in the company currency and rounded once at the end of each computed amount. Business dates use the company timezone, so a pay period does not drift with the server clock.

### Localization

The interface ships in English and Arabic. A language control in the header and on the sign-in screen switches the entire client: navigation, forms, tables, statuses, empty states, error messages, dates, numbers and currency formatting. Arabic runs in a right-to-left layout with mirrored navigation, and the choice is kept for later visits.

Localization is not limited to a translated menu. Date and number formatting follows the selected language and the company's locale, and payroll amounts use the company currency and locale rather than a hard-coded symbol. Interface strings are held in translation catalogs that are checked for matching English and Arabic keys, so a new screen cannot ship with a missing translation.

Server-side content is intentionally outside this scope. Email, notification copy, payslip PDFs, CSV exports, user-authored text and assistant answers remain in their source language.

### Supporting modules

Around these four areas the product also provides dashboards for each role, organization setup (departments, designations, leave types, holidays, work schedules), an attendance geofence for optional camera check-in, meetings with calendar files and an embedded video room, announcements, in-app notifications, a problem-report channel, privacy controls (versioned consent, JSON and PDF data export, erasure for former employees, retention settings, public legal pages) and an optional role-scoped assistant that is off by default.

## Testing and Quality Assurance

Because People Workspace handles sensitive employee data and complex payroll calculations, the architecture prioritizes stability through rigorous automated testing.

- **475 automated tests.** The platform is backed by 345 server-side tests and 130 client-side tests to ensure data integrity.
- **760 role-based access checks.** The RBAC matrix is tested against 760 distinct scenarios to guarantee that an Employee can never access HR or Admin routes.
- **219 route audits.** Every API route is verified for proper authentication, validation and error handling.
- **Localization QA.** The Arabic (RTL) interface is validated at runtime across mobile and desktop widths, verifying 174 page loads with zero failures.
- **Production build gates.** The deployment pipeline requires all tests to pass and the build to succeed before any release.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite, React Router, Tailwind CSS, Recharts, lucide-react |
| Backend | Node.js 24, Express 4, Zod request validation |
| Database | MongoDB with Mongoose, including a tenant-scoping plugin |
| Auth | Short-lived access token in memory, rotating httpOnly refresh cookie, TOTP two-factor, server-side session records |
| Documents | PDFKit for payslips and data exports, CSV parsing and generation |
| Internationalization | English and Arabic catalogs with RTL layout and locale-aware formatting |
| Deployment | Static client build with an API rewrite, or Docker containers behind a reverse proxy |

## About this repository

This repository is a product showcase. It contains documentation and screenshots only.

The source code is private. It is not published here to protect proprietary business logic and the security architecture of the platform: tenant scoping, role enforcement, payroll calculation, authentication and audit handling. Client data, deployment configuration and credentials are never part of this repository.

For a product walkthrough, a technical discussion or a demo on your own data, open an issue or contact the maintainer.
