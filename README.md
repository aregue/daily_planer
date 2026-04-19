# Daily Planer

A single-page web application for daily planning with a retro MS-DOS aesthetic.

## Features

- **Three-pane layout:**
  - **Planed** - Schedule tasks for the day
  - **Revised** - Copy and track completed tasks
  - **Notes** - Free-form notepad

- **Task Management:**
  - Click to create tasks in 30-minute slots
  - Tasks display with proportional height based on duration
  - Set custom start and end times with the clock icon
  - Copy tasks from Planed to Revised with the arrow
  - Delete tasks with the X button
  - Random colors for tasks (no adjacent duplicates)

- **Navigation:**
  - Browse dates with left/right arrows
  - Jump to today with the TODAY button
  - Date picker for direct navigation
  - Current day of week highlighted

- **Settings:**
  - Configurable day start and end hours (supports after-midnight)
  - Default task duration (30 min to 2 hours)
  - Data retention period
  - Week start day
  - Dark mode

- **Data Storage:**
  - All data stored in browser localStorage
  - No server required
  - Automatic cleanup of old data

## Usage

Simply open `daily_planer.html` in a web browser. No installation or server required.

## Keyboard Shortcuts

- **Alt + Left Arrow** - Previous day
- **Alt + Right Arrow** - Next day
- **Enter** - Save task text while editing
- **Escape** - Close modals

## License

MIT License - See [LICENSE](LICENSE) for details.

## Author

Andreu Regué Barrufet
