Kanban Board – Project Logic Overview (Without Code)
🔹 1. Overall Concept

This project is a simple Kanban board with three columns:
To Do → In Progress → Done
The user can:

Add tasks

Move tasks by dragging

Automatically save everything in localStorage

Load all tasks again when the page is reopened

🔹 2. How Task Creation Works

User clicks the “Add Task” button → modal opens

User enters title and description

A new task box is created and placed into the To Do column

Every task has:

A title

A description

A delete button

Draggable behavior

🔹 3. How Drag & Drop Works

When the user starts dragging a task, the app simply stores a reference to that task

When the user drops it into a new column:

The task is physically moved into that column

The task count for each column is updated

The new layout is saved to localStorage

🔹 4. How Task Counts Work

Each column shows how many tasks it contains.
Whenever:

A new task is added

A task is moved

A task is deleted

The counts are recalculated and updated on the UI.

🔹 5. How Saving to localStorage Works

Every time a change happens:

The script gathers all tasks from all columns

Converts them into a clean data structure (an object)

Saves that data in localStorage under one key

So even if the browser reloads, closes, or refreshes —
Your board remains exactly the same.

🔹 6. How Loading from localStorage Works

When the page loads:

The script checks if saved tasks exist

If yes, it loops through each column’s saved tasks

For every task found, it rebuilds the task box on the screen

All tasks are fully restored with their title + description

Task counts are updated

🔹 7. Modal Logic (Add Task Popup)

The modal opens when the user clicks the main button

Clicking outside the modal or adding a task closes it

It acts as a clean input form to create tasks

🔹 8. Separation of Logic

The project is structured so that each part has a clear job:

Task Creation Logic

Handles making new tasks and putting them in the correct column.

Drag-and-Drop Logic

Handles moving tasks between columns.

Data Storage Logic

Handles saving and loading tasks using localStorage.

UI Update Logic

Updates column counts and handles modal behavior.

🔹 9. Flow Summary (Super Simple)

User adds task → goes to To Do

User drags it → moves to another column

When dropped → board updates + saved

On reload → tasks appear exactly where they were
