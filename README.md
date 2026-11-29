# DON'T REFRESH

A short psychological horror game for the browser, where the browser itself is part of the game: refreshing the page, leaving the tab, and coming back all change the story.

**Status:** pre-production (M0: technical spike)

The game is a small point-and-click room that slowly shows it remembers you, and that it remembered someone before you.

## M0: technical spike results (29 Nov 2026)

- Tested on Chrome, Firefox and Edge (Windows) and Chrome (Android). Safari iOS was not tested (no device).
- Refresh is detected reliably via the Navigation Timing API (`type === "reload"`). Pressing Enter in the address bar counts as a new visit (`navigate`).
- Tab-away detection works with a 3-second threshold; Back can be detected through both `pageshow persisted` and `popstate`.
- `localStorage` persisted across revisits in every tested browser; private windows keep state only while the window stays open.
- Decision: all core mechanics approved for M1. Back stays as an optional, medium-priority mechanic.