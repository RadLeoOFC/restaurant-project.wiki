
# X_Additional Features, Fixes, and Testing of the Project

***

## Enhanced Sidebar Logic and Navigation

Conditional rendering was introduced in the navigation sidebar based on the user's role (`Auth::user()->role`). This prevents unauthorized access and simplifies layout management.

_Screenshot suggestion: sidebar with visible links for admin and hidden links for regular user_  
_Скрин: боковая панель с видимыми ссылками для администратора и скрытыми для обычного пользователя_

![Sidebar with visible links for admin and hidden links for regular user (admin interface)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/sidebar%20with%20visible%20links%20for%20admin%20and%20hidden%20links%20for%20regular%20user%20(admin%20interface).jpg?raw=true)

![Sidebar with visible links for admin and hidden links for regular user (regular user interface)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/sidebar%20with%20visible%20links%20for%20admin%20and%20hidden%20links%20for%20regular%20user%20(regular%20user%20interface).jpg?raw=true)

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

![Reservation creation form after the user logs in, with the client entity already linked](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Reservation%20creation%20form%20after%20the%20user%20logs%20in,%20with%20the%20client%20entity%20already%20linked..jpg?raw=true)

***

## Duration-Based Reservation Logic

### _Description_
The original task only required checking desk availability. However, duration control for reservations and time overlap validation were implemented as additional logic.

- The system checks if requested time and duration conflicts with existing reservations.
- Field `duration_hours` was introduced and validated (2–8 hours).
- Interface includes a `<select>` for choosing duration.

### _Screenshot Suggestion_
_Скриншот формы бронирования, показывающий выбор длительности и срабатывание ошибки при конфликте._

![Reservation form showing the duration selection and the error triggered when there is a conflict](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Reservation%20form%20showing%20the%20duration%20selection%20and%20the%20error%20triggered%20when%20there%20is%20a%20conflict.jpg?raw=true)

![Reservation form showing the duration selection and the error triggered when there is a conflict](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Reservation%20form%20showing%20the%20duration%20selection%20and%20the%20error%20triggered%20when%20there%20is%20a%20conflict..jpg?raw=true)

***

## Real-time Desk Status Update via JS

A JavaScript snippet ensures desks dynamically update their status class, improving UI reliability during status changes.

_Screenshot suggestion: desk color change on map interaction_  
_Скрин: изменение цвета стола при взаимодействии на карте_

![Desk color change on map interaction (before start)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20color%20change%20on%20map%20interaction%20(before%20start).jpg?raw=true)

![Desk color change on map interaction (click moment)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20color%20change%20on%20map%20interaction%20(click%20moment).jpg?raw=true)

![Desk color change on map interaction](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20color%20change%20on%20map%20interaction.jpg?raw=true)

***

## Reservation Conflict Notifications

Dynamic warnings are displayed in the modal if fields are incomplete or the desk is occupied.

_Screenshot suggestion: modal with dynamic conflict message_  
_Скрин: модальное окно с предупреждением о конфликте_

![Modal with dynamic conflict message](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Modal%20with%20dynamic%20conflict%20message.jpg?raw=true)
***

## Advanced Reservation Checks via AJAX

Implemented an AJAX call to `/reservations/check-conflict` for real-time conflict validation before submission, improving UX.

_Screenshot suggestion: warning message from AJAX result_  
_Скрин: сообщение о конфликте, полученное через AJAX_

![Warning message to user without customer profile](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Warning%20message%20to%20user%20without%20customer%20profile.jpg?raw=true)

***

## Reservation Conflict Fixes

Warning messages about booking conflicts now reset automatically when selecting a different desk.

_Screenshot suggestion: cleared warning message after desk change_  
_Скрин: скрытое предупреждение после выбора другого стола_

![Cleared warning message after desk change](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Cleared%20warning%20message%20after%20desk%20change.jpg?raw=true)

***

## Role-based Customer Interface

Regular users see only their profile, renamed menu items, and localized messages. Admins see all clients.

_Screenshot suggestion: user-specific client interface_  
_Скрин: интерфейс клиента, адаптированный под пользователя_

![User-specific customers interface (Regular user)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/User-specific%20customers%20interface%20(Regular%20user).jpg?raw=true)

![User-specific customers interface (Admin).](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/User-specific%20customers%20interface%20(Admin).jpg?raw=true)

***

## Duplicate Client Prevention

Logic ensures one profile per user. Admins can't bind multiple clients to the same user.

_Screenshot suggestion: validation message on duplicate client attempt_  
_Скрин: сообщение об ошибке при попытке дублирования клиента_

![Validation message on duplicate client attempt](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Validation%20message%20on%20duplicate%20client%20attempt.jpg?raw=true)

***

## Fully Localized Client Interface

Added translations for all customer-related labels in English, Bulgarian, and German.

_Screenshot suggestion: client profile in different languages_  
_Скрин: клиентский профиль на разных языках_

![Client profile in different languages (bg)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Client%20profile%20in%20different%20languages%20(bg).jpg?raw=true)

![Client profile in different languages (ru)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Client%20profile%20in%20different%20languages%20(ru).jpg?raw=true)

***

## Modal Window Alignment

Modals were left-aligned for better visibility during editing and reservation actions.

_Screenshot suggestion: left-aligned modal view_  
_Скрин: модальное окно, смещенное влево_

![left-aligned modal view](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/left-aligned%20modal%20view.jpg?raw=true)

***

## Dynamic Filtering by Date and Time

Color-coded availability is shown dynamically as users select date, time, and duration.

_Screenshot suggestion: map update after date/time selection_  
_Скрин: карта с обновленной раскраской после выбора даты и времени_

![Desk color change on map interaction (after the desk was reserved)](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20color%20change%20on%20map%20interaction%20(after%20the%20desk%20was%20reserved).jpg?raw=true)

***

## Selected Status for Temporary Bookings

Desks can be marked as `selected` for 15-minute temporary reservation. Visual style: orange (standard) or orange border (external).

_Screenshot suggestion: desk in "selected" state_  
_Скрин: стол в статусе "selected"_

![Desk in selected status](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20in%20selected%20status.jpg?raw=true)

![Desk in the selected status](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Desk%20in%20the%20selected%20status.jpg?raw=true)

***

## Booking Logic with Full Datetime Precision

Booking logic uses full datetime (not just time) to handle edge cases around midnight.

_Screenshot suggestion: timeline or code showing datetime logic_  
_Скрин: визуализация логики бронирования по datetime_

![Timeline or code showing datetime logic](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Timeline%20or%20code%20showing%20datetime%20logic.jpg?raw=true)

***

## phpMyAdmin Data Check

Manual DB inspection via phpMyAdmin revealed issues like desks resetting at midnight.

_Screenshot suggestion: phpMyAdmin view of reservation table_  
_Скрин: таблица бронирований в phpMyAdmin_

![phpMyAdmin view of reservation table](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/phpMyAdmin%20view%20of%20reservation%20table.jpg?raw=true)

***

## Dockerization and AWS Deployment

Project was dockerized and deployed to Amazon hosting, ensuring portability and scalability.

_Screenshot suggestion: AWS instance dashboard with running app_  
_Скрин: панель управления AWS с работающим приложением_

![AWS instance dashboard with running app](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/AWS%20instance%20dashboard%20with%20running%20app_.jpg?raw=true)

![AWS instance dashboard with running app](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/AWS%20instance%20dashboard%20with%20running%20app.jpg?raw=true)

***

## Checklist-based Testing

Project was tested using a custom checklist to ensure feature completeness and bug-free operation.

_Screenshot suggestion: checklist or test results document_  
_Скрин: документ с чеклистом тестирования_

![Checklist or test results document](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Checklist%20or%20test%20results%20document.jpg?raw=true)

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

### User Access
- **URL:** http://51.21.181.196:8000/
- **Username:** `user@example.com`
- **Password:** `UserSecure123!`


_Screenshot suggestion: admin panel dashboard_  
_Скрин: панель управления для администратора_

_Screenshot suggestion: user dashboard with personal profile view_  
_Скрин: пользовательская панель с отображением профиля_

***

## Checklist Document

- **Link to Checklist:** [View Testing Checklist](https://docs.google.com/spreadsheets/d/1Vrpbd4agkEtmEt3mp9fs9AXZCUAGcZ1EvI4e2756oJg/edit?usp=sharing)

_Screenshot suggestion: opened checklist document in browser_  
_Скрин: открытый чеклист в браузере_

![Checklist or test results document](https://github.com/MariaGena/Images-for-second-progect/blob/main/TASK%2010++/Checklist%20or%20test%20results%20document.jpg?raw=true)

