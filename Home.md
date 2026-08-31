# Drupal 11 Non-Profit Site — Learning Wiki

Build notes and learning records for a Drupal 11 site built for a fictional
Australian non-profit, using **Canteen Australia** (canteen.org.au) as the
reference site.

This wiki records **what I learned**, not what I did. Build steps, configuration
and code live in the repository and its commit history. Each page here maps to a
Learning Objective from the project brief.

---

## How this wiki works

Every page is named `LO-<task>.<n> <Title>` and corresponds to one Learning
Objective. A page is considered done when I can answer its own Self-check
questions without looking anything up.

Each page follows the same structure:

- **Objective** — the wording from the brief, quoted verbatim
- **My understanding** — the concept explained in my own words
- **Key concepts** — three to five ideas, a few sentences each
- **In practice** — what I actually ran, and why I chose it
- **Pitfalls** — symptom, root cause, fix
- **Self-check** — questions I must be able to answer unaided
- **Links** — related commits, issues and pages

Issues labelled `learning-objective` are closed only when the matching page
meets those conditions.

---

## Task 1 — Environment and Initial Content

- [[LO-1.1 Local Development Environment]] — Docker, DDEV, VS Code, Drupal file structure, database access
- [[LO-1.2 Core Git Workflow]] — init, commit, remote, push
- [[LO-1.3 Core Content Structuring]] — Basic Page content type and menus
- [[LO-1.4 Bulk Content Generation]] — AI-authored content and Drupal import
- [[LO-1.5 Professional Workflow]] — review as a mandatory development step

## Task 2 — Theming and Layout

- [[LO-2.1 Interpreting a Reference Design]] — colour, branding, layout analysis
- [[LO-2.2 Sub-theme Generation from Starter Kit]]
- [[LO-2.3 Layout Builder Fundamentals]] — component-based page creation
- [[LO-2.4 Custom CSS for Visual Consistency]]

## Task 3 — Forms

- [[LO-3.1 Webform Module Mastery]]
- [[LO-3.2 Form Logic and Email Handlers]] — submissions, conditional logic, notifications
- [[LO-3.3 Email Debugging]] — intercepting and verifying mail sent locally
- [[LO-3.4 Client Feedback in the Workflow]]

## Task 4 — Member Directory (Custom Module)

- [[LO-4.1 Custom Content Types and Fields]]
- [[LO-4.2 Custom Module Development]] — file structure and core concepts
- [[LO-4.3 Data Modelling]] — choosing field types for states, images, member levels
- [[LO-4.4 Advanced Views and Queries]] — exposed filters, sorting, multi-field search
- [[LO-4.5 SEO Integration]]

## Task 5 — Landing Pages

- [[LO-5.1 Designing a High-Converting Landing Page]]
- [[LO-5.2 Layout Builder versus Page Manager]] — when to reach for which
- [[LO-5.3 Modular Design with Reusable Blocks]]

## Task 6 — Security

- [[LO-6.1 Identifying Common Drupal Vulnerabilities]] — injection and XSS
- [[LO-6.2 Validation, Sanitisation and Twig Auto-escaping]]
- [[LO-6.3 AI-assisted Code Scanning]]
- [[LO-6.4 Form API, Routing and Access Control]]
- [[LO-6.5 The Secure Development Lifecycle]] — document, fix, verify

## Task 7 — Deployment

- [[LO-7.1 Security Hardening and Credential Management]]
- [[LO-7.2 Migration with Drush and Hosting Tools]]
- [[LO-7.3 Configuration Management]] — import and export
- [[LO-7.4 Site Health and Log Investigation]]

---

## Conventions

- **British/Australian spelling** throughout (*organisation*, *sanitise*, *colour*).
- Explain reasoning, not commands. Shell history remembers the command;
  it does not remember why I chose it.
- Every page carries a **Last updated** date. Undated notes rot silently.
- **No secrets.** This wiki is as public as the repository. Passwords, hosting
  details and SSH keys can't live in here. Pages may name where a credential is
  stored, never the credential itself.
- **No unpatched vulnerabilities.** The LO-6.x pages cover method and lessons
  learned. File-and-line detail of unfixed issues stays in a private location
  until the fix is committed.