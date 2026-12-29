# Summer Sports Excellence

A summer sports camp web app where students browse classes and instructors, select classes, pay online, and track their enrolments — with separate dashboards for students, instructors, and admins.

This repository contains the client (frontend). It expects a separate backend API for class, user, and payment data, plus a Firebase project for authentication, so it will not run fully end to end from this repo alone.

**Live site:** https://a12-summer-camp.web.app/

## Features

- **Public pages** — Home, Classes, and Instructors pages, with Swiper sliders and scroll / Lottie animations.

- **Authentication** — Firebase login and registration, with private (protected) routes for the dashboard.

- **Student dashboard** — Selected classes, Stripe payment for a class, enrolled classes, and payment history.

- **Instructor dashboard** — Add a class, view my classes, and read class feedback.

- **Admin dashboard** — Manage classes and manage users.

- **Data layer** — TanStack Query for server state, Axios with an interceptor for API calls, and React Hook Form for forms.

## Tech stack

- React 18, built with Vite

- React Router DOM

- Firebase (authentication and hosting — `firebase.json` is included)

- Stripe (`@stripe/react-stripe-js`, `@stripe/stripe-js`) for payments

- TanStack React Query, Axios

- Tailwind CSS with DaisyUI

- Swiper, AOS, React Awesome Reveal, Lottie, React Icons, SweetAlert2

## Setup

```bash
git clone https://github.com/aliashraftamim/summer-sports-excellence-.git
cd summer-sports-excellence-
npm install
npm run dev
```

Then open the local URL Vite prints (by default `http://localhost:5173`).

You will also need your own Firebase project configuration (`src/firebase/firebase.config.js`) and a running backend API for login, classes, and payments to work.

Other scripts:

```bash
npm run build    # production build
npm run preview  # preview the production build
npm run lint     # ESLint
```

## Project structure

```text
src/
├── App.jsx / main.jsx     # app entry
├── Routes/                # route definitions + PrivateRoutes guard
├── Layout/                # main layout
├── Pages/
│   ├── Home/  ClassesPage/  InstructorsPage/
│   ├── Login/  Register/  ErrorPage/
│   └── Dashboard/         # AddClass, MyClasses, SelectedClass, Payment,
│                          # EnrolledClass, PaymentHistory, ManageClasses,
│                          # ManageUser, Feedback, …
├── AuthProvider/          # Firebase auth context
├── firebase/              # Firebase configuration
├── hooks/  Shared/  assets/
```

## Notes

- Demo account credentials are intentionally not published here. Create your own account through the Register page, or seed an admin/instructor in your own backend and Firebase project.
