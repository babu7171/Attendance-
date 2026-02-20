# AttendX — IT Workforce Attendance System
### Production-Grade Full Stack Application | React + Node.js

---

## 📦 Project Structure

```
attendance-system/
├── backend/                    # Node.js + Express REST API
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── authController.js       # Login, logout, /me
│   │   │   ├── attendanceController.js # Mark, bulk mark, history
│   │   │   ├── employeeController.js   # CRUD operations
│   │   │   └── reportsController.js    # Analytics + CSV export
│   │   ├── middleware/
│   │   │   ├── auth.js                 # JWT verify + RBAC
│   │   │   └── errorHandler.js         # Global error handling
│   │   ├── routes/
│   │   │   └── index.js                # All API routes
│   │   ├── db.js                       # In-memory data store + seeder
│   │   └── server.js                   # Express app entry point
│   ├── .env.example
│   └── package.json
│
└── frontend/                   # React 18 SPA
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── auth/
    │   │   │   └── Login.js            # Login page with JWT
    │   │   ├── dashboard/
    │   │   │   └── Dashboard.js        # KPIs, charts, dept summary
    │   │   ├── attendance/
    │   │   │   └── AttendancePage.js   # Mark attendance table
    │   │   ├── employees/
    │   │   │   └── EmployeesPage.js    # Employee CRUD grid
    │   │   ├── reports/
    │   │   │   └── ReportsPage.js      # Reports + CSV export
    │   │   └── shared/
    │   │       ├── Layout.js           # Sidebar navigation
    │   │       └── ProtectedRoute.js   # Auth guard
    │   ├── context/
    │   │   └── AuthContext.js          # Global auth state
    │   ├── services/
    │   │   └── api.js                  # Axios client + interceptors
    │   ├── App.js                      # Router setup
    │   ├── index.js                    # React entry point
    │   └── index.css                   # Global styles
    └── package.json
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm 8+

### 1. Setup Backend

```bash
cd attendance-system/backend

# Install dependencies
npm install

# Copy env file and configure
cp .env.example .env
# Edit .env — change JWT_SECRET in production!

# Start development server
npm run dev
# → API running at http://localhost:5000
```

### 2. Setup Frontend

```bash
cd attendance-system/frontend

# Install dependencies
npm install

# Start development server
npm start
# → App running at http://localhost:3000
```

### 3. Login

| Role    | Username  | Password     | Access                              |
|---------|-----------|--------------|-------------------------------------|
| Admin   | admin     | Admin@123    | Full access — CRUD + delete         |
| Manager | manager   | Manager@123  | Mark attendance, add/edit employees |

---

## 🔐 Authentication & Security

- **JWT Bearer tokens** — 8-hour expiry, auto-redirect on expiry
- **bcrypt password hashing** — cost factor 12
- **Rate limiting** — 200 req/15min global; 10 login attempts/15min
- **Helmet.js** — Security headers (CSP, HSTS, etc.)
- **CORS** — Configured per origin
- **Role-Based Access Control (RBAC)**:
  - `admin` — full access
  - `manager` — mark attendance, manage employees (no delete)
  - `employee` — view only (extend as needed)

---

## 📡 API Reference

### Authentication
| Method | Endpoint         | Auth | Description       |
|--------|-----------------|------|-------------------|
| POST   | /api/auth/login | ✗    | Login, get JWT    |
| GET    | /api/auth/me    | ✓    | Current user info |
| POST   | /api/auth/logout| ✓    | Logout            |

### Employees
| Method | Endpoint              | Role    | Description     |
|--------|-----------------------|---------|-----------------|
| GET    | /api/employees        | any     | List employees  |
| GET    | /api/employees/:id    | any     | Single employee |
| POST   | /api/employees        | manager | Create employee |
| PUT    | /api/employees/:id    | manager | Update employee |
| DELETE | /api/employees/:id    | admin   | Delete employee |

**Query params (GET /employees):** `?search=name&department=Engineering&status=active`

### Attendance
| Method | Endpoint                     | Role    | Description           |
|--------|------------------------------|---------|-----------------------|
| GET    | /api/attendance              | any     | Get attendance by date|
| POST   | /api/attendance/mark         | manager | Mark single employee  |
| POST   | /api/attendance/bulk         | manager | Bulk mark attendance  |
| GET    | /api/attendance/employee/:id | any     | Employee history      |

**Query params (GET /attendance):** `?date=2024-01-15&department=Engineering`

**Status values:** `present` | `absent` | `late` | `wfh`

### Reports
| Method | Endpoint                    | Description            |
|--------|-----------------------------|------------------------|
| GET    | /api/reports/dashboard      | KPIs + charts data     |
| GET    | /api/reports/employee       | Per-employee report    |
| GET    | /api/reports/department     | Per-department report  |
| GET    | /api/reports/export/csv     | Download CSV file      |
| GET    | /api/reports/export/json    | JSON export            |

**Query params (reports):** `?startDate=2024-01-01&endDate=2024-01-31&department=Engineering`

---

## ✨ Features

### Dashboard
- Live attendance rate with animated gauge ring
- Present / Absent / Late / WFH counts
- 7-day attendance trend area chart (Recharts)
- Department-wise bar chart
- Attendance summary table with mini progress bars

### Attendance Register
- Date picker — view/mark any past date
- Department filter
- Search by employee name or ID
- P / A / L / W quick toggle buttons per employee
- Bulk "Mark All Present" action
- Unsaved changes counter + Save button
- Visual highlight for modified rows

### Employee Management
- Card grid layout with today's status badge
- Add / Edit modal with form validation
- Department filter + search
- Role-based delete (admin only)
- Department tag + Employee ID display

### Reports & Analytics
- Date range selector (default: last 30 days)
- KPI cards: avg attendance, perfect attendance, low attendance count
- Department attendance % bar chart + pie chart
- Full employee report table with progress bars
- Color-coded attendance: green ≥85%, orange 70–84%, red <70%
- One-click CSV export (authenticated download)

---

## 🗄️ Database — Switching to PostgreSQL

The `db.js` uses an in-memory store for zero-setup development.
For production, replace with PostgreSQL using Prisma:

```bash
npm install prisma @prisma/client
npx prisma init
```

**schema.prisma:**
```prisma
model Employee {
  id         String       @id @default(uuid())
  empId      String       @unique
  name       String
  email      String       @unique
  department String
  role       String
  phone      String?
  joinDate   DateTime
  status     String       @default("active")
  attendance Attendance[]
  createdAt  DateTime     @default(now())
}

model Attendance {
  id         String   @id @default(uuid())
  employee   Employee @relation(fields: [employeeId], references: [id])
  employeeId String
  date       DateTime
  status     String   // present | absent | late | wfh
  checkIn    String?
  checkOut   String?
  note       String?
  markedBy   String
  createdAt  DateTime @default(now())
  @@unique([employeeId, date])
}
```

---

## 🚢 Production Deployment

### Backend (Node.js)
```bash
# Set environment variables
NODE_ENV=production
JWT_SECRET=<strong-random-64-char-secret>
CORS_ORIGIN=https://your-frontend-domain.com

# Start with PM2
npm install -g pm2
pm2 start src/server.js --name attendx-api
pm2 startup && pm2 save
```

### Frontend (React)
```bash
npm run build
# Deploy /build folder to:
# - Nginx / Apache
# - Vercel / Netlify
# - AWS S3 + CloudFront
```

### Nginx config (reverse proxy):
```nginx
server {
    listen 80;
    server_name your-domain.com;

    # React app
    location / {
        root /var/www/attendx/build;
        try_files $uri $uri/ /index.html;
    }

    # API proxy
    location /api {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 🔧 Environment Variables

```env
# Backend .env
PORT=5000
NODE_ENV=production
JWT_SECRET=change-this-to-64-char-random-string
JWT_EXPIRES_IN=8h
CORS_ORIGIN=http://localhost:3000
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX=200
COMPANY_NAME=TechCorp IT Solutions
```

```env
# Frontend .env
REACT_APP_API_URL=/api
```

---

## 📊 Tech Stack

| Layer     | Technology                              |
|-----------|----------------------------------------|
| Frontend  | React 18, React Router v6, Recharts    |
| Auth      | JWT + bcrypt, Axios interceptors        |
| Backend   | Node.js, Express 4                      |
| Security  | Helmet, CORS, Rate-limiting, RBAC       |
| Charts    | Recharts (AreaChart, BarChart, PieChart)|
| Toast     | react-hot-toast                         |
| Database  | In-memory (swap to PostgreSQL/MySQL)    |

---

## 📝 License

MIT — Free to use and modify for your organization.

---

> Built for IT teams. Production-ready architecture.
> Swap the in-memory DB for PostgreSQL to go live in minutes.
