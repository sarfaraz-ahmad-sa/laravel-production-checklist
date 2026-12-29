# Post-deploy verification

Run these checks within the first minutes after a release.

## 1. Application boots

```bash
php artisan about
php artisan route:list --except-vendor | head
```

- Environment shows `production` and debug is `false`.
- Caches are enabled (config, routes, views as applicable).

## 2. HTTP smoke tests

```bash
curl -sS -o /dev/null -w "%{http_code} %{time_total}s\n" https://example.com/
curl -sS -o /dev/null -w "%{http_code}\n" https://example.com/up
curl -sSI https://example.com/ | grep -i -E "strict-transport-security|x-frame-options|x-content-type-options"
```

- Home page and health endpoint return `200`.
- Security headers are present.
- `http://` redirects to `https://`.

## 3. Critical user flows

- [ ] Login and logout work, including password reset if changed
- [ ] The main dashboard or list page loads with real data
- [ ] Creating or editing a record works and is saved
- [ ] File upload and download work where applicable
- [ ] Emails or notifications send (check the mail log or test inbox)
- [ ] Payment or third-party integration works in sandbox or with a small real transaction

## 4. Background work

```bash
php artisan queue:monitor redis:default --max=100
php artisan queue:failed
```

- Workers are running the new release (check `queue:restart` time against deploy time).
- No spike in failed jobs.
- Scheduled tasks ran on time.

## 5. Logs and monitoring

```bash
tail -n 100 storage/logs/laravel.log
```

- No new `ERROR` or `CRITICAL` entries caused by the release.
- Error tracker and uptime monitor show the new release as healthy.
- Database slow query log shows no regression.

## 6. Rollback trigger

Roll back if any of these happen and cannot be fixed within your agreed window:

- 5xx error rate rises above normal
- Login or checkout is broken
- Data written incorrectly by the new release
- Queue backlog grows continuously
- Critical feature is unavailable

See [rollback.md](rollback.md).
