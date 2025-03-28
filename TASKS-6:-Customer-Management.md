
# Task Report: Customer Management

***

## Database Architecture Adjustment

After completing Task 5, it was discovered that the structure of the `reservations` table did not fully align with the overall database architecture. For example, the `reservations` table included a `contact` column, which was not present in the architectural plan. More importantly, the `reservations` table was only connected to the `desks` table, whereas the architecture required it to be linked to both the `desks` and `customers` tables through foreign keys.

In Task 5, the field `customer_name` was used, which accepted input manually and was not linked to the `customers` table. However, the architecture required a foreign key `customer_id`.

To begin Task 6, the migration of the `reservations` table was rolled back. Then, the migration file was updated to match the architecture, including foreign keys to both the `desks` and `customers` tables. Following that, the migration was re-run, including both `reservations` and `customers` tables.

The following files were also updated accordingly:
- `app/Models/Reservation.php`
- `app/Http/Controllers/ReservationController.php`
- Blade templates for `reservations`

***

## Task 1: Customer Model and Migration

A new model and migration for the `Customer` entity were created with the following attributes:

- `id`
- `name`
- `email`
- `phone`
- `preferred_language`

Validation rules were implemented to ensure input correctness. The email field is unique, and all fields except `preferred_language` are required.

_Screenshot 1: Customer table migration_  

![Customer table migration code](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20table%20migration%20code.jpg?raw=true)

_Screenshot 2: Successful migration of customers table_  

![Successful migration of customers table](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Successful%20migration%20of%20%20customers%20table.jpg?raw=true)

_Screenshot 3: Customer model with fillable attributes and relationship_

![Customer model with fillable and relationship](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20model%20with%20fillable%20and%20relationship.jpg?raw=true)

***

## Task 2: Customer CRUD Interface

A fully functional CRUD interface for managing customers was developed:

- `CustomerController` was created with methods for listing, creating, editing, updating, and deleting customers.
- Views were added for listing (`index.blade.php`), creating (`create.blade.php`), and editing (`edit.blade.php`) customers.
- Routes were defined using the `resource` method.

_Screenshot 6: CustomerController with CRUD logic_  

![CustomerController with CRUD](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/CustomerController%20with%20CRUD.jpg?raw=true)

![CustomerController with CRUD](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20Controller%20with%20CRUD.jpg?raw=true)

_Screenshot 7: Customer routes in web.php_  

![Customer routes in web.php file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20routes%20in%20web.php%20file.jpg?raw=true)

_Screenshot 8: Customer list Blade view_  

![Customer list Blade view](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20list%20Blade%20view.jpg?raw=true)

_Screenshot 9: Create customer form_  

![Create customer form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Create%20customer%20form.jpg?raw=true)

_Screenshot 10: Customer was created 

![Customer was created](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20was%20created.jpg?raw=true)

_Screenshot 11: Edit customer form_

![Edit customer form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Edit%20customer%20form.jpg?raw=true)

_Screenshot 12: Customer was updated

![Customer was updated](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20was%20updated.jpg?raw=true)

_Screenshot 13: Warning before deletion of customer

![Warning before deletion of customer](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Warning%20before%20deletion%20of%20customer.jpg?raw=true)

_Screenshot 14: Customer was deleted

![Customer was deleted](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Customer%20was%20deleted.jpg?raw=true)

***

## Linking Customers to Reservations

The `reservations` table was updated to include a `customer_id` foreign key. The `Reservation` model was updated to define the `customer()` relationship. The `ReservationController` and related views were refactored to use `customer_id` instead of manual `customer_name` and `contact` inputs.

_Screenshot 15: Successful migration with `customer_id` foreign key_ 

![Successful migration with customer_id foreign key](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Successful%20migration%20with%20customer_id%20foreign%20key.jpg?raw=true)
 
_Screenshot 16: Reservation model with `customer()` relationship_

![Reservation model with customer() relationship.jpg](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Reservation%20model%20with%20%20customer()%20relationship.jpg?raw=true)

***

## GitHab push

![Successful push to GitHab](https://github.com/MariaGena/Images-for-second-progect/blob/main/task6/Successful%20push%20to%20GitHab.jpg?raw=true)

***


## Conclusion

The structure of the `reservations` table was aligned with the architectural design of the database. A complete Customer model and CRUD interface were implemented. All necessary connections between `customers` and `reservations` were established via foreign keys, and all related controllers and views were updated to reflect this integration. This setup ensures consistency with the database design and improves the reliability of customer data management.

