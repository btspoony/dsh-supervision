---
category: Fixed
---

- Starting `dsh web` inside a supervised terminal (`DSH_SUP_TERMINAL_ID`, or herdr-core's `HC_TERMINAL_ID`) no longer creates and bridges a session in the process directory. The in-process tty surface now binds only on an explicit `/new` or `/attach`, so launching the web process does not take a session over or lock the GUI input behind the "supervised elsewhere" overlay. The first explicit `/new` keeps the boot-window retry for the agent factory and preset registry; later `/new`, `/attach` and every forwarder hello fail fast as before.
