
# Laravel Reservation Reporting System

## _Task Overview_

This project implements a reservation analytics and reporting system using Laravel, integrating Chart.js for dynamic chart visualization. It consists of two primary tasks:

- _Task 1: Reporting Model_
  - Reporting functionality for reservation data filtered by period (daily, weekly, monthly, yearly).
  - CRUD interface for managing custom report templates.

- _Task 2: Interactive Charts_
  - Integration of Chart.js to visualize data.
  - Dynamic filtering based on the selected period type.

***

## _1. Database Migrations and Models_

### _ReportTemplate Model and Migration_
The `ReportTemplate` model manages templates for reusable filters.

_Insert screenshot of `app/Models/ReportTemplate.php`_  
_**Скриншот модели ReportTemplate**_

![ReportTemplate.php model file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/ReportTemplate.php%20model%20file.jpg?raw=true)

_Insert screenshot of `database/migrations/xxxx_xx_xx_create_report_templates_table.php`_  
_**Скриншот миграции для таблицы report_templates**_

![Report Templates migration file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Report%20Templates%20Table%20migration%20file.jpg?raw=true)

***

## _2. Routes Setup_

Routes were registered in the `web.php` and `api.php` files.

### _Web Routes_
- `/reports/{type}`: displays a chart for the given period.
- `/report-templates`: routes for CRUD operations on report templates.

_Insert screenshot of `routes/web.php`_  
_**Скриншот маршрутов web.php**_

![Routes for reports](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Routes%20for%20reports.jpg?raw=true)

***

## _3. Controller Logic_

### _ReportController_
This controller handles data generation and chart responses.

- `generate($type)`: displays the report chart.
- `chartData(Request $request)`: returns reservation counts grouped by date.

_Insert screenshot of `app/Http/Controllers/ReportController.php`_  
_**Скриншот контроллера ReportController**_

![Screenshot of the Report Controller file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20Report%20Controller%20file.jpg?raw=true)

![Screenshot of the ReportController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20ReportController%20file.jpg?raw=true)

![Screenshot of the ReportController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20%20of%20%20the%20%20ReportController%20%20file.jpg?raw=true)

### _ReportTemplateController_
Handles creation, editing, and deletion of report templates.

_Insert screenshot of `app/Http/Controllers/ReportTemplateController.php`_  
_**Скриншот контроллера ReportTemplateController**_

![Screenshot of the ReportTemplateController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20ReportTemplateController%20file.jpg?raw=true)

![Screenshot of the ReportTemplateController file](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20%20the%20ReportTemplateController%20file.jpg?raw=true)

***

## _4. Blade View - Report Chart Page_

The main Blade view at `resources/views/reports/show.blade.php` renders a dropdown to select period and a canvas element for the Chart.js visualization.

- Uses JavaScript to dynamically fetch and update chart data.
- Chart styling is handled with custom CSS.

_Insert screenshot of `resources/views/reports/show.blade.php`_  
_**Скриншот Blade-шаблона с графиком**_

![Screenshot showing how the chart appears in the browser with the data loaded (Daily)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20showing%20how%20the%20chart%20appears%20in%20the%20browser%20with%20the%20data%20loaded%20(Daily).jpg?raw=true)

![Additional screenshot showing how the chart appears in the browser with the data loaded. (Weekly)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Additional%20screenshot%20showing%20how%20the%20chart%20appears%20in%20the%20browser%20with%20the%20data%20loaded.%20(Weekly).jpg?raw=true)

![Additional screenshot showing how the chart appears in the browser with the data loaded. (Monthly)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Additional%20screenshot%20showing%20how%20the%20chart%20appears%20in%20the%20browser%20with%20the%20data%20loaded.%20(Monthly).jpg?raw=true)

![Additional screenshot showing how the chart appears in the browser with the data loaded. (Yearly)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Additional%20screenshot%20showing%20how%20the%20chart%20appears%20in%20the%20browser%20with%20the%20data%20loaded.%20(Yearly).jpg?raw=true)

_Additional screenshots showing how the chart appears in the browser with the data loaded._

***

## _5. Blade View - Report Templates Management_

Located at `resources/views/report_templates/index.blade.php`, this view displays a list of templates with the ability to edit or delete them.

_Insert screenshot of `resources/views/report_templates/index.blade.php`_  
_**Скриншот Blade-шаблона управления шаблонами**_

![Screenshot of the report template management form (creation form)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20report%20template%20management%20form%20(creation%20form).jpg?raw=true)

![Screenshot of the report template management form (report tamplates list)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20report%20template%20management%20form%20(report%20tamplates%20list).jpg?raw=true)

![Screenshot of the report template management form (edit form)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Screenshot%20of%20the%20report%20template%20management%20form%20(edit%20form).jpg?raw=true)

***

## _6. Chart.js Integration_

The line chart in the report is rendered using Chart.js with customized options:
- Responsive layout
- Dynamic labels and datasets
- Period selection dropdown triggers updates

_Insert screenshot of a visible Chart.js graph in browser_  
_**Скриншот готового графика в интерфейсе**_

![Insert screenshot of a visible Chart.js graph in browser](https://github.com/MariaGena/Images-for-second-progect/blob/main/task10/Insert%20screenshot%20of%20a%20visible%20Chart.js%20graph%20in%20browser.jpg?raw=true)

***

## _7. Color Customization (Business Requirement)_

The reservation chart was styled to maintain a consistent **blue fill** for the data, while external table status is only reflected through **border color**, not the fill color.

***

## _Conclusion_

This Laravel application successfully implements a modular and extensible reservation reporting system with interactive visualization and reusable template features. The architecture is clean, with separation between models, controllers, views, and API logic, ensuring scalability and ease of maintenance.

