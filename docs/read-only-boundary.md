# Context and read-only boundary

## What a thread sees

A new thread copies the main conversation's current branch, with compaction applied, and its system
and project instructions. The copy is saved with the thread and never refreshed: follow-ups use it
and the thread's own history. File reads always see the files as they are now.

All of this is sent to the main session's current model provider.

## Model

Each turn uses the main session's current model and thinking level, and the hub shows which. There
is no separate model setting. A provider or login failure appears on the thread; it never switches
to another model.

## Tools

A thread has exactly four tools: `read`, `grep`, `find` and `ls`. It cannot run commands, change
files, delegate work, use SSH or call tools from other extensions or servers. The thread's session
registers only those four and loads no extensions, skills or templates, so the limit does not
depend on the prompt. Tool calls copied from the main conversation grant nothing.

**This is not a filesystem sandbox.** The four tools can read any local path Pi can, including paths
outside the project. Use the extension only in projects you trust, and do not ask a thread to read
secrets. The extension itself runs with Pi's operating-system permissions.
