
# Task 7: Notification Setup and Management

***

## Task 1: Notification Setup

_Laravel's built-in notification system was integrated into the project to handle reservation-related events such as creation, update, and cancellation._

### Steps:

1. **Created a Notification Class**

   A custom notification class `ReservationNotification` was created using:
   ```
   php artisan make:notification ReservationNotification
   ```

   _*Screenshot: contents of app/Notifications/ReservationNotification.php*_

   _*Скриншот: содержимое файла app/Notifications/ReservationNotification.php*_

![Contents of ReservationNotification.php file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/contents%20of%20ReservationNotification.php%20file.jpg?raw=true)

2. **Updated ReservationController**

   In the `ReservationController`, notifications were triggered during the `store`, `update`, and `destroy` actions using:

   ```php
   $user->notify(new ReservationNotification(...));
   ```

   _*Screenshot: ReservationController.php with notification logic in store/update/destroy*_

   _*Скриншот: файл ReservationController.php с уведомлениями в store/update/destroy*_

![Reservation Controller.php with notification logic in method store()](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/Reservation%20Controller.php%20with%20notification%20logic%20in%20method%20store().jpg?raw=true)

![ReservationController.php with notification logic in update()](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/ReservationController.php%20with%20notification%20logic%20in%20update().jpg?raw=true)

![ReservationController.php with notification logic in method destroy()](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/ReservationController.php%20with%20notification%20logic%20in%20method%20destroy().jpg?raw=true)

3. **Generated Notification Table**

   The following commands were executed to create the notifications table:

   ```
   php artisan notifications:table
   php artisan migrate
   ```

   _*Screenshot: migration file and phpMyAdmin table `notifications`*_

   _*Скриншот: файл миграции и таблица `notifications` в phpMyAdmin*_

![migration notifications file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/migration%20notifications%20file.jpg?raw=true)

![phpMyAdmin table notifications](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/phpMyAdmin%20table%20notifications.jpg?raw=true)

4. **Verified Notification Triggering**

   Notifications appeared in the database after creating and updating reservations.

   _*Screenshot: `notifications` table in phpMyAdmin with rows for created/updated events*_

   _*Скриншот: таблица `notifications` в phpMyAdmin с уведомлениями*_

![Notifications table in phpMyAdmin with rows for created and updated events](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/notifications%20table%20in%20phpMyAdmin%20with%20rows%20for%20created%20and%20updated%20events.jpg?raw=true)

5. **Displayed Notifications on Dashboard**

   Notifications were retrieved using `auth()->user()->notifications` and displayed on the dashboard.

   _*Screenshot: dashboard page with notifications rendered above the heading*_

   _*Скриншот: страница dashboard с отображаемыми уведомлениями*_

![Dashboard page with notifications rendered above the heading](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/Dashboard%20page%20with%20notifications%20rendered%20above%20the%20heading.jpg?raw=true)

***

## Task 2: Notification Management

_Created a system to manage multilingual notification templates._

### Steps:

1. **Created NotificationTemplate Model**

   A model and migration were created:

   ```
   php artisan make:model NotificationTemplate -mcr
   ```

   _*Screenshot: contents of NotificationTemplate.php and migration structure*_

   _*Скриншот: модель NotificationTemplate.php и структура миграции*_

![NotificationTemplate migration structure](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/NotificationTemplate%20migration%20structure.jpg?raw=true)

![NotificationTemplate.php model](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/NotificationTemplate.php%20model.jpg?raw=true)

2. **Defined Migration Structure**

   Table included fields: `key`, `language_code`, `title`, `body`.

   _*Screenshot: phpMyAdmin table structure for notification_templates*_

   _*Скриншот: структура таблицы notification_templates в phpMyAdmin*_

![phpMyAdmin table structure for notification_templates](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/phpMyAdmin%20table%20structure%20for%20notification_templates.jpg?raw=true)

3. **Built CRUD Interface**

   Implemented full CRUD via NotificationTemplateController and Blade views:
   - `index.blade.php` for listing
   - `create.blade.php` for creation
   - `edit.blade.php` for editing

   _*Screenshot: form to create a notification template*_

   _*Скриншот: форма создания шаблона уведомления*_

![Form to create a notification template](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/Form%20to%20create%20a%20notification%20template.jpg?raw=true)

   _*Screenshot: form to edit a notification template*_

   _*Скриншот: форма редактирования шаблона уведомления*_

![Form to edit a notification template](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/Form%20to%20edit%20a%20notification%20template.jpg?raw=true)

   _*Screenshot: list of templates with edit/delete buttons*_

   _*Скриншот: список шаблонов с кнопками редактирования и удаления*_

![List of templates with edit and delete buttons](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/List%20of%20templates%20with%20edit%20and%20delete%20buttons.jpg?raw=true)

4. **Multilingual Notification Support**

   Text for notifications was dynamically fetched using:

   ```php
   private function getNotificationMessage($key)
   {
       $language = auth()->user()->preferred_language ?? 'en';
       $template = NotificationTemplate::where('key', $key)
           ->where('language_code', $language)
           ->first();

       return $template->body ?? ucfirst(str_replace('_', ' ', $key)) . '.';
   }
   ```

   _*Screenshot: controller showing getNotificationMessage method usage*_

   _*Скриншот: контроллер с методом getNotificationMessage и его использованием*_

![Controller showing getNotificationMessage method usage](https://github.com/MariaGena/Images-for-second-progect/blob/main/task7/controller%20showing%20getNotificationMessage%20method%20usage.jpg?raw=true)

***

## Conclusion

The notification system is successfully integrated, providing feedback for all key reservation actions (creation, update, cancellation). A dedicated CRUD interface was built for managing multilingual notification templates, allowing customization and localization of messages. This setup lays a strong foundation for extending notification logic and multi-language support in future tasks.

