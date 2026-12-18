# A website and a desktop editor for the people who maintain it

I built the [Radiant Center for Remote Sensing website](https://radiant.nau.edu/) at Northern Arizona University. Then I built **Radiant Studios**, a desktop editor for staff who need to keep the site up to date.

The public site uses HTML, CSS and JavaScript. It reads structured content from JSON files. That works well for displaying dozens of profiles in the same format. It also means a simple change like moving a researcher to a different group could send someone looking through files they shouldn’t have to understand.

## What editing a profile looks like

A staff member opens the editor, selects a person, changes the profile and checks the result before publishing it. The same application handles project descriptions, news and job listings.

I built the editing interface in Python with PySide6. The important design decision was to separate what staff publish from how the pages are built. A change to a biography can go out on its own. A change to the editor or the site layout goes through a software release.

## What happens when two people edit

Suppose I open the staff list, spend twenty minutes updating a biography and then publish. Meanwhile, another editor has added a new colleague. Publishing my older copy of the list could make that colleague disappear.

The editor checks for newer content before publishing. If another person has published, it asks me to sync first. It preserves my in-progress edits while it brings in the new content. That keeps version control in the workflow without making staff learn Git commands.

## Shipping the editor

I used GitPython for repository operations and automated the builds for Windows and macOS. The installed application carries the page templates it was built to use. Staff can update content independently of the desktop release cycle.

[Browse the team directory](https://radiant.nau.edu/Our_Team.html) · [Explore the projects](https://radiant.nau.edu/Projects.html) · [Back to my profile](../../README.md)
