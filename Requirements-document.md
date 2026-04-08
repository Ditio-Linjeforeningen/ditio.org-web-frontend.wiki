<html><head></head><body><h1>Requirements Specification</h1>
<p><strong>Ditio IT Committee — Frontend Development</strong></p>
<p>Version 1.0 — April 2026</p>
<h2>1. Introduction</h2>
<p>This document is the requirements specification for the IT committee of Ditio, the student association for IT at OsloMet. It serves as a guide and overview of what is to be built, how we work, and what is prioritized. Anything unclear should be raised with the IT lead at it@ditio.org.</p>
<h2>2. Tech Stack</h2>

Field | Description
-- | --
Frontend | React with Vite. Built to static files and served from Nginx Alpine.
Backend | REST API provided by the backend group. Endpoint details are agreed upon on an ongoing basis.
Authentication | Feide OAuth (implemented by the backend group). All students can log in, but admin functionality requires the admin role.
Language | Bilingual: Norwegian and English. Use an i18n library (e.g. react-i18next).
CSS | Decided by the IT committee. Recommendation: Tailwind CSS or CSS Modules. Agree before you start.
Version control | Git with GitHub. See branching strategy below.


<h2>5. Deployment</h2>
<p>Deployment is completely separated from the day-to-day work of the IT committee and backend group.</p>
<ul>
<li>When you want to deploy something that's in <code>main</code>, contact the IT lead.</li>
<li>Deployment is done by creating a <code>release/x.x.x</code> branch from <code>main</code>.</li>
<li>This triggers a partially automated deployment pipeline.</li>
<li>Do not push directly to release branches without clearing it with the IT lead.</li>
</ul>
<h2>6. Local Development with Backend</h2>
<p>The latest commit on the <code>main</code> branch of both frontend and backend is always available on Docker Hub (<code>ditiocorporate</code>). To run the whole stack locally:</p>
<ul>
<li>In the frontend project there's a <code>docker-compose</code> file that starts the backend, PostgreSQL, Redis, and other things needed.</li>
<li>A corresponding compose file exists in the backend project.</li>
<li><strong>Note:</strong> This setup is under development. Contact the IT lead if you run into problems.</li>
</ul>
<h2>7. Design and UX</h2>
<p>There is no finished design or Figma file. The developers design it themselves, but follow these guidelines:</p>
<ul>
<li>Use ditio.org, tihlde.org, and online.ntnu.no as inspiration for layout and user experience.</li>
<li>Be consistent: agree on colors, typography, and component style before you start.</li>
<li>Think mobile first — the site must work well on small screens.</li>
<li>It's OK to make assumptions about design and content. Things can be changed later.</li>
<li>Recommendation: create a simple style guide (colors, fonts, spacing) early, so everyone works toward the same visual style.</li>
<li>Animations are not a must. Good, subtle animations are welcome, but don't overdo it. Performance and usability come first.</li>
</ul>
<h2>8. Contact and Escalation</h2>
<p>Is something unclear? Contact the IT lead at it@ditio.org. Better to ask one time too many than one time too few. For technical questions related to backend integration, contact the backend group directly.</p></body></html># Requirements Specification

**Ditio IT Committee — Frontend Development**

Version 1.0 — April 2026

## 1. Introduction

This document is the requirements specification for the IT committee of Ditio, the student association for IT at OsloMet. It serves as a guide and overview of what is to be built, how we work, and what is prioritized. Anything unclear should be raised with the IT lead at it@ditio.org.

## 2. Tech Stack

| Field | Description |
|---|---|
| **Frontend** | React with Vite. Built to static files and served from Nginx Alpine. |
| **Backend** | REST API provided by the backend group. Endpoint details are agreed upon on an ongoing basis. |
| **Authentication** | Feide OAuth (implemented by the backend group). All students can log in, but admin functionality requires the admin role. |
| **Language** | Bilingual: Norwegian and English. Use an i18n library (e.g. react-i18next). |
| **CSS** | Decided by the IT committee. Recommendation: Tailwind CSS or CSS Modules. Agree before you start. |
| **Version control** | Git with GitHub. See branching strategy below. |

## 3. Workflow and Golden Rules

The following rules apply to all work in the IT committee:

1. **Merge often to main.** Features that are not merged are by definition useless. Only merge finished work.
2. **Use feature branching.** Examples: `feature/event-info`, `fix/login-redirect`, `chore/i18n-setup`.
3. **Write comments in the code.** Especially on complex logic, API calls, and non-obvious behavior. Use Javadoc/JSDoc on API endpoints if you write backend code. Always keep in mind that someone else will read the code later.
4. **Refactor often and thoroughly.** Don't let technical debt build up.
5. **Work together.** Pair programming, code review, and knowledge sharing are at the core of the committee.
6. **Agree on data models** (JSON structures) with the backend group before starting on full-stack features.
7. **Use conventional commit messages** (conventionalcommits.org). Squash on merge to main.

### 3.1 Branching and Commits

The `main` branch is protected. All changes must go through a pull request (PR) to `main`, and a given number of approvals is required before merging.

Branch naming conventions:

- `feature/<description>` — new functionality (e.g. `feature/events-list`)
- `fix/<description>` — bug fix (e.g. `fix/navbar-mobile`)
- `chore/<description>` — maintenance, configuration, dependencies
- `docs/<description>` — documentation changes

### 3.2 Commit Messages

Follow the Conventional Commits standard. Examples:

- `feat: add event card component`
- `fix: fix mobile view on navbar`
- `chore: update dependencies`
- `docs: update README with setup instructions`

## 4. Features (Prioritized Order)

There's a lot to work on. Note the prioritization. The list is long in case you want to split up and work on different things in parallel. **Start with priority 1 and work your way down.**

### 4.1 Priority 1: Static Info Pages

This is the first priority and can be deployed without a backend. Many of the pages will eventually become dynamic, but initially we accept that content is edited directly in the code. Use [[ditio.org](https://ditio.org/)](https://ditio.org), [[tihlde.org](https://tihlde.org/)](https://tihlde.org), and [[online.ntnu.no](https://online.ntnu.no/)](https://online.ntnu.no/) as inspiration. It's OK to use placeholder text for design — content can be filled in together with the board.

#### Home page (front page)

| Field | Description |
|---|---|
| **Route** | `/` (logo in navbar, no dedicated menu button) |
| **Content** | Presentation of Ditio as the student association for IT at OsloMet. Logo and visual identity. Encouragement to check out events. |
| **Design** | Visually appealing. Subtle animations are welcome if they're good, but not a requirement. Should give a strong first impression. |

#### Events

| Field | Description |
|---|---|
| **Route** | `/events` |
| **Content** | Overview of academic and social events. Initially static. |
| **Inspiration** | tihlde.org/arrangementer |
| **Phase 2** | Connected to backend with dynamic data (see priority 2). |

#### New Student

| Field | Description |
|---|---|
| **Route** | `/new-student` |
| **Content** | What is a student association? Why should you keep up with Ditio? Practical info for new students. |
| **Target audience** | First-year students who don't know what a student association is. |

#### Contribute

| Field | Description |
|---|---|
| **Route** | `/contribute` |
| **Content** | Info on contributing to the association: general assembly (annual), join committees (contact via email), interest groups, run for the board. |

#### About Us

| Field | Description |
|---|---|
| **Route** | `/about` |
| **Content** | Info about Ditio: who we are, what we do, history, organizational structure. |

#### For Companies

| Field | Description |
|---|---|
| **Route** | `/for-companies` |
| **Content** | Information page aimed at companies. What can Ditio offer? Partnership opportunities. |
| **Contact form** | Form that sends an email to bedrift@ditio.org. Connected to an email backend. |
| **Note** | The form requires backend integration. It can initially be a simple `mailto:` link. |

### 4.2 Priority 2: Dynamic Events (Backend-Dependent)

| Field | Description |
|---|---|
| **Dependency** | The backend group's REST API and Feide OAuth. |
| **CRUD** | Create, read, update, and delete events. Admins only. |
| **Registration** | Depends on what the backend group has built. If the member system isn't ready, a web form can be used for registration temporarily. |
| **Coordination** | Agree on JSON data models with the backend group before development starts. |

### 4.3 Priority 3: Interest Groups (Full-Stack)

This feature is independent of the backend group. The IT committee builds both frontend and backend.

| Field | Description |
|---|---|
| **Functionality** | Full-stack CRUD for interest groups. |
| **Logged-in users** | Can join/leave interest groups and apply to create new ones. |
| **Admins** | Can approve, edit, and delete interest groups. |
| **Note** | There's a lot to consider here. Plan the data model and user flow thoroughly before implementation. |

### 4.4 Priority 4: External Events

| Field | Description |
|---|---|
| **Functionality** | Pages for posting and promoting external events (e.g. from other associations or companies). |
| **Administration** | Admins post them. Consider whether logged-in users should also be able to suggest them. |

### 4.5 Priority 5: Committee Pages (Full-Stack)

| Field | Description |
|---|---|
| **Functionality** | Pages for the committees in Ditio with an application system for joining. |
| **Administration** | Only admins can create, edit, and manage committees and applications. |
| **Independence** | Built independently of the backend group. |

## 5. Deployment

Deployment is completely separated from the day-to-day work of the IT committee and backend group.

- When you want to deploy something that's in `main`, contact the IT lead.
- Deployment is done by creating a `release/x.x.x` branch from `main`.
- This triggers a partially automated deployment pipeline.
- Do not push directly to release branches without clearing it with the IT lead.

## 6. Local Development with Backend

The latest commit on the `main` branch of both frontend and backend is always available on Docker Hub (`ditiocorporate`). To run the whole stack locally:

- In the frontend project there's a `docker-compose` file that starts the backend, PostgreSQL, Redis, and other things needed.
- A corresponding compose file exists in the backend project.
- **Note:** This setup is under development. Contact the IT lead if you run into problems.

## 7. Design and UX

There is no finished design or Figma file. The developers design it themselves, but follow these guidelines:

- Use ditio.org, tihlde.org, and online.ntnu.no as inspiration for layout and user experience.
- Be consistent: agree on colors, typography, and component style before you start.
- Think mobile first — the site must work well on small screens.
- It's OK to make assumptions about design and content. Things can be changed later.
- Recommendation: create a simple style guide (colors, fonts, spacing) early, so everyone works toward the same visual style.
- Animations are not a must. Good, subtle animations are welcome, but don't overdo it. Performance and usability come first.

## 8. Contact and Escalation

Is something unclear? Contact the IT lead at it@ditio.org. Better to ask one time too many than one time too few. For technical questions related to backend integration, contact the backend group directly.