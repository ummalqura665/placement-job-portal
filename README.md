# Placement Job Portal

A full-stack Placement Job Portal built with Laravel, Vue 3, Inertia.js, Tailwind CSS, and MySQL.

## Technology Stack

- PHP 8.6
- Laravel 13
- Vue 3
- Inertia.js
- Tailwind CSS
- MySQL 8.4
- Vite

## Requirements

- PHP 8.3 or higher
- Composer
- Node.js and npm
- MySQL 8.0 or higher

## Installation

1. Clone the repository.
2. Run `composer install`.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Run `php artisan key:generate`.
6. Create a MySQL database named `placement_job_portal`.
7. Configure database credentials in `.env`.
8. Run `php artisan migrate`.
9. Run `npm run build`.

## Run Locally

Terminal 1:
`php artisan serve`

Terminal 2:
`npm run dev`

Open http://localhost:8000.

## Environment Security

- Never commit `.env`.
- Keep application keys and credentials private.
- Use `.env.example` as the sanitized configuration template.

## Project Status

Week 1 - Task 1: Local Project Setup and GitHub Repository Bootstrap.

## Setup Verification

The following setup steps have been completed successfully:

- Laravel project initialized.
- Vue 3 and Inertia.js starter kit configured.
- Composer and npm dependencies installed.
- MySQL database connection configured.
- Database migrations executed successfully.
- Frontend production build completed successfully.
