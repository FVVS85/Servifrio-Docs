# 🧊 Operational and Administrative Management System - Servifrio

Welcome to the official documentation for the **Servifrio** project. This document details the architecture, system scope, operational modules, database schemas, and security flows.

---

## 📌 1. Project Overview

**Servifrio** is a comprehensive web platform designed for the operational, commercial, and human resources management of the company. The system centralizes staff administration, time tracking (vacations, absences, overtime), technical service configuration, dynamic quote generation, and transparent operation auditing.

---

## 🎯 2. System Scope

* **Permission-Based Access Control (RBAC):** Fine-grained authorization at the user permission level (`hasPermission`), decoupled from static roles.
* **Security & Single Session:** Single-session control mechanism that prevents concurrent logins from multiple browsers or devices.
* **Staff Administration:** Complete management of employee records, active/retired statuses, photographs, and management history.
* **Time Management:** Tracking of vacation day accrual and consumption, vacation profile calculation, leaves, and overtime logging.
* **Quotes & Services:** Creation of structured quotes by station and location with automatic calculation of supplies, labor, and export to **Excel**.
* **Transparent Auditing:** Automatic audit logging with traceability of changes by entity, user, date, and modified values.

---

## 🏗️ 3. System Architecture (Mermaid Diagram)

```mermaid
graph TD
    subgraph Client ["Frontend (React 19 + Vite)"]
        UI["User Interface (Bootstrap 5 + Framer Motion)"]
        Router["React Router SPA"]
        State["TanStack React Query + React Hook Form"]
        AuthCtx["Authentication & Permissions Context"]
    end

    subgraph Server ["Backend (Node.js + Express)"]
        AuthMiddleware["Authentication & Single-Session Middleware"]
        Controllers["REST API Controllers"]
        Services["Business Logic Layer (Services)"]
        Repos["Data Repositories (Repositories)"]
    end

    subgraph Database ["Data & Storage Layer"]
        Prisma["Prisma ORM v6"]
        PostgreSQL[("Supabase PostgreSQL")]
        Disk["File Server / Uploadcare CDN"]
    end

    UI --> Router
    Router --> State
    State --> AuthCtx
    AuthCtx -->|HTTP / JWT Cookies| AuthMiddleware
    AuthMiddleware --> Controllers
    Controllers --> Services
    Services --> Repos
    Repos --> Prisma
    Prisma --> PostgreSQL
    Services --> Disk
```

---

## 📦 4. System Modules in Detail

### 🔑 Module 1: Security, Authentication & Single Session
* **Secure JWT Authentication:** Issuance of secure access tokens with expiration control.
* **Single-Session Security:** Each login generates a session UUID (`sessionId`). If the user logs in from another device, the previous session is automatically invalidated upon attempting any API request.
* **Roles & Permissions Management:** Dynamic matrix where permissions are assigned to roles and users acquire operational capabilities granularly.

---

### 👥 Module 2: Staff Management (Employees)
* **Complete Record:** Registration of national ID, first names, last names, contact info, address, and public/physical photograph.
* **Status Control:** Transitions between `ACTIVO` (Active) and `INACTIVO` (Inactive) statuses with departure date and reason logging.
* **Access Restriction:** Users with a technical profile have restricted access limited strictly to their own employee record.

---

### ⏱️ Module 3: Time Management (Vacations, Absences & Overtime)
* **Vacation Profile:** Automatic calculation of accrued and total vacation days based on the employment start date.
* **Absence Control:** Request and registration of absences for Vacations, Illness, or Personal Leave with automatic day deduction.
* **Overtime Logging:** Quantitative tracking of supplementary hours by date and justification.

---

### 🛠️ Module 4: Services & Technical Quotes
* **Service Configuration:** Management of catalogs for **Workstations**, **Locations**, and **Work Concepts** (labor and material costs).
* **Quote Generation:** Interactive construction of work orders with automatic calculation of subtotals, discounts, and overall totals.
* **Report Export:** Native generation of professional Excel documents using the `ExcelJS` library.

---

### 📜 Module 5: Auditing & Change History
* **Full Traceability:** Detailed logging of actions (`CREATE`, `UPDATE`, `DELETE`) specifying the author, date, entity, modified field, previous value, and new value.
* **Audit Query:** Centralized view with filters by entity, user, or time period.

---

## 📊 5. Entity-Relationship Diagram (Mermaid ERD)

```mermaid
erDiagram
    TRABAJADOR ||--o| PERFIL_VACACIONAL : "has"
    TRABAJADOR ||--o{ AUSENCIA : "registers"
    TRABAJADOR ||--o{ REGISTRO_HORAS_EXTRAS : "registers"
    TRABAJADOR ||--o| USUARIO : "linked to"
    
    ROL ||--o{ USUARIO : "assigned to"
    ROL ||--o{ ROL_PERMISO : "has"
    PERMISO ||--o{ ROL_PERMISO : "belongs to"
    
    USUARIO ||--o{ HISTORIAL_CAMBIO : "author of"
    
    ESTACION ||--o{ COTIZACION : "located at"
    UBICACION_TRABAJO ||--o{ COTIZACION : "assigned to"
    COTIZACION ||--o{ ORDEN_TRABAJO : "contains"
    CONCEPTO_TRABAJO ||--o{ ORDEN_TRABAJO : "applied in"

    TRABAJADOR {
        int idTrabajador PK
        string cedula UK
        string primerNombre
        string primerApellido
        string estado
    }

    USUARIO {
        int idUsuario PK
        string username UK
        string email UK
        string sessionId
        boolean isSuperUser
    }

    ROL {
        int idRol PK
        string nombre UK
    }

    PERMISO {
        int idPermiso PK
        string nombre UK
    }

    COTIZACION {
        int idCotizacion PK
        decimal subtotal
        decimal descuento
    }

    CONCEPTO_TRABAJO {
        int idConceptoTrabajo PK
        string codigoReferencia UK
        decimal manoObra
        decimal materiales
    }

    ORDEN_TRABAJO {
        int idOrdenTrabajo PK
        int cantidad
        decimal subtotal
    }
```

---

## 🔄 6. Single-Session Control Flow (Mermaid Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor U1 as User (Browser A)
    actor U2 as User (Browser B)
    participant API as Backend (Express API)
    participant DB as Database (PostgreSQL)

    U1->>API: POST /api/auth/login (Credentials)
    API->>DB: Saves new sessionId = "UUID-1"
    API-->>U1: Returns JWT Token (sessionId: "UUID-1")

    U1->>API: GET /api/trabajadores (Token UUID-1)
    API->>DB: Verifies DB.sessionId == "UUID-1" (OK)
    API-->>U1: 200 OK (Data returned)

    U2->>API: POST /api/auth/login (Same Credentials)
    API->>DB: Updates sessionId = "UUID-2"
    API-->>U2: Returns JWT Token (sessionId: "UUID-2")

    U1->>API: GET /api/trabajadores (Token UUID-1)
    API->>DB: Queries DB.sessionId ("UUID-2")
    Note over API,DB: "UUID-1" != "UUID-2" (Duplicate Session)
    API-->>U1: 401 Unauthorized (Session invalidated by another login)
```

---

## 🛠️ 7. Detailed Tech Stack

### Frontend
| Technology | Role |
| :--- | :--- |
| **React 19 + Vite** | SPA framework and high-performance bundler |
| **TypeScript** | Strict typing without using `any` |
| **Bootstrap 5 + Icons** | Responsive design and UI components |
| **Framer Motion** | Smooth animations in micro-interactions |
| **TanStack React Query** | Caching, async state management, and query synchronization (`isFetching`) |
| **PageLoaderContext & `usePageLoader`** | Synchronous global spinner control retained during initial load and refetching |
| **React Hook Form + Zod** | Form validation and handling |

### Backend
| Technology | Role |
| :--- | :--- |
| **Node.js + Express** | RESTful API server |
| **Prisma ORM v6** | PostgreSQL database mapping and queries |
| **Supabase (PostgreSQL)** | Hosted relational database |
| **Bcrypt + JWT** | Password hashing and token-based authentication |
| **ExcelJS** | Generation of quote reports in Excel |
| **Vitest & Supertest** | Unit and integration testing suite |

---

## 🚀 8. Local Setup Guide

### Prerequisites
- Node.js (v18 or higher)
- npm or pnpm

### Getting Started

1. **Configure the Backend:**
   ```bash
   cd Backend
   npm install
   npx prisma generate
   npm run dev
   ```

2. **Configure the Frontend:**
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```

---
*Officially generated documentation for the Servifrio project.*


---

## 📸 9. Screenshots

### Desktop (`pc_bp`)
#### Login
![Login Desktop](./assets/login_pc_bp.png)

#### Roles & Permissions
![Roles Desktop](./assets/roles_pc_bp.png)

#### Time Management
![Time Management Desktop](./assets/time_pc_bp.png)

### Mobile (`mob_bp`)
#### Staff Management (Workers)
![Workers Mobile](./assets/workers_mob_bp.png)

#### Services & Quotes
![Services Mobile](./assets/services_mob_bp.png)
