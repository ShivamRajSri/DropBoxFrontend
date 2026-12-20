# 📦 Smart DropBox — IoT Parcel Box with Remote Unlock

A smart parcel drop box that lets delivery partners request access and lets the owner unlock it **remotely, in real time**. The box is controlled by an **ESP32**, the web app is built with **React + TypeScript**, the API with **Express + TypeScript**, and live status sync is powered by **Firebase Firestore**.

> No more missed deliveries or porch theft — the courier requests, you approve, the box opens.

---

## ✨ Features

- 🚚 **Delivery portal** — courier creates a package entry, requests unlock and marks it delivered
- 🏠 **Customer dashboard** — see every parcel and its status update **live** (no refresh)
- 🔓 **Remote unlock / lock** — one click sends the command to the ESP32 lock
- 🔔 **Instant notifications** — toast alerts when a parcel is delivered or a delivery fails
- 🔐 **Authentication** — signup / login with bcrypt-hashed passwords and JWT
- 🔁 **Package lifecycle tracking** — `requested → pending_unlock → unlocked → delivered → collected`
- 🛡️ **Fault tolerant** — the API keeps working even if the ESP32 is offline

---

## 🏗️ Architecture

```
 Delivery Person (React /delivery)        Customer (React /)
          │  REST                             │  REST (unlock)      ▲
          ▼                                   ▼                     │ onSnapshot
 ┌─────────────────────────────────────────────────┐                │ (real-time)
 │            Express API  (:3000)                 │                │
 │   /api/auth  → bcrypt + JWT                     │                │
 │   /api/packages → lifecycle + device trigger    │                │
 └───────────┬─────────────────────────┬───────────┘                │
             │ firebase-admin          │ HTTP POST /open            │
             ▼                         ▼                            │
     Firebase Firestore  ───────────────────────────────────────────┘
     (users, packages)            ESP32 → Lock (servo / solenoid)
```

**Design principle:** all *writes* go through the backend (validation, admin credentials, hardware access); the customer's *reads* come straight from Firestore for real-time updates without a WebSocket server.

### Delivery flow

1. Courier creates a package → status `requested`
2. Courier taps **Request Unlock** → status `pending_unlock`
3. Customer's dashboard updates instantly and shows an **Unlock** button
4. Customer unlocks → backend sets `unlocked` and calls the ESP32 `/open` endpoint
5. Parcel goes in, courier marks **Delivered** → customer gets a notification
6. Customer collects the parcel → status `collected`

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), React Router v6, Axios, Framer Motion |
| Backend | Node.js, Express 5, TypeScript, ts-node-dev |
| Database | Firebase Firestore (Admin SDK on server, Web SDK listener on client) |
| Auth | bcryptjs, JSON Web Tokens |
| Hardware | ESP32 (Wi-Fi), lock actuator (servo / solenoid via relay) |

### Why Firebase Firestore?
- **Real-time listeners** (`onSnapshot`) give live status updates out of the box — no Socket.IO server to build or host
- **Serverless & managed** — no database to install, patch or scale
- **Schemaless** — fields could evolve quickly during prototyping
- **Free tier + ecosystem** — Auth, Cloud Functions and push notifications (FCM) are available for scaling

---

## 📁 Project Structure

```
DropBoxBackend/
└── src/
    ├── index.ts            # Express app, middleware, route mounting
    ├── firebase.ts         # Firebase Admin initialisation
    ├── routes/
    │   ├── auth.ts         # /signup, /login
    │   └── packages.ts     # package lifecycle + ESP32 trigger
    └── models/
        ├── User.ts
        └── Package.ts

DropBoxFrontend/
└── src/
    ├── App.tsx             # routes
    ├── firebaseClient.ts   # Firebase Web SDK config
    ├── components/
    │   ├── Navigation.tsx
    │   ├── Protectroute.tsx
    │   └── ui/             # shadcn/ui components
    └── pages/
        ├── Login.tsx
        ├── Signup.tsx
        ├── UserPage.tsx    # customer dashboard (real-time)
        └── DeliveryPage.tsx
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- A Firebase project with **Firestore** enabled
- An ESP32 on the same network as the backend (optional for UI testing)

### 1. Clone the repositories

```bash
git clone https://github.com/ShivamRajSri/DropBoxBackendpart48.git
git clone https://github.com/ShivamRajSri/DropBoxFrontend.git
```

### 2. Backend setup

```bash
cd DropBoxBackendpart48
npm install
```

1. In Firebase Console → **Project settings → Service accounts → Generate new private key**
2. Save it as `src/FireBase/ServiceAccountKey.json` (⚠️ never commit this file — add it to `.gitignore`)
3. Create a `.env` file:

```env
PORT=3000
JWT_SECRET=your_long_random_secret
ESP32_URL=http://<esp32-ip>/open
```

4. Start the server:

```bash
npx ts-node-dev src/index.ts
```

The API runs at `http://localhost:3000`.

### 3. Frontend setup

```bash
cd DropBoxFrontend
npm install
```

Update `src/firebaseClient.ts` with your Firebase web config, and point the API base URL to your backend. Then:

```bash
npm run dev
```

Open the URL shown by Vite (e.g. `http://localhost:8080`).

### 4. ESP32 setup
Flash the ESP32 with a sketch that:
1. Connects to your Wi-Fi
2. Runs an HTTP server with an `/open` route
3. Drives the lock GPIO (relay / servo) when `/open` is called, then relocks after a few seconds

Put the ESP32's IP address in `ESP32_URL`.

---

## 📡 API Reference

### Auth — `/api/auth`

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/signup` | `{ name, email, password }` | Register a user (password hashed with bcrypt) |
| POST | `/login` | `{ email, password }` | Returns `{ token }` (JWT, 1h expiry) |

### Packages — `/api/packages`

| Method | Endpoint | Caller | Description |
|---|---|---|---|
| GET | `/:userId` | Courier / Customer | List packages for a user |
| POST | `/` | Courier | Create package `{ trackingNumber, description }` |
| PUT | `/:id/request-unlock` | Courier | Status → `pending_unlock` |
| PUT | `/:id/unlock` | Customer | Status → `unlocked`, triggers ESP32 |
| PUT | `/:id/mark-delivered` | Courier | Status → `delivered` |
| PUT | `/:id/mark-collected` | Customer | Status → `collected` |

### Package document (Firestore)

```json
{
  "userId": "demouser123",
  "boxId": "box001",
  "trackingNumber": "TRK123456",
  "description": "Amazon parcel",
  "status": "pending_unlock",
  "unlockRequested": true,
  "createdAt": "2026-12-21T10:00:00.000Z"
}
```

---

## ⚠️ Current Limitations (Prototype)

- Single demo user and box (`demouser123`, `box001`) are hardcoded
- Package routes are not yet protected by JWT middleware
- ESP32 is reached via a local IP over plain HTTP — works only on the same network
- Box status is updated without hardware confirmation (no door sensor yet)

---

## 🛣️ Roadmap — Scaling to Real-World Use

- [ ] **Multi-user, multi-box** data model (`users`, `boxes`, `packages`, `audit_logs`)
- [ ] **Firebase Authentication** (phone OTP) + role-based access (customer / courier / admin)
- [ ] **Firestore security rules** so users only see their own parcels
- [ ] **One-time OTP / QR code per delivery** for courier access
- [ ] **MQTT** (AWS IoT / HiveMQ / EMQX) instead of LAN HTTP — works behind home routers
- [ ] **Device acknowledgement + reed switch** — mark unlocked only when the door really opens
- [ ] **Auto-relock**, battery backup and mechanical override
- [ ] **Push notifications** with Firebase Cloud Messaging
- [ ] **Courier API webhooks** to auto-create packages when orders ship
- [ ] Deployment on **Cloud Run** with CI/CD, monitoring and tests

---

## 👤 Author

**Shivam Raj Srivastav**
- GitHub: [@ShivamRajSri](https://github.com/ShivamRajSri)

---

## 📄 License

This project is licensed under the ISC License.
