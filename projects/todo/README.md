# Todo Desktop

**[Run the standalone offline edition](https://github.com/elliottmkinsley/Todo-Desktop)**. It includes the task list, notes, diagram editor and local backups. The sync work below describes the original app.

I built a task list that I can keep using when I lose my connection. A task can turn into a longer note, and when an idea gets too tangled for a list, I can sketch it out on a diagram canvas.

I use the web app day to day. The same React and TypeScript interface runs in Electron on Windows and macOS and as an installable web app on my iPhone.

## What happens when two devices disagree?

Suppose I edit a note on my laptop, lose the connection, then update the same note on my phone. When the laptop reconnects, its older edit could arrive last and overwrite the newer one.

I used AI coding tools to build the app, and a Codex review caught that problem in my first sync design. I changed how the app saves edits to Supabase. Each edit now carries the revision it started from. The server checks that revision before accepting the write, so a delayed request can't silently overwrite a newer version.

The app saves drafts locally as I type. Once I'm back online, it can pull just the changes since the last sync.

## How I tested it

I ran the sync logic against a simulated Supabase server so I could delay a request, drop it, or send edits from two devices in a specific order. All 22 scenarios passed in the December 2026 test run.

One test caught a subtle bug. The server could return fewer records than I asked for even when it had more to send. Now the app keeps requesting pages until it gets an empty one.

[Back to my profile](../../README.md)
