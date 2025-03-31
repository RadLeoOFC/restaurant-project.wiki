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

### Step 1: Reservation in Russian
Reservation created with `preferred_language = ru` does not have a predefined template and shows fallback/default message.

_Screenshot: dashboard showing Default reservation message + Russian_  
_Скриншот: дашборд с сообщением на русском и дефолтным текстом_

### Step 2: Reservation in Bulgarian
A notification template existed for `bg` language, and the message was shown correctly.

_Screenshot: dashboard with Bulgarian notification_  
_Скриншот: дашборд с уведомлением на болгарском_

***

## Conclusion

Language management and switching features were fully implemented:
- CRUD interface for languages is functional and intuitive.
- Dynamic language switching works using session and a dropdown in the UI.
- The customer’s language preference affects reservation notifications.

While messages currently rely on a manually maintained `notification_templates` table, further improvements can include integrating automatic translation services (e.g. Google Translate API) for scalability.