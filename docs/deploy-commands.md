# Deploy commands

A typical zero-downtime release for a Laravel app. Adapt paths, user and service manager to your infrastructure.

## Pre-deploy (build machine or CI)

```bash
composer install --no-dev --optimize-autoloader
npm ci && npm run build
composer audit
```

Run your test suite before building the artifact.

## On the server

```bash
APP_DIR=/var/www/myapp
cd "$APP_DIR/current"

# 1. Optional maintenance window (skip for zero-downtime)
# php artisan down --retry=60 --secret="deploy-secret"

# 2. Update code (symlink release or git pull depending on your setup)
git pull --ff-only

# 3. Dependencies and assets
composer install --no-dev --optimize-autoloader

# 4. Clear old caches before rebuilding them
php artisan optimize:clear

# 5. Migrations — review the SQL first
php artisan migrate --force --pretend
php artisan migrate --force

# 6. Rebuild caches (after .env and code are final)
php artisan optimize

# 7. Restart long-running workers
php artisan queue:restart

# 8. Reload PHP-FPM so OPcache picks up new files
# sudo systemctl reload php8.3-fpm
# sudo systemctl reload php-fpm

# 9. Back online (if maintenance mode was used)
# php artisan up
```

## Laravel version notes

| Task | Laravel 10 | Laravel 11 / 12 |
| :-- | :-- | :-- |
| Cache config | `php artisan config:cache` | `php artisan config:cache` or `php artisan optimize` |
| Cache routes | `php artisan route:cache` | `php artisan route:cache` or `php artisan optimize` |
| Cache views | `php artisan view:cache` | `php artisan view:cache` or `php artisan optimize` |
| Clear everything | `php artisan optimize:clear` | `php artisan optimize:clear` |
| App summary | `php artisan about` | `php artisan about` |

## Supervisor example (queue worker)

```ini
[program:myapp-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/myapp/current/artisan queue:work redis --sleep=3 --tries=3 --timeout=90
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/myapp/storage/logs/worker.log
stopwaitsecs=3600
```

`stopwaitsecs` should be larger than the longest job timeout so `queue:restart` lets jobs finish.

## Scheduler cron

```cron
* * * * * cd /var/www/myapp/current && php artisan schedule:run >> /dev/null 2>&1
```

## Health endpoint

Laravel 11+ ships an `/up` health route. On older versions add a small route:

```php
Route::get('/up', fn () => response('ok', 200))->name('health');
```
