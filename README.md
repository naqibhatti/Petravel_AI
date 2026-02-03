# Petravel AI

A Laravel-based application for pet travel services, featuring multi-role authentication and real-time capabilities.

## Features

- **Multi-Role Authentication**: Supports users, vendors, customers, and clinics with separate authentication guards
- **Real-time Updates**: Powered by Laravel Echo and Pusher for live notifications
- **Modern Frontend**: Built with Vue.js 3 and Tailwind CSS
- **File Management**: User picture uploads with thumbnail generation
- **API Support**: RESTful API with Laravel Sanctum authentication

## Tech Stack

- **Backend**: Laravel 12 (PHP 8.2+)
- **Frontend**: Vue.js 3, Tailwind CSS 4, Vite
- **Real-time**: Laravel Echo, Pusher
- **Authentication**: Laravel Sanctum, Laravel UI
- **Testing**: PHPUnit

## Requirements

- PHP >= 8.2
- Composer
- Node.js and npm
- Database (MySQL, PostgreSQL, or SQLite)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/naqibhatti/Petravel_AI.git
cd Petravel_AI
```

2. Install PHP dependencies:
```bash
composer install
```

3. Install Node dependencies:
```bash
npm install
```

4. Copy environment file:
```bash
cp .env.example .env
```

5. Generate application key:
```bash
php artisan key:generate
```

6. Configure your `.env` file with database credentials and other settings.

7. Run migrations:
```bash
php artisan migrate
```

8. Build frontend assets:
```bash
npm run build
```

## Development

Run the development server with all services:
```bash
composer run dev
```

This will start:
- Laravel development server
- Queue worker
- Laravel Pail (logs)
- Vite dev server

Or run individually:
```bash
php artisan serve
npm run dev
```

## Testing

Run the test suite:
```bash
composer test
```

## Project Structure

- `app/` - Application logic
- `config/` - Configuration files
- `public/` - Public assets and entry point
- `resources/` - Views and frontend assets
- `routes/` - Application routes
- `database/` - Migrations and seeders

## License

MIT

