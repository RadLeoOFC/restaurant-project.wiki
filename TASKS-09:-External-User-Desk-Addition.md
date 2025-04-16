
# External Desk Feature Implementation Report

## Task 1: External Desk Functionality

### Step 1: Create Model and Migration

A model `ExternalDesk` was created using the Artisan command:

```
php artisan make:model ExternalDesk -m
```

Fields added to the migration:

- `id`
- `name` (string)
- `capacity` (integer)
- `status` (enum: available, occupied, selected)
- `coordinates_x` (float)
- `coordinates_y` (float)
- `timestamps`

Migration applied with:

```
php artisan migrate
```

_Screenshot: Terminal command for creating model and migration_


![Terminal command for creating model and migration](https://github.com/MariaGena/Images-for-second-progect/blob/main/task9/Terminal%20command%20for%20creating%20model%20and%20migration.jpg?raw=true)

![External desks migration file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task9/External%20desks%20migration%20file.jpg?raw=true)

![ExternalDesk model file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task9/ExternalDesk%20model%20file.jpg?raw=true)

***

### Step 2: Add CRUD Functionality

A controller was generated:

```
php artisan make:controller ExternalDeskController --resource
```

Implemented full CRUD methods: `index`, `create`, `store`, `edit`, `update`, `destroy`. Form validation added in `store` and `update` methods.

Routes added in `web.php`:

```php
Route::resource('external-desks', ExternalDeskController::class);
```



_Screenshot: List of external desks with Add, Edit, Delete actions_



![List of external desks with Add, Edit, Delete actions](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/List%20of%20external%20desks%20with%20Add,%20Edit,%20Delete%20actions.jpg?raw=true)

_Use: external-desks-index.png_

***

### Step 3: Blade Templates for External Desks

Three templates were implemented:

- `index.blade.php` - Displays table with external desks
- `create.blade.php` - Form to add new external desk
- `edit.blade.php` - Form to update existing desk

Fields used: name, capacity, coordinates, status.

_Screenshot: Create form for external desk_



![Create form for external desk](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Create%20form%20for%20external%20desk.jpg?raw=true)

_Use: external-desks-create.png_

_Screenshot: Edit form for external desk_



![Edit form for external desk](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Edit%20form%20for%20external%20desk.jpg?raw=true)

_Use: external-desks-edit.png_

***

## Task 2: External Desk Visuals

### Step 1: Distinct Styling

In `map.blade.php`, the external desks were rendered using a dedicated loop. Styling applied:

- Blue background: `#2196F3`
- Dashed white border
- Custom class: `.external-desk`
- Disabled drag-and-drop functionality
- Default cursor
- Colored border per status (green, red, orange)

_Screenshot: External desks on map with unique styling and blue background_



![External desks on map with unique styling and blue background](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/External%20desks%20on%20map%20with%20unique%20styling%20and%20blue%20background.jpg?raw=true)

_Use: desk-map-blue-external.png_

***

### Step 2: Limited Functionality

Compared to regular desks, external desks have:

- No drag-and-drop interaction
- No modal editing via map click
- No inline actions
- Pure visual presence on the map only

Functionality differences confirmed.

_Screenshots: Regular desks are editable on map, external desks are static_

![Regular desks are editable on map, external desks are static](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20desks%20are%20editable%20on%20map,%20external%20desks%20are%20static.jpg?raw=true)

![Regular desks are editable on map, external desks are static](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20desks%20are%20editable%20on%20map,%20%20external%20desks%20are%20static.jpg?raw=true)

![Regular desks are editable on map, external desks are static](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20desks%20are%20editable%20%20on%20%20map,%20%20external%20desks%20are%20static.jpg?raw=true)

![Regular desks are editable on map, external desks are static](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20%20desks%20%20are%20editable%20on%20map,%20external%20desks%20are%20static.jpg?raw=true)

![Regular desks are editable on map, external desks are static (Desk editing window)](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20%20desks%20%20are%20%20editable%20%20on%20%20map,%20%20%20external%20%20desks%20%20are%20%20static%20(Desk%20editing%20window).jpg?raw=true)

![Regular desks are editable on map, external desks are static](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Regular%20%20desks%20%20are%20%20editable%20%20on%20map,%20%20external%20%20desks%20%20are%20%20static.jpg?raw=true)

_Use: desk-map-interaction-difference.png_


***
## GitHab push

_Screenshots: Successful push to GitHab_

![Successful push to GitHab](https://github.com/MariaGena/Images-for-second-progect/blob/main/Task9/Successful%20push%20to%20GitHab.jpg?raw=true)

***

## Conclusion

The implementation meets both functional and visual requirements:

- External desks are handled independently via full CRUD
- They are clearly visually distinguished
- They do not support map-based interactions like regular desks
- Status update is reflected through border color only (not background)

The feature respects the project's modular structure and adheres to Laravel best practices.

