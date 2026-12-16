# Focus Screen

An always-on standby screen that helps you stay on one task. Leave it open on a spare monitor or tablet and it shows the time, what you're working on now and what's coming up next.

## What it does

- Large clock and date, with optional seconds
- Current task, picked from your Todoist tasks or typed in
- Countdown timer (by duration or until a set time) and a stopwatch
- Next event from the Google Calendar calendars you choose, with today's event list
- Toggl time tracking: start and stop time entries for the current task
- Optional live camera view
- Dark mode, Hebrew and English

Settings and API tokens are kept in the browser's localStorage.

## Run it

Requires Node 20.

```bash
npm install
npm run dev        # development server
```

For production:

```bash
npm run build
npm start          # serves the build folder
```

To connect Google Calendar, copy `env-example.txt` to `.env` and fill in your Google client ID and API key, or enter them in the app's settings. The Todoist and Toggl tokens are entered in the settings.

## Built with

React, Tailwind CSS, date-fns, lucide-react, the Todoist API, the Google Calendar API and the Toggl API.
