# Task Report: Language Management & Dynamic Language Switching

## Task 1: Language Management

### Step 1: Creating the Languages Table
A migration was created to generate a `languages` table with the following fields: `id`, `code`, `name`, `created_at`, and `updated_at`.

### Step 2: Implementing the Language Model
A model `Language` was created to interact with the table. Fillable fields include `code` and `name`.

### Step 3: Building the CRUD Interface
CRUD operations were implemented through a controller and corresponding Blade views.

_Screenshot: languages/index.blade.php showing language list and controls_  
_Скриншот: интерфейс списка языков с кнопками Add, Edit, Delete_

### Step 4: Language Creation Form
A form was created to allow users to add new languages.

_Screenshot: languages/create.blade.php_  
_Скриншот: форма добавления нового языка_

### Step 5: Language Edit Form
A form to edit existing languages was added.

_Screenshot: languages/edit.blade.php_  
_Скриншот: форма редактирования языка_

***

## Task 2: Dynamic Language Switching

### Step 1: Dropdown Language Selector in Header
A language selector was added to the navbar to allow changing the language dynamically.

_Screenshot: header dropdown language switch_  
_Скриншот: выпадающий список языков в шапке_

### Step 2: Persisting Language Preference
Middleware `SetAppLocale` was implemented to apply and remember selected language using session.

### Step 3: Integration in Forms
The `preferred_language` field in the `customers` table is used to auto-set the language during reservation creation.

_Screenshot: customer create form with language dropdown_  
_Скриншот: форма создания клиента с выбором языка_

***

## Dynamic Language Impact Examples

### Step 1: Desk Status Translations
Desk statuses such as _available_, _occupied_, _selected_ are dynamically translated using Laravel localization files.

_Screenshot: desks/index.blade.php with status translations in RU and EN_  
_Скриншот: таблица столов с переводом статусов на русском и английском_

### Step 2: Reservation Status Translations
Reservation statuses (_new_, _confirmed_, _cancelled_) are translated dynamically as well.

_Screenshot: reservations/index.blade.php with status translations_  
_Скриншот: таблица бронирований с переводами статусов_

### Step 3: Role Translation via Translations Table
The roles table dynamically translates `role_name` using the `translations` table.

_Screenshot: translations/index.blade.php_  
_Скриншот: таблица переводов с ключами для ролей_

_Screenshot: roles/index.blade.php with translated role names_  
_Скриншот: таблица ролей с отображением переведённых названий_

***

## Conclusion

Language management and switching features were fully implemented:
- CRUD interface for languages is functional and intuitive.
- Dynamic language switching works using session and a dropdown in the UI.
- Customer language preference affects displayed content and reservation status translations.
- Role names can also be translated without altering DB schema using the custom `translations` table.

These features support scalability and extensibility of the multilingual system in the Laravel application.