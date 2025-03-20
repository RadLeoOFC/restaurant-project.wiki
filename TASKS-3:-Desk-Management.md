# Desk Management Report

## Task 1: Desk Model and Database

The task involved creating a `Desk` model along with its migration and seeding initial desk data into the database.

### 1.1 Creating the Desk Model and Migration

The `Desk` model was created using the Laravel artisan command:

```sh
php artisan make:model Desk -m
```

This generated a model file at `app/Models/Desk.php` and a migration file in `database/migrations/`.

The migration was then updated to include the necessary columns:

```php
Schema::create('desks', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->integer('capacity');
    $table->enum('status', ['available', 'occupied', 'selected']);
    $table->integer('coordinates_x');
    $table->integer('coordinates_y');
    $table->timestamps();
});
```

After modifying the migration, it was executed with:

```sh
php artisan migrate
```

_Screenshot: Migration file (Миграция столов)_

![Desk migration file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desks%20migration%20file.jpg?raw=true)

_Screenshot: Migration execution result (Результат миграции)_

![Migration execution result](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Migration%20execution%20result.jpg?raw=true)

### 1.2 Seeding Initial Desk Data

A seeder for the `desks` table was created using:

```sh
php artisan make:seeder DeskSeeder
```

The `DeskSeeder.php` file was updated as follows:

```php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Desk;
use Carbon\Carbon;

class DeskSeeder extends Seeder
{
    public function run(): void
    {
        Desk::create([
            'name' => 'Desk №1',
            'capacity' => 4,
            'status' => 'available',
            'coordinates_x' => 10,
            'coordinates_y' => 20,
        ]);

        Desk::create([
            'name' => 'Desk №2',
            'capacity' => 2,
            'status' => 'occupied',
            'coordinates_x' => 15,
            'coordinates_y' => 25,
        ]);

        Desk::create([
            'name' => 'Desk №3',
            'capacity' => 6,
            'status' => 'selected',
            'coordinates_x' => 20,
            'coordinates_y' => 30,
        ]);
    }
}
```

The database was then seeded using:

```sh
php artisan db:seed --class=DeskSeeder
```

_Screenshot: DeskSeeder file

![DeskSeeder file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/DeskSeeder%20file.jpg?raw=true)

_Screenshot: Seeding execution result

![Seeding execution result](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Seeding%20execution%20result.jpg?raw=true)

***

## Task 2: Desk CRUD Interface

CRUD operations were implemented to enable the management of desks.

### 2.1 Implementing the DeskController

A resource controller for desks was created using:

```sh
php artisan make:controller DeskController --resource
```

The `DeskController.php` file was updated to include the necessary CRUD methods:

```php
namespace App\Http\Controllers;

use App\Models\Desk;
use Illuminate\Http\Request;

class DeskController extends Controller
{
    public function index()
    {
        $desks = Desk::all();
        return view('desks.index', compact('desks'));
    }

    public function create()
    {
        return view('desks.create');
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'capacity' => 'required|integer|min:1',
            'status' => 'required|in:available,occupied,selected',
            'coordinates_x' => 'required|integer',
            'coordinates_y' => 'required|integer',
        ]);

        Desk::create($validated);

        return redirect()->route('desks.index')->with('success', 'Desk added successfully.');
    }

    public function edit(Desk $desk)
    {
        return view('desks.edit', compact('desk'));
    }

    public function update(Request $request, Desk $desk)
    {
        $validated = $request->validate([
            'name' => 'sometimes|string|max:255',
            'capacity' => 'sometimes|integer|min:1',
            'status' => 'sometimes|in:available,occupied,selected',
            'coordinates_x' => 'sometimes|integer',
            'coordinates_y' => 'sometimes|integer',
        ]);

        $desk->update($validated);

        return redirect()->route('desks.index')->with('success', 'Desk updated successfully.');
    }

    public function destroy(Desk $desk)
    {
        $desk->delete();
        return redirect()->route('desks.index')->with('success', 'Desk deleted successfully.');
    }
}
```

_Screenshot: DeskController file (Контроллер столов)_

![DeskController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20Controller%20file.jpg?raw=true)

![DeskController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/DeskController%20file.jpg?raw=true)

![DeskController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/DeskController%20file%20code.jpg?raw=true)

### 2.2 Setting Up Routes

Routes were added in `routes/web.php` to enable CRUD functionality:

```php
Route::middleware(['auth'])->group(function () {
    Route::get('/desks', [DeskController::class, 'index'])->name('desks.index');
    Route::get('/desks/create', [DeskController::class, 'create'])->name('desks.create');
    Route::post('/desks', [DeskController::class, 'store'])->name('desks.store');
    Route::get('/desks/{desk}/edit', [DeskController::class, 'edit'])->name('desks.edit');
    Route::put('/desks/{desk}', [DeskController::class, 'update'])->name('desks.update');
    Route::delete('/desks/{desk}', [DeskController::class, 'destroy'])->name('desks.destroy');
});
```

_Screenshot: Routes setup_

![Routes setup](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Routes%20setup.jpg?raw=true)

### 2.3 Creating Blade Templates

The following Blade files were created:

- `resources/views/desks/index.blade.php`
- `resources/views/desks/create.blade.php`
- `resources/views/desks/edit.blade.php`

_Screenshot: Desk list UI_  

![Desk list in UI](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20list%20UI.jpg?raw=true)

_Screenshot: Desk list after first creation in UI

![Desk list after first creation in UI](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20list%20after%20first%20creation%20in%20UI.jpg?raw=true)

_Screenshot: Desk creation form_  

![Desk creation form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20creation%20form.jpg?raw=true)

_Screenshot: Desk was created

![Desk was created](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20was%20created.jpg?raw=true)

_Screenshot: Desk edit form_  

![Desk edit form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20edit%20form.jpg?raw=true)

_Screenshot: Desk was updated

![Desk was updated](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20was%20updated.jpg?raw=true)

_Screenshot: Warning before deletion of desk

![Warning before deletion of desks ](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Warning%20before%20deletion%20of%20desk.jpg?raw=true)

_Screenshot: Deletion of desk

![Desk was deleted](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Desk%20was%20deleted.jpg?raw=true)

***

### Final GitHab push 

_Screenshot: Final push to GitHab

![Final push to GitHab](https://github.com/MariaGena/Images-for-second-progect/blob/main/task3/Final%20push%20to%20GitHab.jpg?raw=true)

***


## Conclusion

The Desk Management module has been successfully implemented, including the creation of a database structure, CRUD operations, and a fully functional user interface. The system allows for adding, updating, and deleting desks with proper validation and error handling. The user interface has been designed to match the existing role management system for consistency. Future improvements may include AJAX-based interactions and real-time status updates for enhanced usability.

