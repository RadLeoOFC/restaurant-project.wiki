# Desk Management System – Task Implementation Report

## Task 1: Desk Layout Interface

A responsive and interactive desk layout was implemented using a combination of **CSS Grid**, **Flexbox**, and dynamic JavaScript rendering.

- Desks are visually styled to represent their current status:
  - Green: Available
  - Red: Occupied
  - Orange: Selected
- Zooming and panning were implemented to enhance user experience for navigating large desk maps.

_Screenshot 1: Initial interface with desk layout and zoom/pan enabled_  
_Скриншот 1: Начальный интерфейс с отображением столов и возможностью масштабирования и прокрутки_

***


## Task 2: Desk Drag-and-Drop

Using the `interact.js` library, drag-and-drop functionality was enabled on all desk elements.

- Desks can be dragged with the mouse.
- Movement is scaled based on the zoom level.
- On drop, a confirmation prompt appears asking the user whether to save the new position.
- Coordinates are recalculated and optionally persisted.

_Screenshot 2: Desks being rearranged via drag-and-drop_  
_Скриншот 2: Перетаскивание столов на карте_

***


## Task 3: Desk CRUD Operations on Map

CRUD functionality was integrated into the map interface:

- _Add Desk:_ Button opens a creation form.
- _Edit Desk:_ Clicking on a desk opens a modal with form fields to change name, capacity, status, and coordinates.
- _Delete Desk:_ An option in the modal allows for deletion after confirmation.

_Screenshot 3: Edit modal shown after clicking a desk_  
_Скриншот 3: Открытое модальное окно для редактирования стола_

***


## Task 4: Saving and Loading Map Positions

Snapshot logic was fully implemented:

- Users can save current desk positions as a "snapshot" for a specific date.
- Snapshots can be loaded by selecting a date from a dropdown.
- A “Reset Map” button reverts to the saved snapshot of the current day.
- Desk layout is dynamically updated via AJAX without page reload.
- After clicking “Reset Map”, an instructional alert prompts users to refresh the page for full consistency.

_Screenshot 4: Snapshot date dropdown and reset functionality_  
_Скриншот 4: Выпадающий список дат снепшотов и кнопка сброса_

_Screenshot 5: Snapshot restored after selecting date and refreshing_  
_Скриншот 5: Карта восстановлена после выбора даты и перезагрузки_

***


## Conclusion

All outlined tasks were completed successfully:

- The layout is fully interactive and responsive.
- Drag-and-drop is precise and functional across devices.
- CRUD operations are accessible directly from the map.
- Daily snapshot management provides flexible history tracking and rollback.

Minor UI polishing can be considered in future iterations, such as animations on desk reposition or toast-style notifications instead of alerts.