# Persistence and recovery

Side threads are saved in the **main session file** as hidden, versioned entries
(`howarewoo.btw.v1`). They stay out of the main conversation and its model context, but they can
hold the same sensitive content, so protect the file accordingly. With `--no-session`, threads
exist only in memory.

## After a reload or restart

A thread is saved when it is created and after each message. Reloading, quitting, switching
sessions or moving to another branch stops running requests. A request that had not finished comes
back as **interrupted** and is never resent on its own, so it costs nothing until you send a
follow-up. A crash can lose the part of a reply that arrived after the last save.

Only threads from the current session branch are restored. Returning to an older branch brings back
its own threads as they were last saved.

## Long threads

Side threads are not compacted or retried automatically. A very long one can reach the provider's
context limit and fail with an error; start a new `/btw <prompt>` when that happens.
