
# X_Additional Features, Fixes, and Testing of the Project

***

## Enhanced Sidebar Logic and Navigation

Conditional rendering was introduced in the navigation sidebar based on the user's role (`Auth::user()->role`). This prevents unauthorized access and simplifies layout management.

_Screenshot suggestion: sidebar with visible links for admin and hidden links for regular user_  
_Скрин: боковая панель с видимыми ссылками для администратора и скрытыми для обычного пользователя_

![Sidebar with visible links for admin and hidden links for regular user (admin interface)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/sidebar%20with%20visible%20links%20for%20admin%20and%20hidden%20links%20for%20regular%20user%20(admin%20interface).jpg?raw=true)

![Sidebar with visible links for admin and hidden links for regular user (regular user interface)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/sidebar%20with%20visible%20links%20for%20admin%20and%20hidden%20links%20for%20regular%20user%20(regular%20user%20interface).jpg?raw=true)

***

## Authenticated Username Handling

Access to `Auth::user()->name` was secured using null checks and the `optional()` helper, avoiding errors when accessed by guest users or during tests.

_Screenshot suggestion: display of username in header with guest access_  
_Скрин: отображение имени пользователя в хедере при доступе как гость_

***

## Test Stabilization

Test cases were updated to reflect new authorization requirements. Fixed the "Attempt to read property 'name' on null" error by securing user references.

_Screenshot suggestion: test case passing in PHPUnit_  
_Скрин: прохождение тестов в PHPUnit_

***

## Blade Template Logic Enhancements

Templates such as `sidebar.blade.php`, `navigation.blade.php`, and `footer.blade.php` were refactored to support both admin and regular user contexts, including multilingual support.

_Screenshot suggestion: multilingual navigation bar with user context_  
_Скрин: многоязычная навигационная панель с учетом роли пользователя_

***

## Localized Panel Titles and Labels

Dynamic panel headers were implemented using translation keys (e.g., `__('messages.key')`), adapting UI labels to user languages.

_Screenshot suggestion: dashboard with localized titles_  
_Скрин: панель с локализованными заголовками_

***

## Safe Component Rendering in Guest Mode

Checks were added to safely render dropdowns and panels based on user authentication status, crucial for guest users or during automated tests.

_Screenshot suggestion: dropdown menu hidden in guest mode_  
_Скрин: скрытое выпадающее меню в режиме гостя_

***

## Language Switcher via Blade and Controller

A dropdown for language selection was added in the navbar, with preferences handled via controller routes.

_Screenshot suggestion: language switcher in navbar_  
_Скрин: переключатель языка в навбаре_

***

## Desk Layout Snapshots

Snapshots allow saved desk layouts to be loaded by date. Dropdown menu lets users select snapshots, updating desk positions and statuses dynamically.

_Screenshot suggestion: snapshot selector and updated desk layout_  
_Скрин: выпадающий список снимков и обновленная карта столов_

***

## Linking `customers` to `users`

### _Description_
Originally, the tasks specified linking customers with reservations. However, no direct relationship between `users` and `customers` was included.

In this project:
- Each authenticated user is linked to exactly one customer profile (`user_id` foreign key).
- Reservation creation and validation logic references the currently authenticated user's customer data.

### _Implementation Snippet_
```php
$customer = $user->customer;
$validated['customer_id'] = $customer->id;
```

### _Screenshot Suggestion_
_Скриншот формы создания бронирования после входа пользователя, с уже связанной клиентской сущностью._

***

## Duration-Based Reservation Logic

### _Description_
The original task only required checking desk availability. However, duration control for reservations and time overlap validation were implemented as additional logic.

- The system checks if requested time and duration conflicts with existing reservations.
- Field `duration_hours` was introduced and validated (2–8 hours).
- Interface includes a `<select>` for choosing duration.

### _Screenshot Suggestion_
_Скриншот формы бронирования, показывающий выбор длительности и срабатывание ошибки при конфликте._

***

## Dynamic Desk Status Update Based on Time

### _Description_
While visual indicators for desk status were requested, real-time updates based on reservation times were not in the specification.

Implemented behavior:
- On reservation creation or cancellation, the desk’s `status` field is automatically updated based on whether the current time overlaps with any reservation.
- Possible statuses: `available`, `occupied`, `selected`.
- Changes apply without needing full page reload (AJAX logic included).

### _Relevant Code_
Located in:
- `ReservationController::updateDeskStatus`
- AJAX reload logic in Blade file `resources/views/desks/map.blade.php`

### _Screenshot Suggestion_
_Скриншот карты столов, где стол отмечен красным или зелёным в зависимости от времени._


***


## Real-time Desk Status Update via JS

A JavaScript snippet ensures desks dynamically update their status class, improving UI reliability during status changes.

_Screenshot suggestion: desk color change on map interaction_  
_Скрин: изменение цвета стола при взаимодействии на карте_

***

## Reservation Conflict Fixes

Warning messages about booking conflicts now reset automatically when selecting a different desk.

_Screenshot suggestion: cleared warning message after desk change_  
_Скрин: скрытое предупреждение после выбора другого стола_

***

## Snapshot Rendering Optimization

Snapshots are applied without full DOM reload, using the `updateDeskPositions()` function.

_Screenshot suggestion: snapshot loading without page refresh_  
_Скрин: загрузка снимка без перезагрузки страницы_

***

## Accurate Reservation Conflict Checking with Carbon

Carbon methods were used to validate reservation overlaps using full datetime precision.

_Screenshot suggestion: log output or modal showing conflict detection_  
_Скрин: модальное окно или лог с информацией о конфликте_

***

## Visual Differentiation for External Desks

External desks are styled with a blue background and dashed border, and are restricted from being moved.

_Screenshot suggestion: external desk visual style on map_  
_Скрин: внешний стол с синим фоном и пунктирной рамкой_

***

## Advanced Reservation Checks via AJAX

Implemented an AJAX call to `/reservations/check-conflict` for real-time conflict validation before submission, improving UX.

_Screenshot suggestion: warning message from AJAX result_  
_Скрин: сообщение о конфликте, полученное через AJAX_

***

## Reservation Conflict Notifications

Dynamic warnings are displayed in the modal if fields are incomplete or the desk is occupied.

_Screenshot suggestion: modal with dynamic conflict message_  
_Скрин: модальное окно с предупреждением о конфликте_

***

## Role-based Customer Interface

Regular users see only their profile, renamed menu items, and localized messages. Admins see all clients.

_Screenshot suggestion: user-specific client interface_  
_Скрин: интерфейс клиента, адаптированный под пользователя_

***

## Duplicate Client Prevention

Logic ensures one profile per user. Admins can't bind multiple clients to the same user.

_Screenshot suggestion: validation message on duplicate client attempt_  
_Скрин: сообщение об ошибке при попытке дублирования клиента_

***

## Fully Localized Client Interface

Added translations for all customer-related labels in English, Bulgarian, and German.

_Screenshot suggestion: client profile in different languages_  
_Скрин: клиентский профиль на разных языках_

***

## Modal Window Alignment

Modals were left-aligned for better visibility during editing and reservation actions.

_Screenshot suggestion: left-aligned modal view_  
_Скрин: модальное окно, смещенное влево_

***

## Dynamic Filtering by Date and Time

Color-coded availability is shown dynamically as users select date, time, and duration.

_Screenshot suggestion: map update after date/time selection_  
_Скрин: карта с обновленной раскраской после выбора даты и времени_

***

## Selected Status for Temporary Bookings

Desks can be marked as `selected` for 15-minute temporary reservation. Visual style: orange (standard) or orange border (external).

_Screenshot suggestion: desk in "selected" state_  
_Скрин: стол в статусе "selected"_

***

## Booking Logic with Full Datetime Precision

Booking logic uses full datetime (not just time) to handle edge cases around midnight.

_Screenshot suggestion: timeline or code showing datetime logic_  
_Скрин: визуализация логики бронирования по datetime_

***

## Booking Conflict Check on Selected Desks

Prevents selecting desks already marked as `selected`.

_Screenshot suggestion: error message when re-selecting selected desk_  
_Скрин: сообщение об ошибке при повторном выборе выбранного стола_

***

## phpMyAdmin Data Check

Manual DB inspection via phpMyAdmin revealed issues like desks resetting at midnight.

_Screenshot suggestion: phpMyAdmin view of reservation table_  
_Скрин: таблица бронирований в phpMyAdmin_

***

## Dockerization and AWS Deployment

Project was dockerized and deployed to Amazon hosting, ensuring portability and scalability.

_Screenshot suggestion: AWS instance dashboard with running app_  
_Скрин: панель управления AWS с работающим приложением_

***

## Checklist-based Testing

Project was tested using a custom checklist to ensure feature completeness and bug-free operation.

_Screenshot suggestion: checklist or test results document_  
_Скрин: документ с чеклистом тестирования_

***


## Conclusion

The project was significantly enhanced through the implementation of additional features, fixes, and user interface improvements. These efforts collectively strengthened key areas of the system:

- **Usability**: 
  Role-based UI adaptations, multilingual support, and improved navigation contributed to a more intuitive and accessible interface.

- **Stability**: 
  Real-time conflict detection, accurate datetime logic, and consistent data validation improved the system’s reliability.

- **Interface Improvements**: 
  Dynamic desk management, snapshot functionality, and the selected status logic allowed for responsive and efficient interactions.

- **Feature Robustness**: 
  Integration of features like temporary reservations, dynamic map updates, and AJAX-driven interactions increased functional depth.

- **Testing and Deployment**: 
  Thorough checklist-based testing and Dockerized deployment to AWS confirmed the system’s readiness for production use.

_These improvements contributed to a more stable, user-friendly, and deployment-ready reservation system._



***

## Hosting Access Details

### Admin Access
- **URL:** http://51.21.181.196:8000/
- **Username:** `admin@example.com`
- **Password:** `AdminSecure123!`

_Screenshot suggestion: admin panel dashboard_  
_Скрин: панель управления для администратора_

### User Access
- **URL:** http://51.21.181.196:8000/
- **Username:** `user@example.com`
- **Password:** `UserSecure123!`

_Screenshot suggestion: user dashboard with personal profile view_  
_Скрин: пользовательская панель с отображением профиля_

***

## Checklist Document

- **Link to Checklist:** [View Testing Checklist](https://yourappdomain.com/checklist.pdf](https://docs.google.com/spreadsheets/d/1Vrpbd4agkEtmEt3mp9fs9AXZCUAGcZ1EvI4e2756oJg/edit?usp=sharing))

_Screenshot suggestion: opened checklist document in browser_  
_Скрин: открытый чеклист в браузере_

![Checklist or test results document](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Checklist%20or%20test%20results%20document.jpg?raw=true)

