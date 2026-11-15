# Changelog

### **0.3.12**
 - Fixed sending emails on a schedule
 - Updated UI
 - Small bug fixes

### **0.3.11**
- Fixed/improved ruff check workflow
- Cleaned code with automated checks
- Updated README.md.

### **0.3.9**
- Added delete, log, and edit icons to clean up UI.
- Updated dependencies in requirmets.txt.
- Updated README.md screenshots.

### **0.3.8**
- Removed old database migration tool
- Added github repo link to top navbar
- Fixed version info log, by allowing info to be logged
- Log edits made to task
- Made a popup task editor on dashboard when task was clicked, double clicking a field will allow edits to it.
- Made task action buttons the same size on smaller screens.

### **0.3.7**
- Bug fixes to release a stable version

### **0.3.3**
- Fixed lint fixes for first publish, import organization and datetime with timezone from docker compose support.

### **0.3.1**
- Added in docker-publish, and ci files for github automation.

### **0.3.0**
- Fixed the category badge on equipment/group cards rendering pinned to the top of the card instead of vertically centered next to the name (a flex alignment fix).
- Centered the icon/label on the "+ New Task", "+ Add Equipment", and "+ Add Group" buttons.
- Task history now logs a "Created" event when a task is first added, with what it was created for, alongside reminders sent/failed and completions.
- Dashboard: added a status filter next to the category filter; completed tasks are now hidden by default.
- Dashboard: added a working Delete button on each task row.
- Fixed the task edit page's Delete button being silently swallowed by the outer edit form (an invalid nested-<form> bug) so it now actually deletes the task instead of just saving and redirecting.
- Fixed inconsistent (mixed squared/rounded) button shapes on the dashboard action row.
- Fixed empty optional fields (email, description, notes, location) rendering the literal text "None" in edit forms.

### **0.2.0**
- Added equipment groups: organize equipment into groups and assign one task to an entire group instead of duplicating it per item.
- Automatic singular/plural wording throughout the UI and emails (e.g. "1 day" vs "3 days") instead of "day(s)".
- Added an automatic, idempotent database migration so upgrading from a pre-groups install doesn't require manual steps.

### **0.1.0**
- Initial release: equipment, maintenance tasks (one-time or repeating), email reminders with configurable lead time, dashboard with status/email tracking, per-task history log, email settings page with test-send, and Docker Compose setup with all data persisted in a bind-mounted ./data folder so upgrades never lose data.