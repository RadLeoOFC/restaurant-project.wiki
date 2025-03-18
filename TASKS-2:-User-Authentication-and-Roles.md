# TASK 2: User Authentication and Roles

## Task 1: Authentication Implementation

### **1. Laravel Breeze Installation**
Laravel Breeze was installed to implement authentication in the project. The following command was executed:

```sh
composer require laravel/breeze --dev
```

After installation, the authentication scaffolding was set up using:

```sh
php artisan breeze:install
```

Then, migrations were run:

```sh
php artisan migrate
```

### **2. Customizing Login and Registration Forms**
The default login and registration forms provided by Breeze were customized to match the project's design. 

_**Screenshot: Login and Registration Forms Customization**_  
_Скриншот: Настроенные формы входа и регистрации_

### **3. Testing Authentication**
Once authentication was set up, a test user was registered to verify the login process.

_**Screenshot: User Logged in and Redirected to Dashboard**_  
_Скриншот: Пользователь успешно вошел в систему и был перенаправлен в Dashboard_

***

## Task 2: Role Management

### **1. Creating the Roles Table**
A new migration file was created to define the `roles` table. The following command was executed:

```sh
php artisan make:migration create_roles_table
```

The generated migration file contained the following schema:

```php
Schema::create('roles', function (Blueprint $table) {
    $table->id();
    $table->string('role_name');
    $table->timestamps();
});
```

The migration was applied using:

```sh
php artisan migrate
```

_**Screenshot: Running Migration for Roles Table**_  
_Скриншот: Запуск миграции для таблицы ролей_

### **2. Creating the Role Model**
A model for roles was created using the command:

```sh
php artisan make:model Role
```

The `app/Models/Role.php` file contains:

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Role extends Model
{
    use HasFactory;

    protected $fillable = ['role_name'];
}
```

### **3. Implementing CRUD Functionality for Roles**
A `RoleController` was created to handle CRUD operations:

```sh
php artisan make:controller RoleController --resource
```

The routes were defined in `routes/web.php`:

```php
Route::middleware(['auth'])->group(function () {
    Route::resource('roles', RoleController::class);
});
```

_**Screenshot: Role Management Page with CRUD Operations**_  
_Скриншот: Страница управления ролями с возможностью CRUD-операций_

### **4. Implementing Middleware for Role-Based Access Control**
Middleware was created to restrict access based on roles:

```sh
php artisan make:middleware RoleMiddleware
```

Inside `app/Http/Middleware/RoleMiddleware.php`, the following logic was implemented:

```php
public function handle(Request $request, Closure $next, $role)
{
    if (!auth()->check() || auth()->user()->role->role_name !== $role) {
        abort(403, 'Unauthorized access');
    }
    return $next($request);
}
```

The middleware was registered in `app/Http/Kernel.php`:

```php
protected $routeMiddleware = [
    'role' => \App\Http\Middleware\RoleMiddleware::class,
];
```

Example usage in routes:

```php
Route::middleware(['auth', 'role:admin'])->group(function () {
    Route::get('/admin', function () {
        return view('admin.dashboard');
    });
});
```

_**Screenshot: User Access Restricted Based on Role**_  
_Скриншот: Доступ пользователя ограничен на основе роли_

***

## **Conclusion**
This task successfully integrated authentication using Laravel Breeze and implemented a role management system. The following steps were completed:

- Installed and configured Laravel Breeze for authentication
- Customized login and registration forms
- Created a `roles` table and developed CRUD functionality for roles
- Implemented middleware for role-based access control
- Verified authentication and role-based access restrictions

_The system is now fully functional, allowing user authentication and role-based authorization._ 

