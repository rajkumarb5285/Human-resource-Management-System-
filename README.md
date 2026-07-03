# 🏢 HRMS Pro — Enterprise Human Resource Management System

![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Hosting-FFCA28?logo=firebase&logoColor=black)
![MUI](https://img.shields.io/badge/Material_UI-5.x-007FFF?logo=mui&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

> A full-featured, role-based Enterprise HRMS web application with 10 integrated modules, strict role-based access control (RBAC), Zod form validation, and Firebase deployment.

🌐 **Live Demo**: [https://hrmsproject-27c58.web.app](https://hrmsproject-27c58.web.app)

---

## ✨ Features

### 📊 10 Integrated Modules

| Module | Description |
|:---|:---|
| **Dashboard** | Executive KPI overview with role-scoped stats, quick operation shortcuts, and recent activity feed |
| **Employees** | Full employee directory with Add/Edit/Delete CRUD, personal profile cards, salary & bank details |
| **Departments** | Department management with head assignment, budget tracking, and employee counts |
| **Leave Requests** | Leave application workflow with multi-type support (Annual, Sick, Personal, Maternity, etc.) and approval pipeline |
| **Payroll** | Monthly payroll processing with salary breakdown (base, allowances, deductions, net pay) |
| **Performance** | Performance review system with 5-point rating scale and review period tracking |
| **Reports & Analytics** | Visual analytics and workforce reports |
| **Audit Logs** | Comprehensive activity logging for compliance and security tracking |
| **Settings** | System configuration, profile management, and preferences |
| **Authentication** | Secure login/register with role-based session management |

---

### 🔒 Role-Based Access Control (RBAC)

The application enforces **strict hierarchical role-based access control** with 4 distinct roles:

| Role | Data Access | Permissions | Role Switcher |
|:---|:---|:---|:---|
| **Admin** | Whole company data across all modules | Full CRUD (Add/Edit/Delete) on all resources | Can switch to: Admin, HR, Manager, Employee |
| **HR** | Workforce employee data & HR domain content | Full CRUD on employees, departments, payroll | Can switch to: HR, Manager, Employee |
| **Manager** | Only team employees in assigned department | View team data, conduct reviews, approve leaves | Can switch to: Manager, Employee |
| **Employee** | Only own personal profile & records | View own data, apply leave, view payslips | Locked (no dropdown, no escalation) |

#### 🛡️ Security Features
- **Role Escalation Prevention**: `originalRole` tracks the user's actual role at login. `switchDemoRole()` blocks any attempt to escalate privileges beyond the user's original role.
- **Locked Employee Pill**: Employee accounts have a static, unclickable role indicator — no dropdown menu is rendered.
- **Hidden UI Controls**: Add Employee button, Edit/Delete action icons are completely hidden for unauthorized roles.
- **Dedicated Employee Profile**: Employees see a personal profile card instead of the workforce directory table.

---

### ✅ Form Data Validation

All forms use **Zod schema validation** with `react-hook-form` integration:
- Required field enforcement with descriptive error messages
- Email format validation
- Non-negative number constraints on budgets, salaries, and allowances
- Instant inline helper text feedback on every input field

---

## 🛠️ Tech Stack

| Technology | Purpose |
|:---|:---|
| **React 18** | UI component library |
| **TypeScript** | Type-safe development |
| **Vite** | Build tool & dev server |
| **Material UI (MUI) v5** | Design system & component library |
| **Lucide React** | Icon library |
| **React Router v6** | Client-side routing & navigation |
| **React Hook Form** | Form state management |
| **Zod** | Schema validation |
| **DOMPurify** | XSS protection & HTML sanitization |
| **Firebase Hosting** | Production deployment |
| **Firebase Auth** | Authentication (optional) |
| **Firestore** | Cloud database (optional) |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** >= 18.x
- **npm** >= 9.x

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/HRMS-system.git
cd HRMS-system

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:5173`.

### Environment Variables (Optional)

Copy `.env.example` to `.env` and configure Firebase credentials for cloud features:

```bash
cp .env.example .env
```

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

> **Note**: The app works fully without Firebase credentials using a built-in mock service with localStorage persistence.

---

## 📦 Build & Deploy

### Production Build

```bash
npm run build
```

Output is generated in the `dist/` directory.

### Deploy to Firebase Hosting

```bash
# Login to Firebase
npx firebase-tools login

# Deploy
npx firebase-tools deploy --only hosting,firestore
```

---

## 📁 Project Structure

```
HRMS-system/
├── public/                    # Static assets
├── src/
│   ├── components/
│   │   ├── common/            # Reusable components (StatCard, StatusChip, ConfirmDialog)
│   │   └── layout/            # Layout components (Sidebar, Header, MainLayout)
│   ├── config/
│   │   └── firebase.ts        # Firebase configuration
│   ├── context/
│   │   ├── AuthContext.tsx     # Authentication & role management
│   │   ├── ThemeContext.tsx    # Dark/light theme provider
│   │   └── ToastContext.tsx    # Toast notification provider
│   ├── features/
│   │   ├── auth/              # Login & Register pages
│   │   ├── dashboard/         # Admin dashboard with KPIs
│   │   ├── employees/         # Employee list, modal, detail drawer
│   │   ├── departments/       # Department management
│   │   ├── leave/             # Leave request management
│   │   ├── payroll/           # Payroll processing
│   │   ├── performance/       # Performance reviews
│   │   ├── reports/           # Reports & analytics
│   │   ├── audit/             # Audit log viewer
│   │   └── settings/          # System settings
│   ├── mock/
│   │   ├── mockData.ts        # Initial data definitions
│   │   └── mockService.ts     # localStorage-based CRUD service
│   ├── types/
│   │   └── index.ts           # TypeScript interfaces & types
│   ├── App.tsx                # Root app with routing
│   └── main.tsx               # Entry point
├── firebase.json              # Firebase hosting & firestore config
├── firestore.rules            # Firestore security rules
├── vite.config.ts             # Vite build configuration
├── tsconfig.json              # TypeScript configuration
└── package.json               # Dependencies & scripts
```

---

## 🎨 Design Highlights

- **Modern Dark/Light Theme** toggle with smooth transitions
- **Glassmorphism** effects on cards and panels
- **Gradient banners** with animated backgrounds
- **Responsive layout** optimized for desktop, tablet, and mobile
- **Micro-animations** on hover and interaction states
- **Professional typography** using system fonts and MUI theme
- **Status chips** with color-coded indicators (Active, On Leave, Pending, etc.)

---

## 📋 Available Scripts

| Script | Description |
|:---|:---|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint/OxLint checks |
| `npm run test` | Run Vitest unit tests |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Rajkumar Pandey**

- 🌐 Live Demo: [https://hrmsproject-27c58.web.app](https://hrmsproject-27c58.web.app)
- 🔥 Firebase Console: [https://console.firebase.google.com/project/hrmsproject-27c58](https://console.firebase.google.com/project/hrmsproject-27c58)

---

<p align="center">
  Built with ❤️ using React, TypeScript, Material UI & Firebase
</p>
