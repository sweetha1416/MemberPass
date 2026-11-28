# MemberPass – AI-Powered Membership Management

MemberPass is a full-stack membership management platform built for yoga and wellness studios. It streamlines member access, membership purchases, attendance tracking, membership pauses, and member support through an AI assistant.

## Live Demo

**Live application:** https://member-pass.vercel.app/

## Demo Recordings

- [Project Walkthrough](https://drive.google.com/file/d/1X8EM85xqL3ZJMcklig1Sb0HQfZtSEfeX/view?usp=drive_link)
- [AI Assistant Demo](https://drive.google.com/file/d/1fE0dK_WYZGUPuKz4V554H17JqjZujUlv/view?usp=drive_link)

## Demo Test Logins

These seeded demo accounts are provided for testing. The demo password is:

`MemberPass@123`

| Role | Demo Name | Email | Test Scenario |
|---|---|---|---|
| Staff/Admin | MemberPass Staff | `m2.staff@example.com` | QR scanning and attendance audit/check-in logs |
| Active Basic Member | Arun Kumar | `arun1@example.com` | Basic plan with all 8 classes used |
| Active Standard Member | Priya Devi | `priya2@example.com` | Standard plan with 3 of 25 classes used |
| Active Premium Member | Karthik Raj | `karthik3@example.com` | Premium plan with unlimited classes and extended validity |
| Paused Member | Janani R | `janani20@example.com` | Paused Basic membership and pause/resume validation |
| Expired Member | Manoj T | `manoj13@example.com` | Expired Basic membership and access rejection |

> Use these accounts only in the demo environment.

## What It Does

1. **Digital Membership Pass and QR Check-in** – Members receive a digital pass with a unique QR code. Staff can scan the code to validate membership and record attendance. Check-in validation includes duplicate check-in prevention for the same calendar day.
2. **Online Membership Activation** – Members can purchase Basic (₹1,500), Standard (₹3,000), or Premium (₹7,500) plans through Razorpay's test-mode payment flow. Membership activation is handled after payment verification.
3. **Class Quota Enforcement** – Basic members receive 8 classes, Standard members receive 25 classes, and Premium members have unlimited classes. Membership usage is enforced at the database level to help prevent concurrent over-use.
4. **Membership Pause and Expiry Extension** – Eligible members can pause their membership within the supported pause policy. Membership validity is extended to account for the pause period, and class usage is frozen while paused.
5. **AI Membership Assistant** – A contextual assistant helps members understand their membership status, remaining classes, renewal, plan benefits, schedules, and studio policies.

## The AI Feature

MemberPass includes an AI assistant designed to act as a digital concierge for members and studio operators.

- **Personalized membership support:** For authenticated users, the assistant can use membership information to answer questions about class balance, membership validity, and renewal.
- **Plan and policy guidance:** Provides guidance about plans, pricing, class schedules, QR passes, and membership pause policies.
- **Staff support:** Can help draft follow-up messages for members flagged for extended absence.
- **Hybrid architecture:** The backend AI route (`/api/ai/chat`) connects to an external AI service using `AI_SERVICE_URL`.
- **Fallback handling:** When the external service is unavailable or not configured, the Node.js backend uses a deterministic rule-based fallback and can access MongoDB-backed member and pricing information.

The AI service is designed to be decoupled from the main backend, allowing the AI implementation to be changed without redesigning the core membership platform.

## My Stack

- **Frontend:** React, Vite, JavaScript, HTML, CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB, Mongoose
- **AI service:** Python, FastAPI, PyTorch (GRU-based service)
- **Authentication:** JWT
- **Payments:** Razorpay (test mode)
- **QR functionality:** QR generation and camera-based scanning (`html5-qrcode`)
- **Other tools:** Git, GitHub, Vercel

## Main Design Choices

- **Separate frontend, backend, and AI service:** Keeps the web interface, membership APIs, and AI logic independently maintainable.
- **JWT authentication:** Secures authenticated member workflows.
- **Database-level usage safeguards:** Uses guarded atomic updates to protect class quota enforcement from concurrent requests.
- **QR-based attendance:** Makes member check-in quick while allowing staff to validate membership status.
- **Payment verification:** Uses Razorpay's test-mode integration and verification flow before membership activation.
- **AI fallback:** Keeps basic assistant functionality available if the external AI service cannot be reached.
- **Demo seed data:** Provides representative member states for development and demonstration.

## How to Run It Locally

The frontend and backend are run separately from their own directories.

### 1. Backend

```bash
cd backend
npm install
npm run dev
```

### 2. Frontend

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Use the frontend development URL printed by Vite in the terminal. Configure the frontend and backend environment variables before running the application.

## Settings

Configure environment variables in the relevant service `.env` files. Do not commit secrets.

### Backend environment

Common configuration names used by the backend may include:

PORT=5000
MONGO_URI=mongodb+srv://santhisidhu2303_db_user:1234@cluster0.brnu1qg.mongodb.net/
JWT_SECRET=replace_with_a_long_random_secret
NODE_ENV=development

RAZORPAY_KEY_ID=rzp_test_TzHrcNgrnxRfSr
RAZORPAY_KEY_SECRET=0b21dzvqnAp76UqOXxbWwsai
FRONTEND_URL=https://member-pass.vercel.app/

### Frontend environment

VITE_API_URL=https://memberpass.onrender.com/api 

> Check the environment files and deployment configuration in your checkout for the exact variables required by the current version. Never publish secret values.

## How to Run Tests and Checks

Frontend checks:

```bash
npm --prefix frontend run lint
npm --prefix frontend run build
```

The frontend lint and production build have been run successfully during project verification.

Backend JavaScript syntax checks were also performed during development. The backend package currently contains a placeholder `npm test` script, so a comprehensive automated backend test suite is not claimed here.

## Made-up Data

The demo accounts and member scenarios listed in the **Demo Test Logins** section are demonstration data, not real member records. They represent different membership states for testing and presentation.

## What Works

### Fully working

- Member authentication and role-based workflows
- Membership plan and member dashboard workflows
- QR pass generation and camera-based staff scanning
- Membership status validation and check-in logging
- Duplicate daily check-in prevention
- Membership class-quota handling for plan limits
- Membership pause/resume workflow and expiry adjustment
- Razorpay test-mode payment flow and payment verification integration
- Contextual AI assistant with backend fallback handling
- Seeded demo accounts for representative membership states

### Partly done

- Payment processing is configured for Razorpay test mode; live payment processing requires production credentials and deployment configuration.
- AI responses depend on the configured external AI service when available; fallback responses are provided by the backend.

### Skipped

- A comprehensive automated backend test suite.
- Production payment processing with live Razorpay credentials.

## What I Would Do Differently With More Time

- Expand automated unit, integration, and end-to-end test coverage.
- Improve AI assistant evaluation, monitoring, and response quality.
- Add richer membership analytics and reporting.
- Continue optimizing performance, accessibility, and responsive experience across devices.
- Strengthen production monitoring, security review, and deployment workflows.
