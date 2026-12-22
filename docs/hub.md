# Using the hub

The hub opens over Pi when you run `/btw`. For a first run, start with the
[README quick start](../README.md#quick-start).

## Threads

`/btw <prompt>` always starts a new thread, even for a prompt you have used before. To continue
a thread, select it and write in its composer. A busy thread rejects the message and keeps your
draft; nothing is queued. A failed, cancelled or interrupted thread accepts new follow-ups.

Wide terminals list the threads on the left, oldest first, with the selected conversation on
the right. Narrow terminals show only the selected thread and its position in the list, and very
small ones ask you to resize. `›` marks the selected thread, and a circle shows its status:

| Circle    | Status              |
| --------- | ------------------- |
| ◉ accent  | Starting or running |
| ● green   | Idle                |
| ● red     | Failed              |
| ○ muted   | Cancelled           |
| ○ warning | Interrupted         |

![The narrow BTW hub: the selected conversation with a file read, a reply and an unsent follow-up draft.](images/btw-compact.svg)

_Drawn by the extension's own interface from made-up data. Narrow terminals cut off some of the
shortcut hints; the full list is below._

## Keys

| Key                               | Action                                                            |
| --------------------------------- | ----------------------------------------------------------------- |
| Esc                               | Close the hub, **without stopping requests**                      |
| Tab                               | Switch between the composer and the thread list                   |
| Up / Down, or Ctrl+Up / Ctrl+Down | Select the previous or next thread from either pane               |
| Enter in the thread list          | Go to the composer                                                |
| Enter in the composer             | Send the follow-up                                                |
| Shift+Enter or Ctrl+J             | Insert a newline                                                  |
| PageUp / PageDown                 | Scroll the conversation                                           |
| Mouse wheel (Pi fullscreen mode)  | Scroll the conversation under the pointer                         |
| Ctrl+End                          | Return to live output at the bottom                               |
| Ctrl+S                            | **Stop only the selected thread's current request**               |
| Ctrl+Y                            | Copy the latest reply                                             |
| Alt+Y                             | Copy the whole conversation, with Markdown headings for each side |

Submit, newline, thread selection and close also follow your Pi keybindings; the other keys are
fixed. Up and Down always select threads, even in a multiline draft, so move within the draft with
Left/Right and Home/End. Modified keys depend on your terminal; see Pi's terminal setup
documentation.

## Scrolling and drafts

A conversation follows live output until you scroll up. Scroll back to the bottom or press
Ctrl+End to follow it again. Outside Pi's fullscreen mode the terminal handles the mouse wheel, so
use the keys.

Each thread keeps its own draft and reading position while you switch threads or close the hub.
Both are lost when Pi restarts or reloads.

## Stopping and copying

Stopping a request keeps the part of the reply that had arrived. You can copy a partial reply; the
notice shows the thread's status. Copies contain only your messages and the replies: no context from
the main conversation, thinking or tool output.
