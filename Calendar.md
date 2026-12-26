**Calendar** is an external utility app: a simple monthly calendar that stores day events on the SD card.

> [!NOTE]
> The app is included in the nightly builds after 3.0.0 ([#3523](https://github.com/portapack-mayhem/mayhem-firmware/pull/3523)). It is an external app — its `.ppma` file in `/APPS` must match the running firmware version.

# Where to find it

**Utilities → Calendar**

# Using it

* The current month is shown as a grid (weekdays SU–SA). Today's cell is marked, and any day that has a saved event shows a `*`.
* **< / >** move to the previous or next month.
* Select a day to highlight it (shown in brackets).
* **+ EVENT** adds a text note to the selected day, typed on the on-screen keyboard.
* **DELETE** removes the selected event.
* **SET DATE** sets the PortaPack's own clock to the selected day (keeping the current time).

# Storage

Events are saved to `SETTINGS/CALENDAR.TXT`, one per line in the form `YYYYMMDD|text`. It is plain text and can also be edited on a PC.

# Notes

* The current date comes from the device's real-time clock; set the clock correctly for it to be right.
* It behaves the same on HackRF One, PortaPack H4M and HackRF Pro.

# Related wiki pages

* [External apps informations](External-apps-informations)