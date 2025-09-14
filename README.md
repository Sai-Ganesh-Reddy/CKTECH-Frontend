# React Dish Selection App

A simple React application to browse and select dishes for a party. The app supports:

- Search dishes by name
- Filter by meal category (Starter, Main Course, Dessert, Sides)
- Filter by type (VEG / NON-VEG) using toggle buttons
- Add/Remove dishes to selection
- View dish ingredients in a modal

---

# Technologies Used

- Frontend: HTML, CSS, JavaScript 
- Database: MySQL 
- Version Control: Git & GitHub

## Features

1. **Search Bar**
   - Case-insensitive search within the selected category.
   - Filters dishes immediately as you type.

2. **Category Filter**
   - Toggle between different meal categories:
     - Starter
     - Main Course
     - Dessert
     - Sides
   - Only shows dishes within the selected category.

3. **VEG / NON-VEG Toggle**
   - Two buttons to filter dishes by type.
   - Only one type can be active at a time.
   - Clicking the same button again will reset the filter (show all types).
   - Logic:
     ```javascript
     const matchType = dishTypeFilter ? item.type === dishTypeFilter : true;
     ```
     - If a type is selected, only dishes of that type are displayed.
     - If no type is selected, all dishes are shown.

4. **Dish List**
   - Shows dish name, type (VEG / NON-VEG), description, and image.
   - Add/Remove dish to selection.
   - Click **Ingredient** to view ingredients in a modal.

5. **Footer**
   - Displays total selected dishes.
   - Continue button for next steps.

---
