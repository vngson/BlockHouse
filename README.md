# BlockHouse

A barbershop/salon management system made of 3 independent components (web, desktop, backend) sharing a single REST API.

## Repos

| Repo | Description | Tech stack |
|---|---|---|
| [BlockHouse_BE](https://github.com/vngson/BlockHouse_BE/tree/dev) | Backend API | Python, Flask, Flask-SQLAlchemy (SQLite), Marshmallow |
| [blockhouse-web](https://github.com/vngson/blockhouse-web/tree/dev) | Web app (browser-based management) | React 18, TypeScript, Webpack 5 Module Federation, MUI |
| [BlockHouse_FE](https://github.com/vngson/BlockHouse_FE/tree/dev) | Desktop app (Windows) | WPF, .NET 8, MVVM, Material Design in XAML |

> Both `blockhouse-web` and `BlockHouse_FE` call the same `BlockHouse_BE` backend via REST API at `http://localhost:5000`.

## Architecture overview

```
                ┌───────────────────────┐
                │     BlockHouse_BE     │
                │   Flask REST API      │
                │  http://localhost:5000│
                └───────────┬───────────┘
                            │ /api/v1/*
            ┌───────────────┴───────────────┐
            │                                │
┌───────────▼───────────┐      ┌─────────────▼─────────────┐
│     blockhouse-web     │      │       BlockHouse_FE        │
│  React + Module        │      │   WPF Desktop (.NET 8)     │
│  Federation (micro-FE) │      │   auto-launches BE app.exe │
└─────────────────────────┘      └─────────────────────────┘
```

## Key Features

- **Dashboard**: revenue overview, monthly charts, employee ranking
- **Employee management**: create/edit, search, toggle active status
- **Service management**: CRUD services, pricing, search
- **Order / revenue management**: create/edit/delete orders, filter by date, by employee, by month

## Getting Started

### 1. Backend (required, run this first)

```bash
git clone -b dev https://github.com/vngson/BlockHouse_BE.git
cd BlockHouse_BE

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS

pip install -r requirements.txt
python app.py
```

Server runs at `http://localhost:5000`.

### 2a. Web app

```bash
git clone -b dev https://github.com/vngson/blockhouse-web.git
cd blockhouse-web
npm install
cp packages/shared-lib/.env.example packages/shared-lib/.env
npm start
```

Open `http://localhost:3000`.

### 2b. Desktop app (Windows)

```bash
git clone -b dev https://github.com/vngson/BlockHouse_FE.git
```

Open `BlockHouse.sln` in Visual Studio 2022 (.NET 8 SDK), restore NuGet packages, then build & run. The app automatically launches the backend (`app.exe`) on startup.

## Requirements

| Component | Requirements |
|---|---|
| BlockHouse_BE | Python 3.x |
| blockhouse-web | Node.js 18+, npm 9+ |
| BlockHouse_FE | Visual Studio 2022 (17.10+), .NET 8.0 SDK, Windows |

## API

Base URL: `http://localhost:5000/api/v1`

Standard response format:

```json
{
  "data": "<data>",
  "message": "<message>",
  "status": 200
}
```

Main endpoint groups: `health`, `employees`, `services`, `orders`, `dashboard`. See `API_DOCS.md` in the `BlockHouse_BE` repo for full details.

## License

Private