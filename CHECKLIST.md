# Laravel Production Checklist

Copy this checklist into your release ticket or wiki and tick items as you verify them.

## 1. Environment (.env)

- [ ] `APP_ENV=production`
- [ ] `APP_DEBUG=false`
- [ ] `APP_KEY` set (`base64:...`); same key across all app servers
- [ ] `APP_URL` and asset URL use `https://`
- [ ] `APP_NAME` and timezone settings are intentional (`APP_TIMEZONE` if used)
- [ ] `LOG_CHANNEL` points to a real persistent channel; `LOG_LEVEL=warning` or `notice`
- [ ] `SESSION_DRIVER` is not `file` on multi-server setups (use redis or database)
- [ ] `SESSION_SECURE_COOKIE=true`, `SESSION_HTTP_ONLY=true`, `SESSION_SAME_SITE=lax` or `strict`
- [ ] `CACHE_STORE` and `QUEUE_CONNECTION` are production drivers (not `array`, rarely `sync`)
- [ ] `BROADCAST_CONNECTION`/`MAIL_MAILER`/`FILESYSTEM_DISK` match the real infrastructure
- [ ] `TRUSTED_PROXIES` configured if behind a load balancer or CDN
- [ ] No secret values committed to the repository; `.env` is not in version control
- [ ] Run [env-doctor](https://github.com/sarfaraz-ahmad-sa/env-doctor) on the production `.env`

## 2. Security

- [ ] HTTPS enforced with redirect from HTTP; HSTS header enabled at the web server
- [ ] Security headers set (for example `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy` where feasible)
- [ ] Cookies marked `Secure`, `HttpOnly`, `SameSite`
- [ ] Database user has least privilege (no `DROP`, `GRANT`, `FILE`, `SUPER` for the app user)
- [ ] CSRF protection enabled for all state-changing web routes
- [ ] Rate limiting on login, password reset, OTP and public APIs
- [ ] `php artisan optimize` / route cache cleared after any route changes
- [ ] File uploads validated by MIME type and size; stored outside the web root or on object storage
- [ ] Signed temporary URLs used for private files
- [ ] Error pages in production do not expose stack traces (`APP_DEBUG=false`)
- [ ] Dependencies audited: `composer audit` and `npm audit` reviewed
- [ ] Two-factor authentication / password policy enabled for admin areas

## 3. Performance

- [ ] `composer install --no-dev --optimize-autoloader`
- [ ] OPcache enabled with a sensible `memory_consumption` and `validate_timestamps=0` (or reset on deploy)
- [ ] `php artisan config:cache`, `route:cache`, `view:cache`, `event:cache` — or `php artisan optimize`
- [ ] Redis (or another shared cache) configured for cache and sessions
- [ ] Eager loading (`with`) reviewed on list pages; no N+1 queries in logs
- [ ] Pagination on large tables (not `get()` on an unbounded query)
- [ ] `php artisan queue:work` or Horizon workers running under Supervisor/systemd
- [ ] Asset build (`npm run build`) committed to the release or built during deploy
- [ ] Database indexes reviewed for the slowest queries

## 4. Database and migrations

- [ ] Backup taken immediately before migrating
- [ ] `php artisan migrate --pretend` reviewed
- [ ] Migrations are backwards compatible for the rollout window (expand → migrate → contract)
- [ ] Long-running migrations avoided in peak hours; large tables handled in batches
- [ ] Foreign keys and indexes reviewed; charset/collation consistent
- [ ] Seeders are not run accidentally in production (`db:seed --force` only when intended)
- [ ] Rollback path for the migration is known (down migrations tested on staging)

## 5. Queues and scheduler

- [ ] Queue workers run under a process manager with restart on failure
- [ ] `php artisan queue:restart` executed after every deploy
- [ ] Queue timeouts, retries and backoff settings match job duration
- [ ] Failed jobs table and alerting exist (`queue:failed`)
- [ ] Scheduler cron is installed: `* * * * * cd /path && php artisan schedule:run >> /dev/null 2>&1`
- [ ] Scheduled tasks are idempotent and monitored

## 6. Storage and permissions

- [ ] `storage/` and `bootstrap/cache/` owned by or writable by the web server user
- [ ] Only `public/` and the front controller are exposed; the rest of the app is outside the web root
- [ ] `php artisan storage:link` run when public disk is used
- [ ] Log rotation configured (`logrotate` or daily log channel) so disks do not fill

## 7. Backups and recovery

- [ ] Automated database backups scheduled and stored off-server
- [ ] Application files and `.env` backed up securely
- [ ] Backup retention matches business and compliance needs
- [ ] A restore has been tested successfully at least once
- [ ] Recovery point objective (RPO) and recovery time objective (RTO) are known

## 8. Monitoring and observability

- [ ] Application errors reported to a monitoring service (for example Sentry, Bugsnag or a hosted log service)
- [ ] Uptime and health endpoint monitored (`/up` or a custom `/health`)
- [ ] Queue length, failed jobs and worker restarts monitored
- [ ] Disk space, CPU and memory alerts configured
- [ ] Slow query log or APM enabled on the database
- [ ] Alert contacts and escalation path known to the team

## 9. Deployment process

- [ ] Deploy script is versioned and repeatable
- [ ] Maintenance mode planned where needed (`php artisan down --secret="..."` → `php artisan up`)
- [ ] Previous release artifact is kept for rollback
- [ ] Smoke tests run after deploy (see [docs/post-deploy-verification.md](docs/post-deploy-verification.md))
- [ ] Rollback procedure documented (see [docs/rollback.md](docs/rollback.md))
- [ ] Release is announced to stakeholders with version and time
