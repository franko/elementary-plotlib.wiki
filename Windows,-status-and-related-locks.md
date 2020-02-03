The classes

- window_win32
- xwindow

both inherit from display_window_status. This latter, display_window_status, provides:

- a **mutex** to be used to lock on Window's operations (to be precised)
- a **status_notifier<window_status_e>** that keep track of the window's status and possibly notify about a status change.

The display_window_status's mutex is unlocked when the window is waiting for events and locked otherwise.


