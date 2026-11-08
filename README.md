# Laravel Enterprise Mini-CRM System

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%20%7C%208.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.x-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Alpine.js](https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=white)](https://alpinejs.dev)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)]()

A robust, clean-architecture **Customer Relationship and Project Tracking (CRM)** system built on **Laravel 11**, **Tailwind CSS**, and **Alpine.js**. Engineered following modern Laravel best practices: typed PHP 8.2 enums, dedicated Form Request validation layers, Soft Delete data recovery, Spatie role-based access control (RBAC), and automated Pest/PHPUnit test suites.

---

## 🏛️ System Architecture & Entity Relationships

The system enforces strict relational integrity between accounts, corporate clients, deliverables, and actionable tasks:

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "assigned to / manages"
    USERS ||--o{ TASKS : "assigned to"
    CLIENTS ||--o{ PROJECTS : "owns"
    CLIENTS ||--o{ TASKS : "associated with"
    PROJECTS ||--|{ TASKS : "contains"

    CLIENTS {
        bigint id PK
        string company_name
        string vat_number
        string email
        string phone
        timestamp deleted_at "Soft Deletes"
    }

    PROJECTS {
        bigint id PK
        string title
        enum status "Open, InProgress, Blocked, Completed"
        date deadline
        timestamp deleted_at "Soft Deletes"
    }

    TASKS {
        bigint id PK
        string title
        enum status "Open, InProgress, Pending, WaitingClient, Closed"
        date deadline
        timestamp deleted_at "Soft Deletes"
    }
```

---

## 🌟 Core Architectural Features

### 1. 💼 Client & Enterprise Account Governance
- Complete corporate profile indexing (Company Name, VAT/Tax identification, primary contacts).
- Audited soft-deletion across all client entities preventing accidental cascade loss.

### 2. 📊 Milestone Project & Task Management
- **Type-Safe Domain Enums:** Project and Task statuses are managed via native PHP 8.2 enums (`ProjectStatus`, `TaskStatus`, `RoleEnum`).
- **Deadline Monitoring & Status Transitions:** Real-time visual status badges (Open $\rightarrow$ In Progress $\rightarrow$ Blocked $\rightarrow$ Cancelled $\rightarrow$ Completed).
- Cross-relational task assignment tying deliverables directly to the responsible team member, project milestone, and corporate client.

### 3. 🔐 Granular Role-Based Access Control (RBAC)
- Powered by `spatie/laravel-permission`:
  - **Super Admin:** Full system authority, administrative user provisioning, hard-delete permissions, and global audit oversight.
  - **Staff User:** Scoped authority allowing create/read/update on assigned pipelines with strict delete-lock protection.

### 4. 🧼 Clean Code & Request Layer Separation
- **Separation of Concerns:** Zero direct controller validation. All payload sanitization and authorization rules are encapsulated in dedicated `StoreClientRequest`, `UpdateProjectRequest`, etc.
- **Automated Mock Seeding:** Database factories configured for instant multi-user simulation with realistic enterprise data.

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend Framework** | Laravel 11.x |
| **Language Runtime** | PHP 8.2 / 8.3 |
| **Authentication** | Laravel Breeze (Sanctum session-based) |
| **Authorization** | Spatie Laravel-Permission |
| **Frontend UI** | Blade Component Architecture, Tailwind CSS, Alpine.js |
| **Asset Bundler** | Vite 5.x |
| **Testing Suite** | Pest PHP & PHPUnit 11 |
| **Code Style** | Laravel Pint (PSR-12 compliant) |

---

## 📂 Domain Directory Layout

```
app/
├── Enums/
│   ├── ProjectStatus.php       # PHP 8.2 Backed Enum for Projects
│   ├── TaskStatus.php          # PHP 8.2 Backed Enum for Tasks
│   ├── RoleEnum.php            # RBAC Role Definitions
│   └── PermissionEnum.php      # Granular Capability Keys
├── Http/
│   ├── Controllers/            # Resource Controllers
│   └── Requests/               # Form Request Validation Classes
├── Models/
│   ├── Client.php              # Client Entity with SoftDeletes
│   ├── Project.php             # Project Milestone Model
│   ├── Task.php                # Actionable Item Model
│   └── User.php                # Extended Identity Model
database/
├── factories/                  # Realistic Fake Data Generators
└── seeders/                    # Deterministic Demo Data Seeder
```

---

## ⚙️ Local Development & Quick Start

### Prerequisites
- **PHP:** `>= 8.2`
- **Composer:** `>= 2.5`
- **Node.js & NPM:** `Node 18+` / `NPM 9+`
- **Database:** MySQL 8.0+ or SQLite 3

### Step-by-Step Setup

```bash
# 1. Clone repository
git clone https://github.com/alramim07/laravel-mini-crm.git
cd laravel-mini-crm

# 2. Install dependencies
composer install
npm install

# 3. Environment configuration
cp .env.example .env
php artisan key:generate

# 4. Database migrations & seed test accounts
php artisan migrate --seed

# 5. Compile frontend assets
npm run build

# 6. Start local server
php artisan serve
```

System will be available at: `http://127.0.0.1:8000`.

---

## 🔑 Default Seeded Credentials

After running `php artisan migrate --seed`:

| Role | Email | Password | Access Level |
|---|---|---|---|
| **System Admin** | `admin@example.com` | `password` | Unrestricted CRUD & User Provisioning |
| **Standard User**| *(10 seeded accounts)* | `password` | Create & Edit Assigned Tasks/Clients |

---

## 🧪 Testing & Code Quality

```bash
# Run automated feature & unit tests
php artisan test

# Verify PSR-12 code style formatting
./vendor/bin/pint --test
```

---

## 📄 License
Distributed under the [MIT License](LICENSE).
