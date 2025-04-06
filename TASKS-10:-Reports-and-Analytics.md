
# Laravel Reservation Analytics Report

_This document provides a step-by-step walkthrough of the development process for reporting and analytics functionalities using Laravel and Chart.js._

***

## Task Overview

**Task 1: Reporting Model**

- Develop reporting functionalities for reservation data (daily, weekly, monthly, yearly).
- Implement CRUD operations for custom report templates.

**Task 2: Interactive Charts**

- Integrate Chart.js for visualizing reservation analytics.
- Implement interactive filtering for analytics data.

***

## Step 1: Creating the Reporting Controller

Created `ReportController.php` with two key methods:
- `generate($type)` – returns a view with the chart type.
- `chartData(Request $request)` – fetches and returns the JSON data used by Chart.js.

*** 

## Step 2: Setting Up Routes

Defined routes in `web.php` and `api.php`:

```php
Route::get('/reports/{type}', [ReportController::class, 'generate']);
Route::get('/api/chart-data', [ReportController::class, 'chartData']);
```

*** 

## Step 3: Building the Blade Template for Reporting

A Blade view `resources/views/reports/show.blade.php` was created. It includes:
- Dropdown for selecting a reporting period (daily, weekly, etc.)
- Canvas element for Chart.js rendering
- Inline JavaScript to handle data fetching and chart rendering

*** 

## Step 4: Handling the Chart Rendering in JavaScript

- Added Chart.js integration using CDN.
- Fetch API used to load chart data dynamically from Laravel backend.
- Implemented a `loadChart(type)` function.

**_Screenshot:_**
_insert screenshot of chart JavaScript code (reservationChart init)_

**_Скриншот:_**
_вставить скрин с кодом show.blade.php и JavaScript, где создается график_

*** 

## Step 5: Backend Data Source Validation

Verified that `/api/chart-data?type=daily` returns valid JSON response with `labels` and `data`.

**_Screenshot:_**
_insert screenshot of API response from browser_

**_Скриншот:_**
_вставить скрин с открытым URL `/api/chart-data?type=daily`_

*** 

## Step 6: Debugging Chart Rendering Issue

Initially, the chart did not render. Investigations revealed the script section wasn't loading due to a missing `@yield('scripts')` directive in the layout.

**Fix:**
Added the following to `layouts/app.blade.php` before `</body>`:

```blade
@yield('scripts')
```

**_Screenshot:_**
_insert screenshot of browser with chart not rendering and dev tools opened_

**_Скриншот:_**
_вставить скрин, где график не отображается, и включены вкладки Console и Network_

*** 

## Step 7: Styling and Color Adjustments

- Ensured chart canvas was visible by adjusting dimensions.
- Set border and background color of chart to shades of blue.
- Confirmed requirement: _only border color of a desk will change upon status change; fill remains blue_.

**_Screenshot:_**
_insert screenshot of visible but blank chart canvas_

**_Скриншот:_**
_вставить скрин, где видно пустую canvas-область_

***

## Step 8: CRUD for Report Templates

- Created views and controllers for managing custom report templates.
- Templates save filters in JSON format.

**_Screenshot:_**
_insert screenshot of report template table with filters_

**_Скриншот:_**
_вставить скрин, где отображается таблица шаблонов отчетов_

*** 

## Conclusion

The Laravel application now supports:

- Dynamic reservation reporting over various timeframes.
- Real-time visualization using Chart.js.
- CRUD operations for managing saved report templates.
- Proper chart rendering ensured by Blade layout fix and appropriate styling.

All major objectives in both Task 1 and Task 2 were successfully achieved.

