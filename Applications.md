## Categories

The main menu is organized into the following categories:

* [[Receivers|Receivers]] — 51 apps (52 incl. Meteor LRPT, PR #3175 pending)
* [[Transmitters|Transmitters]] — 37 apps
* [[Transceivers|Transceivers]] — 4 apps
* [[Recon]]
* [[Capture]]
* [[Replay]]
* [[Remote]]
* [[Looking-Glass|Looking Glass]]
* [[Utilities]] — 20 apps
  * [[Debug]] — 16 entries
* [[Games]] — 12 apps
* [[Settings]]
* [[HackRF]]

**Total: 124 apps (125 incl. Meteor LRPT, PR #3175 pending)** 

(Debug's 16 entries are part of Utilities)

## Colors

Each application icon has a color indicating its implementation status:

* Green — mostly fully implemented.
* Yellow — working, but some features are missing.
* Orange — beta / in development, may not work reliably.
* Red — destructive utility (e.g. Wipe SD Card).

## External Apps

[External apps](External-apps-informations) (`.ppma` files) are placed in the `APPS/` folder on the SD card. Their version must match the currently running firmware. Developers may move lesser-used or incomplete apps from internal flash to external to free up space for new applications. See [External apps informations](External-apps-informations) for how they work, and [Create a Simple External App](Create-a-simple-external-app) to build one.