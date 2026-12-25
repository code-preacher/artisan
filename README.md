# Artisan Directory System

A directory that helps people find artisans and their services.

## Features

- Public search for artisans
- Artisans register and list their services
- Users browse service types and services
- Admins manage service types, artisans and users

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/artisan.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `assets.zip`, `admin/extract_here.zip`, `artisan/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `artisan` and import `sql/artisan.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/artisan/`.

## Database tables

`login`, `services`, `service_type`, `state`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `artisan/` | Artisan pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |
