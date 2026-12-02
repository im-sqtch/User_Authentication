# User Authentication in Laravel 9

A complete authentication flow built from scratch in **Laravel 9**, without starter kits: every step of the flow is custom code.

## What it does

- Registration with email verification (account stays pending until the link is opened)
- Login and logout with Laravel's session guard, plus protected `dashboard` and `settings` routes
- Forgot password and reset by emailed link
- Passwords hashed with `Hash::make`; emails sent with Laravel Mail

## Stack

Laravel 9 · PHP 8 · Blade · MySQL · Laravel Mail

## Run locally

```bash
composer install
cp .env.example .env && php artisan key:generate
# set DB_* and MAIL_* in .env
php artisan migrate
php artisan serve
```

## Author

**Gabriel Bomtempo**, Full Stack Developer (Laravel, PHP, React, Vue.js) · [LinkedIn](https://www.linkedin.com/in/gabriel-laraveldev/)
