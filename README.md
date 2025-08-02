# Task Tracker

A simple, clean task tracking application built with HTML, CSS, and JavaScript. This application allows users to manage their daily tasks efficiently.

## Features

- Add new tasks by typing and pressing Enter
- Mark tasks as complete by clicking the checkbox
- Delete tasks with the delete button
- Completed tasks are moved to the end of the list with strikethrough text
- Unmark completed tasks to return them to the pending list
- Responsive design that works on desktop and mobile devices

## How to Use

1. Enter a task in the input field and press Enter or click the add button
2. Your task will appear in the list
3. Click the checkbox to mark a task as complete
4. Click the delete button (❌) to remove a task
5. Click the checkbox of a completed task to mark it as pending again

## Project Structure

- `index.html` - The main HTML structure
- `styles.css` - CSS styling for the application
- `script.js` - JavaScript functionality

## Implementation Details

The application uses an array of task objects to store task data. Each task has:
- A unique ID
- Text description
- Completion status

The tasks are rendered dynamically to the DOM whenever there's a change to the tasks array.

## Future Enhancements

Potential improvements for the future:
- Local storage to persist tasks between sessions
- Task categories or tags
- Due dates for tasks
- Filtering and sorting options
- Dark mode toggle

## License

MIT

## URL PROJECT

https://roadmap.sh/projects/task-tracker-js