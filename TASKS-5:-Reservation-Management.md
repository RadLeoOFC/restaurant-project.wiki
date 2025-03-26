# Reservation Feature Implementation Report

This report describes the implementation process for the reservation feature according to the following assignment:

_Task 1: Reservation Model and Database_  
- Create Reservation model and migration (id, desk_id, customer_name, contact, reservation_date, reservation_time, status).  
- Implement foreign key relationships (desk_id).

_Task 2: Reservation CRUD Interface_  
- Develop complete CRUD functionality for reservations.  
- Validate desk availability upon reservation creation.

***

## Task 1: Reservation Model and Migration

The Reservation model and its corresponding migration were generated using the Laravel Artisan command:

```
php artisan make:model Reservation -m
```

_Screenshot 1: Model and migration creation (Создание модели и миграции)_

![Model and migration creation](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Model%20and%20migration%20creation.jpg?raw=true)

The migration file was edited to include the required columns and define the foreign key constraint:

```php
Schema::create('reservations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('desk_id')->constrained()->onDelete('cascade');
    $table->string('customer_name');
    $table->string('contact');
    $table->date('reservation_date');
    $table->time('reservation_time');
    $table->string('status')->default('new');
    $table->timestamps();
});
```

_Screenshot 2: Migration file with foreign key (Миграция с внешним ключом)_

![Migration with foreign key](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Migration%20with%20foreign%20key.jpg?raw=true)

Migration was executed using:

```
php artisan migrate
```

_Screenshot 3: Migration executed (Применение миграций)_

![Migration executed](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Migration%20executed.jpg?raw=true)

***

## Task 2: CRUD Functionality for Reservations

A resource controller was generated:

```
php artisan make:controller ReservationController --resource
```

_Screenshot 4: Controller creation (Создание контроллера)_

![ReservationController was created](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/ReservationController%20was%20created.jpg?raw=true)



![Controller creation](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Controller%20creation.jpg?raw=true)

The `web.php` file was updated with resource routing:

```php
Route::resource('reservations', ReservationController::class);
```

_Screenshot 5: Resource routing (Роутинг для CRUD)_

![Routing for CRUD](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Routing%20for%20CRUD.jpg?raw=true)

The controller includes full CRUD logic along with desk availability validation in the `store()` method.

_Screenshot 6: Desk availability check (Проверка доступности рабочего места)_

![Desk availability check](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Desk%20availability%20check.jpg?raw=true)

***

## Blade Views

### Create View

A Bootstrap-styled form was used for reservation creation. Desk selection is provided via dropdown for existing desks, and status is limited to predefined values: _new, confirmed, cancelled_.

_Screenshot 7: Create form with dropdowns (Форма создания брони с выпадающими списками)_

![Create form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Create%20form.jpg?raw=true)

![Create form with dropdowns](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Create%20form%20with%20dropdowns.jpg?raw=true)

![Create form with dropdowns](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Create%20%20form%20%20with%20%20dropdowns.jpg?raw=true)

![Create form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Create%20form.jpg?raw=true)

### Index View

A styled table displays all reservations with options to view, edit, or delete.

_Screenshot 8: Reservation list table (Таблица с бронированиями)_

![Index table](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Index%20table.jpg?raw=true)

![Edit form with dropdowns](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Edit%20form%20with%20dropdowns.jpg?raw=true)

![Warning before delition of reservation](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Warning%20before%20delition%20of%20reservation.jpg?raw=true)

![Reservation was deleted](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Reservation%20was%20deleted.jpg?raw=true)

***

## GitHab push

_Screenshot 9: Successful push to GitHab

![Successful push to GitHab](https://github.com/MariaGena/Images-for-second-progect/blob/main/task5/Successful%20push%20to%20GitHab.jpg?raw=true)

***

## Conclusion

All required features were implemented according to the task:
- Reservation model and migration were created.
- Foreign key relationship with desks was defined.
- Complete CRUD was developed.
- Desk availability is validated before creating a reservation.
- Views were styled consistently with the rest of the application for a professional UI.