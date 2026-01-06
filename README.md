# Laravel Mini-CRM

A lightweight Customer Relationship Management (CRM) system built with Laravel 11, designed for beginners to practice their skills on a basic CRUD application.

## Features

### Core Functionality
- **User Management** with role-based access control
- **Client Management** with comprehensive contact and company information
- **Project Management** with status tracking and deadlines
- **Task Management** with detailed status options and relationships

### Technical Features
- Laravel 11 with PHP 8.2+
- Laravel Breeze for authentication
- Spatie Laravel Permission for role-based access control
- Soft Deletes on all models
- Blade templates with Tailwind CSS
- Alpine.js for frontend interactivity
- Pagination on all CRUD listings
- Form validation with Request classes
- Database seeding with factories

## Models & Relationships

### Users
- Extended with `first_name` and `last_name` fields
- Roles: Admin (full access) and User (limited access)

### Clients
- Contact information (name, email, phone)
- Company details (name, address, city, zip, VAT)

### Projects
- Title and description
- Assigned user and client relationships
- Deadline tracking
- Status management (open, in progress, blocked, cancelled, completed)

### Tasks
- Title and description
- Assigned user, client, and project relationships
- Deadline tracking
- Status management (open, in progress, pending, waiting client, blocked, closed)

## Installation

1. Clone the repository
```bash
git clone <repository-url>
cd Laravel-Mini-CRM
```

2. Install dependencies
```bash
composer install
npm install
```

3. Environment setup
```bash
cp .env.example .env
php artisan key:generate
```

4. Database setup
```bash
php artisan migrate
php artisan db:seed
```

5. Build frontend assets
```bash
npm run build
```

6. Start the development server
```bash
php artisan serve
```

## Default Credentials

After running the database seeder:

- **Admin User**: admin@example.com / password
- **Regular Users**: 10 seeded users with various email addresses

## Permissions

### Admin Role
- Full CRUD access to all resources
- User management capabilities

### User Role
- View all entries
- Create and update entries
- Cannot delete entries

## Development

This project uses:
- **Pest** for testing
- **Laravel Pint** for code formatting
- **Vite** for asset compilation

### Running Tests
```bash
php artisan test
```

### Code Formatting
```bash
./vendor/bin/pint
```

## Project Structure

```
app/
├── Models/
│   ├── User.php
│   ├── Client.php
│   ├── Project.php
│   └── Task.php
├── Enums/
│   ├── ProjectStatus.php
│   ├── TaskStatus.php
│   ├── RoleEnum.php
│   └── PermissionEnum.php
└── Http/Requests/
    └── [Store/Update]Request classes
```

## Learning Outcomes

This project is designed to help Laravel beginners practice:
- CRUD operations with proper validation
- Database relationships and migrations
- Role-based access control
- Form requests and validation
- Factory pattern for seeding
- Soft deletes implementation
- Blade templating with components
- Asset management with Vite

## License

MIT License