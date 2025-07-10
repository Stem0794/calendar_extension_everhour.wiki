# Calendar to Project Hours – Chrome Extension

Welcome to the official wiki for **Calendar to Project Hours**, a Chrome extension that helps you track and summarize your Google Calendar meetings by project, with seamless Everhour integration.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Getting Started](#getting-started)
  - [Summary Tab](#summary-tab)
  - [Project Hours Tab](#project-hours-tab)
  - [Projects Tab](#projects-tab)
- [Exporting Data](#exporting-data)
- [Everhour Integration](#everhour-integration)
- [How to Find the Task ID in Everhour](#how-to-find-the-task-id-in-everhour)
- [Testing](#testing)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

**Calendar to Project Hours** is a lightweight Chrome extension designed to help you track the time spent in Google Calendar meetings by automatically associating each event with a project. It allows you to export summaries for easy timesheet management and offers direct integration with Everhour for time tracking.

---

## Features

- **Automatic detection** of meetings in Google Calendar (Week view)
- **Manual or automatic assignment** of meetings to projects (custom keywords)
- **Project color-coding** for better clarity
- **Total hours display** by project, day, or week
- **CSV export** for summaries (by week, day, or custom period)
- **One-click time submission** to Everhour
- **Multi-language support** (English and French)
- **User-friendly interface** with tabs for summary, project hours, and project management

---

## Installation

1. **Clone or Download** this repository: git clone https://github.com/Stem0794/calendar_extension_everhour.git (or download directly on the chrome web store : https://chromewebstore.google.com/detail/weekly-calendar-project-t/lcfakhihjijkagbbdfoodijdbnihdabp?authuser=0&hl=fr)
2. **Open Chrome** and navigate to `chrome://extensions/`
3. **Enable Developer Mode** (top right)
4. **Click "Load unpacked"** and select the extension folder
5. The extension icon should now appear in your Chrome toolbar

---

## Getting Started

### Summary Tab

- Shows a summary of all detected meetings in your current Google Calendar week view.
- Displays total time per project and per day.
- Allows quick export of the current week’s summary.

### Project Hours Tab

- Provides a detailed breakdown of hours spent on each project.
- Lets you filter by date range or project.

### Projects Tab

- Manage your projects and their associated keywords.
- Assign colors to projects for easy identification.
- Add, edit, or remove projects.

---

## Exporting Data

- Click the **Export CSV** button in the Summary or Project Hours tab.
- Choose your desired date range.
- Download the generated CSV file for reporting or timesheet purposes.

---

## Everhour Integration

1. Go to the **Settings** within the extension.
2. Enter your **Everhour API key** (see Everhour API documentation).
3. Map your projects to Everhour project IDs.
4. Use the **Send to Everhour** button to submit your meeting hours directly.

---

## How to Find the Task ID in Everhour

To obtain the **Task ID** in Everhour, follow these steps:

1. **Open Everhour** and log in to your account.
2. **Navigate to the relevant project** by clicking on it from your project list.
3. **Select the desired task** within the project. Click on the task to open its details page.
4. **Check the URL in your browser**:  
- The Task ID is the last part of the URL after `tasks(view:...)`.  
- For example, in the URL:
  ```
  https://app.everhour.com/#/projects/li:e560c7e6-24f3-4602-b418-3d0721c768ff/tasks(view:li:5ecd44af-7b76-42d1-ba7f-be8704eb1651)
  ```
  The Task ID is:
  ```
  li:5ecd44af-7b76-42d1-ba7f-be8704eb1651
  ```

#### Quick Reference Table

| Step | Action                                                                                  |
|------|----------------------------------------------------------------------------------------|
| 1    | Open Everhour and log in                                                               |
| 2    | Go to your project                                                                     |
| 3    | Click on the task you want                                                             |
| 4    | Copy the Task ID from the end of the URL in your browser                               |

**Tip:**  
The Task ID is essential for API calls, automations, or advanced reporting. Always use this unique identifier when logging time or referencing a specific task.

---

## Testing

- The extension has been tested with Google Calendar in Week view.
- For best results, ensure your calendar events are well-labeled with project keywords.
- Use the Projects tab to fine-tune keyword matching.

---

## FAQ

**Q:** Does the extension work with multiple calendars?  
**A:** Yes, it aggregates events from all visible Google Calendars.

**Q:** Can I use it in languages other than English?  
**A:** Yes, French is supported. More languages can be added via contributions.

**Q:** Is my data secure?  
**A:** All processing is local; no data is sent to external servers except to Everhour if you use that integration.

---

## Contributing

We welcome contributions! Please:

- Fork the repository
- Create a branch for your feature or fix
- Submit a pull request with a clear description

See `CONTRIBUTING.md` for details.

---

## License

This project is licensed under the MIT License. See `LICENSE` for more information.

---

## Author

Developed by [Stem0794](https://github.com/Stem0794).

*Feel free to copy and adapt this wiki for your repository. If you need each section as a separate wiki page, let me know!*
