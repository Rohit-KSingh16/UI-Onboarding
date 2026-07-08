# IGEN UI News Platform

Frontend implementation of the **IGEN UI News Platform** built using **Astro**. This project contains the authentication flow and UI screens for the IGEN platform.

---

## Tech Stack

- Astro
- HTML5
- CSS3
- JavaScript
- JSON-based data
- Responsive Design

---

## Prerequisites

Before running the project, make sure you have:

- Node.js (v18 or later recommended)
- npm

Check installation:

```bash
node -v
npm -v
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/unshah001/IGEN-UI-News.git
```

Go to the project directory:

```bash
cd IGEN-UI-News
```

Install dependencies:

```bash
npm install
```

---

## Running the Project

Start the development server:

```bash
npm run dev
```

The application will be available at:

```
http://localhost:4321
```

---

# Available Pages

## Authentication

| Page | URL |
|------|-----|
| Login | http://localhost:4321/login |
| Forgot Password | http://localhost:4321/forgot-password |
| Check Your Email | http://localhost:4321/check-your-email |
| Reset Password | http://localhost:4321/reset-password |
| Password Reset Success | http://localhost:4321/password-reset-success |
| Sign Up | http://localhost:4321/signup |
| Verify Email | http://localhost:4321/verify-email |

---

## User Preferences

| Page | URL |
|------|-----|
| Sector Selection | http://localhost:4321/sector-selection |
| Country Selection | http://localhost:4321/country-selection |
| Priority Entities | http://localhost:4321/priority-entities |

---

## Main Application

| Page | URL |
|------|-----|
| Profile | http://localhost:4321/profile |
| News | http://localhost:4321/news |
| Authority | http://localhost:4321/authority |
| Events | http://localhost:4321/event |
| Messaging | http://localhost:4321/messaging |

---

## Project Structure

```
src/
│
├── assets/
├── components/
├── data/
├── layouts/
├── pages/
├── styles/
│
public/
package.json
astro.config.mjs
README.md
```

---

## Build for Production

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

## Notes

- The project is built using Astro.
- Pages are component-based and reusable.
- Styling is organized into separate CSS files.
- Static assets are stored inside the `src/assets` directory.

---

## Developed By

**Rohit Kumar Singh**
