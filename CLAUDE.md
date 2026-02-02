# CLAUDE.md - AI Assistant Guide for Laravel Sandbox

This document provides comprehensive guidance for AI assistants working with this Laravel 12 sandbox repository.

## Project Overview

**Laravel Sandbox** is a modern Laravel 12 application with:
- Filament 3 admin panel (`/admin`)
- Livewire 3 for reactive components
- Vite + Tailwind CSS v4 frontend
- Docker containerization (PHP 8.4, MySQL 8.0, Nginx)
- Pest PHP testing framework
- Comprehensive CI/CD pipeline

## Quick Reference Commands

### Development
```bash
# Initial setup (installs deps, generates key, runs migrations, builds assets)
composer setup

# Start development server with all services
composer dev

# Individual services
php artisan serve              # Laravel server on :8000
php artisan queue:listen       # Queue worker
php artisan pail               # Log viewer
npm run dev                    # Vite dev server with HMR
```

### Testing & Quality
```bash
composer test                  # Run Pest tests (clears config first)
composer lint                  # Check PHP code style (Pint)
composer lint:fix              # Fix PHP code style
composer analyse               # PHPStan static analysis (level 5)

npm run lint                   # ESLint check
npm run lint:fix               # ESLint auto-fix
npm run format                 # Prettier format
npm run format:check           # Check formatting
npm run build                  # Production build
```

### Docker
```bash
docker-compose up -d           # Start containers
docker-compose down            # Stop containers
docker-compose exec app bash   # Shell into PHP container
```

## Directory Structure

```
laravel-sandbox/
├── app/
│   ├── Filament/              # Admin panel resources, pages, widgets
│   ├── Http/Controllers/      # HTTP controllers
│   ├── Models/                # Eloquent models (User)
│   └── Providers/             # Service providers
├── bootstrap/
│   ├── app.php                # Application bootstrap & middleware
│   └── providers.php          # Service provider registration
├── config/                    # Configuration files
├── database/
│   ├── factories/             # Model factories (UserFactory)
│   ├── migrations/            # Database migrations
│   └── seeders/               # Database seeders
├── docker/                    # Docker configuration
├── public/                    # Web root (index.php, assets)
├── resources/
│   ├── css/app.css            # Tailwind CSS entry point
│   ├── js/app.js              # JavaScript entry point
│   └── views/                 # Blade templates
├── routes/
│   ├── web.php                # Web routes
│   └── console.php            # Artisan commands
├── storage/                   # Logs, cache, sessions, uploads
└── tests/
    ├── Feature/               # HTTP/integration tests
    └── Unit/                   # Unit tests
```

## Code Conventions

### PHP Style (Pint - Laravel Preset)
- PSR-12 compliant with Laravel conventions
- Simplified null returns
- Blank lines before statements
- Ordered imports by length
- Run `composer lint:fix` before committing

### Frontend Style
- 4-space indentation
- Single quotes, trailing commas, semicolons
- 120 character line width
- Run `npm run format` before committing

### Naming Conventions
- **Controllers**: PascalCase, singular (`UserController`)
- **Models**: PascalCase, singular (`User`)
- **Migrations**: Snake_case with timestamp prefix
- **Views**: Kebab-case (`user-profile.blade.php`)
- **Routes**: Kebab-case URIs (`/user-profile`)

## Architecture Patterns

### MVC Structure
- **Models** (`app/Models/`): Eloquent models with relationships, casts, accessors
- **Controllers** (`app/Http/Controllers/`): Thin controllers, business logic in services
- **Views** (`resources/views/`): Blade templates with Livewire components

### Filament Admin
- Resources at `app/Filament/Resources/`
- Pages at `app/Filament/Pages/`
- Widgets at `app/Filament/Widgets/`
- Admin panel accessible at `/admin`

### Database
- **Primary**: MySQL 8.0 (configured in `.env`)
- **Testing**: SQLite in-memory
- Sessions, cache, and queues use database driver
- Always create migrations for schema changes

## Testing Guidelines

### Framework: Pest PHP
```php
// Feature test example (tests/Feature/)
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

test('homepage returns success', function () {
    $response = $this->get('/');
    $response->assertStatus(200);
});

// Unit test example (tests/Unit/)
test('example calculation', function () {
    expect(true)->toBeTrue();
});
```

### Testing Practices
- Feature tests use `RefreshDatabase` trait
- Test database is SQLite in-memory (fast)
- Run `composer test` to execute all tests
- Minimum coverage: 0% (configured in CI)

## Configuration

### Environment Variables
Key settings in `.env`:
```env
APP_ENV=local
APP_DEBUG=true
DB_CONNECTION=mysql
DB_HOST=mysql              # 'mysql' for Docker, '127.0.0.1' for local
DB_DATABASE=laravel_sandbox
DB_USERNAME=laravel
DB_PASSWORD=password
```

### Database Connections
- **mysql**: Primary connection (MySQL 8.0)
- **sqlite**: Available for testing/fallback
- Health check endpoint: `/up`

## CI/CD Pipeline

GitHub Actions workflow (`.github/workflows/ci.yml`) runs:

1. **PHP Code Style** - Validates with Pint
2. **Frontend Code Style** - ESLint + Prettier
3. **Static Analysis** - PHPStan level 5
4. **Tests** - Pest with MySQL service

All checks must pass before merging.

## Common Tasks

### Adding a New Model
```bash
php artisan make:model ModelName -mfc
# Creates: Model, Migration, Factory, Controller
```

### Adding a Filament Resource
```bash
php artisan make:filament-resource ModelName --generate
# Creates CRUD resource with forms and tables
```

### Adding a Livewire Component
```bash
php artisan make:livewire ComponentName
# Creates component class and Blade view
```

### Running Migrations
```bash
php artisan migrate              # Run pending migrations
php artisan migrate:fresh --seed # Reset DB and seed
```

## Troubleshooting

### Common Issues

**Database connection refused**
- Ensure MySQL is running (`docker-compose up -d mysql`)
- Check `DB_HOST` matches your environment (docker vs local)

**Asset compilation fails**
- Run `npm install` to ensure dependencies
- Check Node.js version (22 recommended)

**Tests fail with table not found**
- Tests use SQLite in-memory; ensure migrations run in test setup
- `RefreshDatabase` trait handles this automatically

**Filament admin not loading**
- Run `php artisan filament:install --panels`
- Ensure `AdminPanelProvider` is registered

## Security Considerations

- Never commit `.env` file (contains secrets)
- Use environment variables for credentials
- Validate all user input
- Use Laravel's built-in CSRF protection
- Sanitize database queries (use Eloquent/Query Builder)
- Keep dependencies updated

## Dependencies

### PHP (composer.json)
- **laravel/framework**: ^12.0
- **filament/filament**: ^3.0
- **livewire/livewire**: ^3.0
- **larastan/larastan**: ^3.4 (dev)
- **laravel/pint**: ^1.22 (dev)
- **pestphp/pest**: ^4.3 (dev)

### Node (package.json)
- **vite**: ^7.0.0
- **tailwindcss**: ^4.0.0
- **eslint**: ^9.39.0
- **prettier**: ^3.8.0

## Docker Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| app | PHP 8.4 FPM | - | Application |
| nginx | Nginx Alpine | 8080 | Web server |
| mysql | MySQL 8.0 | 3306 | Database |

## Additional Resources

- [Laravel Documentation](https://laravel.com/docs/12.x)
- [Filament Documentation](https://filamentphp.com/docs)
- [Livewire Documentation](https://livewire.laravel.com/docs)
- [Pest Documentation](https://pestphp.com/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
