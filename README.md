# 💈 BlockHouse

> A barbershop & salon management system built as **three independent clients** that all talk to **one shared REST API**.
>
> One backend. Two frontends. Zero lock-in.

<div align="center">

![Backend](https://img.shields.io/badge/backend-Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Web](https://img.shields.io/badge/web-React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Desktop](https://img.shields.io/badge/desktop-WPF_.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)
![License](https://img.shields.io/badge/license-private-lightgrey?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Repositories](#-repositories)
- [Architecture](#-architecture)
- [Key Features](#-key-features)
- [Getting Started](#-getting-started)
  - [1. Backend (required)](#1-backend-required)
  - [2a. Web App](#2a-web-app)
  - [2b. Desktop App (Windows)](#2b-desktop-app-windows)
- [Requirements](#-requirements)
- [API Reference](#-api-reference)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧭 Overview

**BlockHouse** is a lightweight management platform tailored for barbershops and salons. It handles day-to-day operations — employees, services, orders, and revenue analytics — through **three independent clients** that all consume the same backend API:

| Client | Platform | Best for |
|---|---|---|
| 🌐 **blockhouse-web** | Browser (React micro-frontend) | Reception desk, multi-user, anywhere with a browser |
| 🖥️ **BlockHouse_FE** | Windows desktop (WPF) | Front counter kiosk, offline-first feel, native look-and-feel |

Either client can be used standalone — pick the one that fits your shop, or run both side-by-side.

---

## 📦 Repositories

| Repository | Role | Tech Stack |
|---|---|---|
| [**BlockHouse_BE**](https://github.com/vngson/BlockHouse_BE/tree/dev) | 🔌 Backend REST API | Python · Flask · Flask-SQLAlchemy (SQLite) · Marshmallow |
| [**blockhouse-web**](https://github.com/vngson/blockhouse-web/tree/dev) | 🌐 Web app | React 18 · TypeScript · Webpack 5 Module Federation · MUI |
| [**BlockHouse_FE**](https://github.com/vngson/BlockHouse_FE/tree/dev) | 🖥️ Desktop app | WPF · .NET 8 · MVVM · Material Design in XAML |

> 💡 Both clients call the **same** backend at `http://localhost:5000` — switching between them is just opening a different app.

---

## 🏗️ Architecture

```
                       ┌──────────────────────────┐
                       │       BlockHouse_BE      │
                       │     Flask REST API       │
                       │   http://localhost:5000  │
                       │      /api/v1/*           │
                       └────────────┬─────────────┘
                                    │
                  ┌─────────────────┴─────────────────┐
                  │                                   │
        ┌─────────▼──────────┐             ┌──────────▼──────────┐
        │   blockhouse-web   │             │    BlockHouse_FE    │
        │  React + Module    │             │   WPF (.NET 8)      │
        │  Federation        │             │   auto-launches     │
        │  (micro-FE)        │             │   BE app.exe        │
        └────────────────────┘             └─────────────────────┘
           Browser-based                        Windows-native
```

**Design principles:**
- 🎯 **Single source of truth** — all data lives in the backend; clients are stateless views.
- 🔌 **Contract-first** — clients depend only on the REST API surface, not on each other.
- 🧱 **Independent deploys** — each repo has its own release cadence and can be replaced without touching the others.

---

## ✨ Key Features

| Module | Capabilities |
|---|---|
| 📊 **Dashboard** | Revenue overview · Monthly trend charts · Employee ranking |
| 👥 **Employees** | Create / edit · Search · Toggle active status |
| 💇 **Services** | Full CRUD · Pricing · Search |
| 🧾 **Orders & Revenue** | Create / edit / delete orders · Filter by date, employee, or month |

---

## 🚀 Getting Started

You only need **one** of the two frontends — pick whichever fits your workflow. The **backend must run first** so either client has something to talk to.

### 1. Backend (required)

```bash
git clone -b dev https://github.com/vngson/BlockHouse_BE.git
cd BlockHouse_BE

# Create & activate a virtual environment
python -m venv venv
venv\Scripts\activate           # Windows
# source venv/bin/activate      # Linux / macOS

# Install dependencies
pip install -r requirements.txt

# Run the API server
python app.py
```

✅ Server is now live at **`http://localhost:5000`**.

---

### 2a. Web App

```bash
git clone -b dev https://github.com/vngson/blockhouse-web.git
cd blockhouse-web

npm install
cp packages/shared-lib/.env.example packages/shared-lib/.env
npm start
```

🌐 Open **`http://localhost:3000`** in your browser.

---

### 2b. Desktop App (Windows)

```bash
git clone -b dev https://github.com/vngson/BlockHouse_FE.git
```

1. Open `BlockHouse.sln` in **Visual Studio 2022** (17.10+).
2. Restore NuGet packages.
3. Build & run.

> 🎁 The desktop app **auto-launches** the backend (`app.exe`) on startup — no manual server boot needed for the desktop-only flow.

---

## 🧰 Requirements

| Component | Minimum Requirements |
|---|---|
| 🔌 **BlockHouse_BE** | Python 3.x |
| 🌐 **blockhouse-web** | Node.js 18+ · npm 9+ |
| 🖥️ **BlockHouse_FE** | Visual Studio 2022 (17.10+) · .NET 8.0 SDK · Windows 10/11 |

---

## 🔌 API Reference

**Base URL:** `http://localhost:5000/api/v1`

### Standard Response Envelope

Every endpoint returns the same JSON shape — predictable, easy to parse, and contract-friendly:

```json
{
  "data": "<payload>",
  "message": "<human-readable message>",
  "status": 200
}
```

### Endpoint Groups

| Group | Purpose |
|---|---|
| `health` | Liveness & readiness probes |
| `employees` | Employee CRUD & status toggling |
| `services` | Service catalog management |
| `orders` | Order lifecycle & history |
| `dashboard` | Aggregated revenue & analytics |

📘 Full endpoint reference (parameters, payloads, error codes) lives in [`API_DOCS.md`](https://github.com/vngson/BlockHouse_BE) inside the backend repository.

---

## 🗺️ Roadmap

- [ ] 🔐 Authentication & role-based access (owner / employee)
- [ ] 📅 Appointment scheduling
- [ ] 💳 Payment integration
- [ ] 📱 Mobile companion app
- [ ] 🌗 Dark mode for the web client
- [ ] 📤 CSV / Excel export for orders & revenue

---

## 🤝 Contributing

This is currently a **private** project. Contribution guidelines will land here once the project is opened up to external collaborators.

---

## 📄 License

Private — all rights reserved.