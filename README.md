# Meeting Actions

A single-file HTML app for turning rough meeting notes and chat updates into an editable action checklist.

## Run it

Open `meeting-actions.html` in a modern browser. No build step or external dependency is required.

## Features

- Parses common owner/task/deadline phrases from pasted notes.
- Lets you edit tasks, owners, and deadlines; mark tasks complete; and remove items.
- Filters the checklist by owner.
- Saves checklist changes in the browser's local storage.
- Copies a clean text summary for all items or the selected owner.

All data stays in the browser's local storage. The parser uses simple language patterns; review the generated fields and adjust them when notes are ambiguous.

