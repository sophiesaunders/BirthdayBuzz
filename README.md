# Birthday Buzz

A birthday reminder app for iOS and macOS with a home-screen widget. Instead of
just telling you whose birthday it is, it tracks whether you've actually reached
out — a small, recurring checklist rather than a one-off alert.

## What it does

- **Track people and birthdays** — name, date, optional birth year, an emoji,
  and free-form notes (e.g. "loves handwritten cards").
- **Today view** — shows whoever's birthday it is right now, with a checkbox
  per person that represents "I've acknowledged them" (text, call, card,
  gift, whatever counts for that relationship).
- **Home-screen widget** — the same checklist, live on your home screen, with
  a tappable checkbox that updates in place — no need to open the app.
- **Smart notifications** — a morning nudge on the day, and a second nudge in
  the evening *only if* that person is still unchecked. Already handled it?
  No second notification.
- **Recurs automatically** — each birthday is stored once; the checklist
  resets itself every year without any extra setup.
- **Fully on-device** — no account, no server, no cloud dependency required.

## How it works

- **SwiftUI + SwiftData** for the interface and local storage.
- **App Group shared container** — the main app and the widget extension are
  separate processes, but both read/write the same on-disk SwiftData store
  via a shared App Group, so the widget is always showing live state.
- **WidgetKit + AppIntents** — the widget checkbox is a real interactive
  button (`Button(intent:)`), so tapping it toggles state directly from the
  home screen without launching the app.
- **UserNotifications** — the morning reminder is a native yearly-repeating
  local notification (iOS handles the recurrence). The evening reminder is
  scheduled fresh each day the app is opened, and cancelled immediately if
  you check the box — that's what makes it conditional.

## Project structure

```
BirthdayBuzz/
├── Shared/                 Model + persistence + notification logic
│                           (used by both the app and the widget)
├── BirthdayBuzz/           Main app target: views for Today / Everyone / Add-Edit
└── BirthdayBuzzWidget/     Widget extension: timeline provider, widget view, tap intent
```

## Requirements

- Xcode with iOS 18+ SDK (interactive widget buttons require it)
- iOS or macOS 18+ device or simulator

## To Do List

### Features

- [ ] Display: Get an optional reminder ahead of time about an upcoming birthday
        Maybe: Add a star on the "everyone" page and if you star a person, you get
        some advance warning/notification (that can be configured globally)
- [ ] Allow import of birthdays from contacts
- [ ] Global settings to configure timing / disabling of morning and evening notifications
- [ ] Add Person: Add basic holidays (Mother's Day, Father's Day) that auto-update date
- [ ] Lock screen widget: Can we use our icon instead of generic one?
- [ ] Widgets: Read https://developer.apple.com/design/human-interface-guidelines/widgets/#Previews-and-placeholders
        and make appropriate updates, e.g. coloring the "Add" button

### Submit to App Store

- [ ] Take screenshots on various devices
- [ ] Test with large accessibility text (Settings -> Accessibility -> Display & Text Size)
- [ ] Test with VoiceOver: Add accessibility naming e.g. for checkmarks
- [ ] Test on smallest and largest devices: iPhone SE, Pro Max, macOS
- [ ] Test on dark mode and light mode

## Manual test list

- [x] Notifications: morning and night
- [x] Add Person: What if no date is set? -> Has default value, not possible
- [x] Add Person: What if an invalid date is set? -> Jumps to next legitimate date
- [x] Add Person: What if no name is set? -> "Save" button is grayed out
- [x] Today: What if their name is longer than the space allowed?
- [x] Today: What if their emoji is longer than 1 character, or not an emoji?
- [x] Today: What if the "Notes" are longer than the space allowed?
- [x] Today: 0, 1, 2, 3, 4, etc. birthdays appearance
- [x] Everyone: Delete a person
- [x] Same person repeated multiple times (same name, same birthday)
- [x] Import/Export behavior: happy path, repeat name+bday, same name different bday, etc.
- [x] Lock screen widgets: Circle and rectangle, long names, many people, happy path
