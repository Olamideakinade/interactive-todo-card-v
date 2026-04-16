# Interactive Todo Card (Stage 1)

An evolutionary step from a static display to a fully interactive, stateful Todo component. This project demonstrates complex state synchronization between checkboxes, status dropdowns, and time-based logic using only Vanilla JavaScript and CSS.

## 🚀 Live Demo
[Insert your GitHub Pages link here]

## 🆕 What Changed from Stage 0?

- **Edit Mode:** Introduced a dedicated form view for modifying title, description, priority, and due dates.
- **Bi-directional Status Sync:** Status changes (Pending/Done) are synchronized across the checkbox, the status dropdown, and the visual styling.
- **Priority-Driven UI:** The card now dynamically updates its accent colors and indicators based on Low, Medium, or High priority settings.
- **Collapsible Content:** Long descriptions are now truncated by default to maintain layout integrity, with an accessible toggle to reveal more.
- **Real-time Time Management:** Added an "Overdue" engine that calculates time differences every 60 seconds, displaying relative labels (e.g., "Due in 3 hours").

## 🎨 Design Decisions

- **Dynamic Priority Indicators:** Used a left-border accent and an icon system to provide immediate visual hierarchy without cluttering the UI.
- **Visual State Feedback:** Implemented a "Done" state that utilizes both `opacity` and `text-decoration: line-through` to clearly signal completion.
- **Form UX:** In edit mode, inputs stack vertically on mobile to prevent horizontal overflow, utilizing a "Glassmorphism" form container to stay consistent with the futuristic theme.
- **Overdue Logic:** If a task is marked "Done," the time-remaining engine stops to preserve the "Completed" status, preventing confusing "Overdue" messages on finished tasks.

## ♿ Accessibility Notes

- **ARIA States:** The expand/collapse toggle uses `aria-expanded` and `aria-controls` to inform screen reader users of the container's state.
- **Live Regions:** The relative time display uses `aria-live="polite"` so users are notified of time-critical updates (like becoming overdue) without being interrupted.
- **Keyboard Traversal:** Maintained a logical tab order: Checkbox → Status Control → Expand Toggle → Edit → Delete.
- **Labeling:** All form inputs in the Edit Mode are explicitly linked to `<label>` elements for screen reader clarity.

## 🧪 Testing Hooks (New in Stage 1)

| Element | Test ID |
| :--- | :--- |
| Edit Form Container | `test-todo-edit-form` |
| Title/Desc Inputs | `test-todo-edit-title-input`, `test-todo-edit-description-input` |
| Priority Indicator | `test-todo-priority-indicator` |
| Status Control | `test-todo-status-control` |
| Expand Toggle | `test-todo-expand-toggle` |
| Overdue Badge | `test-todo-overdue-indicator` |

## ⚠️ Known Limitations
- **Browser Persistence:** Since this is a single-file component without a backend, refreshing the page will reset the card to its default state.
- **Time Precision:** The time logic updates every 60 seconds; there may be a slight delay in the "Overdue" badge appearing exactly at the millisecond of expiration.

## 💻 Local Development
1. Clone the repo.
2. Open `index.html` in any modern browser.
