# FocusTab — Chrome New Tab Productivity Extension

A simple, privacy-friendly new-tab dashboard with a Pomodoro timer and a task list.

## Features
- 25-minute focus timer: start, pause, reset
- Add, complete, and delete tasks
- Tasks persist locally with `chrome.storage.local`
- Responsive layout; no frameworks or external services

## Tech
HTML, CSS, vanilla JavaScript, Chrome Extensions Manifest V3.

## Install in Chrome
1. Extract this project.
2. Visit `chrome://extensions`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the project folder containing `manifest.json`.
6. Open a new tab.

## Usage
Start a focus session with **Start focus**. Add tasks in the task field, tick them when done, or remove them with ×.

## Permissions and privacy
The only requested permission is `storage`, used to save your task list on the device. No task data is sent to a server.

## Project structure
- `manifest.json` — extension configuration
- `index.html` — dashboard markup
- `styles.css` — responsive styling
- `app.js` — timer and task-list logic

## Author
Dareem

This independent project is not affiliated with Google.
