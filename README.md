# Article Blog

A Laravel 11 article manager with multi-image uploads. Images are uploaded first with FilePond to a temporary table, then attached to the article when it is saved, so an abandoned form never leaves orphaned files on the article.

## Features

- Article CRUD (`/articles`)
- Async image upload / revert with FilePond (`TemporaryImage` → `Image`)
- Blade views styled with Tailwind CSS

## Run locally

```bash
composer install && npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
npm run dev
php artisan serve
```

## Stack

PHP 8.2 · Laravel 11 · Blade · Tailwind CSS · FilePond · MySQL
