# Detailed Report: Language Management & Dynamic Language Switching

## Task 1: Language Management

### Step 1: Migration for Languages Table
A migration was created to define the `languages` table with the following fields:
- `id` (Primary Key)
- `code` (e.g., en, ru, bg)
- `name` (e.g., English, Russian)
- `timestamps` (`created_at`, `updated_at`)

This allows structured storage and referencing of all available interface languages.

### Step 2: Language Model
A corresponding Eloquent model `Language` was implemented in `app/Models/Language.php`.  
Mass assignment protection was enabled by specifying `fillable` fields: `code` and `name`.

### Step 3: Language Controller & Routes
A RESTful `LanguageController` was created using:
```bash
php artisan make:controller LanguageController --resource
```
All CRUD routes were defined using `Route::resource('languages', LanguageController::class);`.

### Step 4: Language Views
Three Blade views were developed for user interaction:

- _languages/create.blade.php_ – A form for adding a new language.

_Screenshot: Create language form_  


![Create language form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/Create%20language%20form.jpg?raw=true)

- _languages/index.blade.php_ – Displays the list of all languages with options to add, edit, or delete.

_Screenshot: Language list interface with Edit/Delete options_  


![Language list interface with Edit and Delete options](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/Language%20list%20interface%20with%20Edit%20and%20Delete%20options.jpg?raw=true)

- _languages/edit.blade.php_ – A form for editing an existing language.

_Screenshot: Edit language form_  


![Edit language form](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/Edit%20language%20form.jpg?raw=true)

***

## Task 2: Dynamic Language Switching

### Step 1: Language Switcher in Header
A language dropdown was added to the header layout.  
When the user selects a language, it is stored in the session and applied on the next page load.

_Screenshot: Language selector in header_  


![Language selector in header](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/Language%20selector%20in%20header.jpg?raw=true)

### Step 2: Middleware for Language Persistence
Middleware `SetAppLocale` was created to persist the language selection across the session.  
It also switches to the customer's `preferred_language` during reservation creation.

_Screenshot: Middleware logic that sets the app locale_  


![Middleware logic that sets the app locale](https://github.com/MariaGena/Images-for-second-progect/raw/main/task8/Middleware%20logic%20that%20sets%20the%20app%20locale.jpg?raw=true)

### Step 3: Customer Language Selection
The customer creation form includes a dropdown populated with available languages from the database.

_Screenshot: Customer creation form with language selection_  


![Customer creation form with language selection](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/Customer%20creation%20form%20with%20language%20selection.jpg?raw=true)

![Customer was created](https://github.com/MariaGena/Images-for-second-progect/raw/main/task8/The%20selected%20language%20is%20saved%20in%20the%20%60preferred_language%60%20column%20of%20the%20%60customers%60%20table.jpg?raw=true)

The selected language is saved in the `preferred_language` column of the `customers` table.

***

## Real Interface Example

### Notifications Based on Language
If a customer has `preferred_language = bg`, and templates exist for `bg`, the notification appears in Bulgarian.

_Screenshot: Dashboard with Bulgarian and default messages_  


![Dashboard with Bulgarian and default messages](https://github.com/MariaGena/Images-for-second-progect/raw/main/task8/Reservation%20of%20desk%20by%20customer%20that%20selected%20bulgarian%20language.jpg?raw=true)

![Dashboard with Bulgarian and default messages](https://github.com/MariaGena/Images-for-second-progect/raw/main/task8/Reservation%20of%20desk%20%20by%20%20customer%20%20that%20selected%20bulgarian%20language.jpg?raw=true)

![Dashboard with Bulgarian and default messages](https://github.com/MariaGena/Images-for-second-progect/raw/main/task8/Dashboard%20with%20Bulgarian%20message.jpg?raw=true)

If a template does not exist for the chosen language, a default message is shown.

***

## Dynamic Language Impact Examples

### Step 1: Desk Status Translations
Desk statuses such as _available_, _occupied_, _selected_ are dynamically translated using Laravel localization files.

_Screenshot: desks/index.blade.php with status translations in RU and EN_  


![Desks index.blade.php with status translations in EN.](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/desks%20index.blade.php%20with%20status%20translations%20in%20EN.jpg?raw=true)

![Desks index.blade.php with status translations in RU](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/desks%20index.blade.php%20with%20status%20translations%20in%20RU.jpg?raw=true)

### Step 2: Reservation Status Translations
Reservation statuses (_new_, _confirmed_, _cancelled_) are translated dynamically as well.

_Screenshot: reservations/index.blade.php with status translations_  


![Reservations index.blade.php with status translations](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/reservations%20index.blade.php%20with%20status%20translations.jpg?raw=true)

![Reservations index.blade.php with status translations](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/reservations%20%20index.blade.php%20with%20status%20translations.jpg?raw=true)

### Step 3: Role Translation via Translations Table
The roles table dynamically translates `role_name` using the `translations` table.

_Screenshot: translations/index.blade.php_  
_Скриншот: таблица переводов с ключами для ролей_

![index.blade.php translations list](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/index.blade.php%20translations%20list.jpg?raw=true)

_Screenshot: roles/index.blade.php with translated role names_  
_Скриншот: таблица ролей с отображением переведённых названий_

![roles index.blade.php with translated role names (EN)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/roles%20index.blade.php%20with%20translated%20role%20names%20(EN).jpg?raw=true)

![roles index.blade.php with translated role names (RU)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task8/roles%20index.blade.php%20with%20translated%20role%20names%20(RU).jpg?raw=true)

***

## Conclusion

Language management and switching features were fully implemented:
- CRUD interface for languages is functional and intuitive.
- Dynamic language switching works using session and a dropdown in the UI.
- Customer language preference affects displayed content and reservation status translations.
- Role names can also be translated without altering DB schema using the custom `translations` table.

These features support scalability and extensibility of the multilingual system in the Laravel application.