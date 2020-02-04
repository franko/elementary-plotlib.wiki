The classes

- window_win32
- xwindow
- window_fox

all inherit from display_window_status. This latter, **display_window_status**, provides:

- a **mutex** to be used to lock on Window's operations (to be precised)
- a **status_notifier<window_status_e>** that keep track of the window's status and possibly notify about a status change.

The display_window_status's mutex is unlocked when the window is waiting for events and locked otherwise. It is initially locked from the window's tread in the method start_blocking. The mutex ensure that the window's status does not change while the mutex is held.

To be noted: we should ensure that methods like 'set_status' are only called from the window's thread.

## notify_request

Used when a thread has to wait for a notification from another thread. The method wait() blocks until the notification is received. The method notify() is used from the **other** thread to notify that the request is satisfied.

The class has a mutex which is exclusively used for the condition variable.

## status notifier

Keep trace of a generic status and optionally signal a requester when a specific status is achieved.
It does use a notify_request to signal the condition. A mutex is used to ensure the coherence between the status and the notification to a requester.

Its method set_notify_request() check if the condition is already met, in which case it returns an appropriate return code. Otherwise return a notify_request you can wait() on for the notification.

Caveat: it can accept only one requester at once. If a requester is already registered returns an error code.