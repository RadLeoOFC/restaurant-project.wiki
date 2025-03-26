# Desk Management System – Task Implementation Report

## Task 1: Desk Layout Interface

A responsive and interactive desk layout was implemented using a combination of **CSS Grid**, **Flexbox**, and dynamic JavaScript rendering.

- Desks are visually styled to represent their current status:
  - Green: Available
  - Red: Occupied
  - Orange: Selected
- Zooming and panning were implemented to enhance user experience for navigating large desk maps.

_Screenshot: Initial interface with desk layout and zoom/pan enabled_  
_Скриншот: Начальный интерфейс с отображением столов и возможностью масштабирования и прокрутки_

![Initial interface with desk layout and zoom/pan enabled](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Initial%20interface%20with%20desk%20layout%20and%20zoom%20and%20pan%20enabled.jpg?raw=true)

_Screenshot: The map was zoomed up

![Initial interface with desk layout and zoom & pan enabled (zoomed in)](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Initial%20interface%20with%20desk%20layout%20and%20zoom%20&%20pan%20enabled.jpg?raw=true)

***


## Task 2: Desk Drag-and-Drop

Using the `interact.js` library, drag-and-drop functionality was enabled on all desk elements.

- Desks can be dragged with the mouse.
- Movement is scaled based on the zoom level.
- On drop, a confirmation prompt appears asking the user whether to save the new position.
- Coordinates are recalculated and optionally persisted.

_Screenshots: Desks being rearranged via drag-and-drop_  

![Desks being rearranged via drag-and-drop](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Desks%20being%20rearranged%20via%20drag-and-drop.jpg?raw=true)

![Desks being rearranged via drag-and-drop](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Desks%20being%20rearranged%20via%20drag-and-drop%20(the%20user%20have%20to%20agree%20before%20dropping%20will%20save%20in%20database).jpg?raw=true)

![Desks being rearranged via drag-and-drop](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Desks%20being%20rearranged%20via%20drag-and-drop%20(desk%20was%20dropped%20on%20new%20psition).jpg?raw=true)

***


## Task 3: Desk CRUD Operations on Map

CRUD functionality was integrated into the map interface:

- _Add Desk:_ Button opens a creation form.
- _Edit Desk:_ Clicking on a desk opens a modal with form fields to change name, capacity, status, and coordinates.
- _Delete Desk:_ An option in the modal allows for deletion after confirmation.

_Screenshot: Edit modal shown after clicking a desk_  
_Скриншот: Открытое модальное окно для редактирования стола_

![Edit modal shown after clicking a desk](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Edit%20modal%20shown%20after%20clicking%20a%20desk.jpg?raw=true)

***


## Task 4: Saving and Loading Map Positions

Snapshot logic was fully implemented:

- Users can save current desk positions as a "snapshot" for a specific date.
- Snapshots can be loaded by selecting a date from a dropdown.
- A “Reset Map” button reverts to the saved snapshot of the current day.
- Desk layout is dynamically updated via AJAX without page reload.
- After clicking “Reset Map”, an instructional alert prompts users to refresh the page for full consistency.

_Screenshot: Snapshot was created

![Creating new snapshot](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Creating%20new%20snapshot.jpg?raw=true)

_Screenshot: Snapshot date dropdown and reset functionality_  
_Скриншот: Выпадающий список дат снепшотов и кнопка сброса_

![Snapshot date dropdown and reset functionality](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Snapshot%20date%20dropdown%20and%20reset%20functionality.jpg?raw=true)

_Screenshot: A reminder to refresh the page after clicking the reset map button

![A reminder to refresh the page after clicking the reset map button](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/A%20reminder%20to%20refresh%20the%20page%20after%20clicking%20the%20Reset%20map%20button.jpg?raw=true)

_Screenshot: Snapshot restored after selecting date and refreshing_  
_Скриншот: Карта восстановлена после выбора даты и перезагрузки_

![Snapshot restored after selecting date and refreshing](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Snapshot%20restored%20after%20selecting%20date%20and%20refreshing.jpg?raw=true)

***

## Git hab push:

_Screenshot: The project was successfully pushed to GitHab

![Successful push to GitHab](https://github.com/MariaGena/Images-for-second-progect/blob/main/task4/Successful%20push%20to%20GitHab.jpg?raw=true)

## Conclusion

All outlined tasks were completed successfully:

- The layout is fully interactive and responsive.
- Drag-and-drop is precise and functional across devices.
- CRUD operations are accessible directly from the map.
- Daily snapshot management provides flexible history tracking and rollback.

Minor UI polishing can be considered in future iterations, such as animations on desk reposition or toast-style notifications instead of alerts.