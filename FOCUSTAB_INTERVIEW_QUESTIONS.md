# FocusTab — Project Interview Questions & Answers

**Project:** FocusTab — Chrome new-tab productivity extension  
**Platform:** Chrome Extensions, Manifest V3  
**Core features:** Pomodoro timer, task list, local task persistence, responsive new-tab interface

## Project overview

### 1. What is FocusTab?
FocusTab is a Chrome extension that replaces the browser's new-tab page with a lightweight productivity dashboard. It combines a Pomodoro-style focus timer with a task list so users can manage a short work session without opening another application.

### 2. Why did you build it?
I wanted a small project that solves a clear everyday problem and demonstrates browser-extension fundamentals: Manifest V3 configuration, DOM interaction, browser storage, JavaScript state management, and responsive UI development.

### 3. What are the main features?
The extension provides a 25-minute focus timer with start, pause, and reset controls, plus task creation, completion, and deletion. Task data is saved locally so the list remains available when the new-tab page is reopened.

## Chrome extension fundamentals

### 4. What is a Chrome extension?
A Chrome extension is a small application that extends browser functionality. It is packaged with a manifest and may include HTML, CSS, JavaScript, permissions, background/service-worker logic, content scripts, or browser UI overrides depending on its purpose.

### 5. What is `manifest.json`?
It is the required configuration file for a Chrome extension. It declares the extension's name, version, permissions, and capabilities. FocusTab uses Manifest V3 and declares a new-tab override so Chrome opens its dashboard when a new tab is created.

### 6. What is Manifest V3?
Manifest V3 is the current extension platform model used by Chrome. It uses service workers for background event handling rather than the persistent background pages used by older extension versions. FocusTab's main interface is the new-tab page, so its UI logic runs in that page.

### 7. What does `chrome_url_overrides` do?
It lets an extension replace certain built-in browser pages. FocusTab uses the `newtab` override to display its own dashboard when the user opens a new tab.

### 8. Why does an extension need permissions?
Permissions grant access to specific browser APIs or capabilities. They should be limited to what the extension needs. FocusTab requests the `storage` permission to save task data using Chrome's local storage API.

## JavaScript and browser storage

### 9. How does FocusTab save tasks?
In Chrome, it uses `chrome.storage.local` to persist task data locally in the browser. The project also includes a `localStorage` fallback so the page can be previewed outside the extension environment. The fallback is for development/preview; it is not a replacement for Chrome extension storage in the installed extension.

### 10. What is the difference between `localStorage` and `chrome.storage.local`?
`localStorage` is a Web Storage API scoped to a web origin and stores string values. `chrome.storage.local` is provided by the extension platform, is designed for extension data, and uses the Chrome extension API. The APIs have different access patterns and should not be treated as interchangeable.

### 11. Does `chrome.storage.local` store JavaScript objects directly?
It supports JSON-serializable values, including objects and arrays, so task data can be stored without manually converting it to a string first. Data should still be validated when it is read.

### 12. How would you avoid losing task updates?
Update the in-memory task state when a user adds, completes, or deletes a task, then persist the updated collection. Handle storage errors and render the UI from the current state so the screen and saved data stay consistent.

## Timer and UI behavior

### 13. How does a Pomodoro timer work?
A Pomodoro timer tracks a fixed focus duration, such as 25 minutes. It needs state for the remaining time and whether the timer is running. Start begins countdown updates, pause stops them without resetting the remaining time, and reset restores the initial duration.

### 14. Why should a timer use elapsed time rather than blindly subtracting one second per interval?
JavaScript timers are not guaranteed to fire exactly on schedule; browser load and throttling can delay callbacks. A more reliable approach records a target end time and calculates the remaining time from the current time. The displayed countdown is then refreshed periodically.

### 15. What happens if the user refreshes the new-tab page while the timer is running?
The current implementation's timer behavior should be verified before describing it in an interview. A useful future improvement is to persist the timer's end timestamp and running state, then restore the remaining time when the page reloads. This avoids relying on an interval surviving a page refresh.

### 16. How do you update the page without reloading it?
JavaScript handles user events and updates the relevant DOM elements when state changes. For example, adding a task updates the task collection and then renders the task list. This keeps the interface interactive without navigating away or reloading the page.

### 17. How did you make the interface responsive?
The CSS uses flexible layout techniques and responsive sizing so the dashboard can adapt to different viewport sizes. I would test the extension at narrow and wide browser-window dimensions and adjust spacing and controls where needed.

## Quality, privacy, and improvements

### 18. Does FocusTab send user data to a server?
The project is designed to keep its task data in local browser storage and does not require an application backend or external service. This keeps the core feature set simple and avoids sending task content to a remote server.

### 19. Why is requesting fewer permissions a good practice?
Minimal permissions reduce the extension's access to browser capabilities and make its behavior easier for users to understand. FocusTab only needs local storage for its current feature set.

### 20. How would you test FocusTab?
I would test the new-tab override, adding tasks, completing tasks, deleting tasks, persistence after closing and reopening a tab, timer start/pause/reset behavior, and the layout at different viewport sizes. I would also test what happens when storage is unavailable or contains unexpected data.

### 21. What would you improve next?
I would add timer-state persistence, configurable focus and break durations, task editing, keyboard accessibility, and automated tests for task and timer logic. I would keep permissions minimal and avoid adding a backend unless a feature genuinely needs synchronization across devices.

### 22. What was the most important technical lesson?
A browser extension is not just a webpage: it must follow the extension manifest model, request only necessary permissions, and use the browser APIs appropriate to its environment. I also learned to keep UI state and persisted data synchronized.

---

## Before your interview

- Demonstrate the extension in Chrome using `chrome://extensions` → Developer mode → Load unpacked.
- Be prepared to explain `manifest.json`, the new-tab override, task state, and storage fallback.
- Test timer behavior after refreshing the page before making claims about timer persistence.
- Be ready to explain why the extension does not need a backend for its current local-only features.
