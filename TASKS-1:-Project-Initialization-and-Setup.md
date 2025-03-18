# Laravel Project Setup Report

## Task 1: Install Laravel

### Step 1: Setting Up Laravel Project using Composer
A new Laravel project was created using Composer with the following command:

```sh
composer create-project laravel/laravel restaurant-project
```

This command initializes a fresh Laravel installation with all necessary dependencies.

_**Screenshot:** Installing Laravel project using Composer_  
_Скриншот: Установка Laravel проекта через Composer_  

***

### Step 2: Configuring the Environment File (.env)
After installation, the `.env` file was configured to set up the environment variables, including database connection settings.

The `.env` file was edited to contain the following database configuration:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=restaurant_project_db
DB_USERNAME=root
DB_PASSWORD=secret
```

_**Screenshot:** Editing the .env file_  
_Скриншот: Редактирование файла .env_  

***

### Step 3: Setting Up a Local MySQL Database Connection
A new MySQL database named `restaurant_project_db` was created in phpMyAdmin to match the `.env` configuration.

_**Screenshot:** Creating the database in phpMyAdmin_  
_Скриншот: Создание базы данных в phpMyAdmin_  

To apply Laravel migrations and create necessary tables, the following command was run:

```sh
php artisan migrate
```

If an error related to missing tables occurred, it was resolved by running the migration again.

_**Screenshot:** SQL error due to missing session table_  
_Скриншот: Ошибка SQL из-за отсутствующей таблицы sessions_  

***

## Task 2: Basic Routing and Views

### Step 1: Creating Initial Routes (Home and Dashboard)
The `routes/web.php` file was updated to define routes for the home and dashboard pages:

```php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('home');
});

Route::get('/dashboard', function () {
    return view('dashboard');
});
```

***

### Step 2: Developing Basic Blade Views (Homepage and Dashboard)
The `resources/views/home.blade.php` and `resources/views/dashboard.blade.php` files were created with the following content:

#### `resources/views/home.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Home')

@section('content')
<div class="home-container">
    <h1>Welcome to the restaurant management system!</h1>
    <p>Manage reservations, desks, and more with ease.</p>

    <div class="button-container">
        <a href="{{ url('/dashboard') }}" class="btn btn-primary">Go to Dashboard</a>
        <a href="{{ url('/register') }}" class="btn btn-secondary">Register</a>
        <a href="{{ url('/login') }}" class="btn btn-outline-primary">Login</a>
    </div>
</div>
@endsection
```

#### `resources/views/dashboard.blade.php`

```blade
@extends('layouts.app')

@section('title', 'Dashboard')

@section('content')
    <h1>This is the dashboard</h1>
    <a href="{{ url('/') }}">Go to home</a>
@endsection
```

_**Screenshot:** Home page and Dashboard page in browser_  
_Скриншот: Главная страница и страница Dashboard в браузере_  

***

### Step 3: Ensuring Basic CSS Styling for Layout
A `layouts` directory was created inside `resources/views/`, and a layout file `app.blade.php` was added:

#### `resources/views/layouts/app.blade.php`

```blade
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>@yield('title')</title>
    <link rel="stylesheet" href="{{ asset('css/style.css') }}">
</head>
<body>
    <nav>
        <a href="{{ url('/') }}">Home</a>
        <a href="{{ url('/dashboard') }}">Dashboard</a>
    </nav>

    <div class="container">
        @yield('content')
    </div>
</body>
</html>
```

To improve the design, a `style.css` file was added in `public/css/` with the following content:

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f8f9fa;
    text-align: center;
}

nav {
    background: #333;
    padding: 15px 0;
    text-align: center;
    width: 100%;
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-size: 18px;
    font-weight: bold;
}

.container {
    margin-top: 80px;
}

.btn {
    display: inline-block;
    padding: 12px 20px;
    margin: 10px;
    font-size: 16px;
    text-decoration: none;
    border-radius: 5px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-primary {
    background-color: #007bff;
    color: white;
}

.btn-primary:hover {
    background-color: #0056b3;
}

.btn-secondary {
    background-color: #6c757d;
    color: white;
}

.btn-secondary:hover {
    background-color: #545b62;
}

.btn-outline-primary {
    border: 2px solid #007bff;
    color: #007bff;
    background: none;
}

.btn-outline-primary:hover {
    background-color: #007bff;
    color: white;
}

.home-container, .dashboard-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: calc(100vh - 100px);
}

.button-container {
    margin-top: 20px;
}
```

_**Screenshot:** Styled homepage with navigation and buttons_  
_Скриншот: Стилизованная главная страница с навигацией и кнопками_  

***

## **Conclusion**
This report summarizes the successful setup of a Laravel project, including installation, environment configuration, and database connection. The project now has a working homepage and dashboard with basic routing and styling. This setup lays a strong foundation for the next development phases, such as authentication, role management, and CRUD operations.


