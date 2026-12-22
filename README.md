# @howarewoo/pi-btw

[![npm version](https://img.shields.io/npm/v/%40howarewoo%2Fpi-btw)](https://www.npmjs.com/package/@howarewoo/pi-btw)
[![npm downloads](https://img.shields.io/npm/dm/%40howarewoo%2Fpi-btw)](https://www.npmjs.com/package/@howarewoo/pi-btw)

A [Pi](https://pi.dev) extension for asking read-only side questions with `/btw` while the main conversation keeps working, each in its own thread with saved history.

![The wide BTW hub: four threads with colored status circles on the left, and on the right the selected conversation with a file read, a reply and a follow-up draft.](docs/images/btw-hub.svg)

_Drawn by the extension's own interface from made-up data._

## Why use it

Use it to look something up without interrupting the main conversation or adding to its context:

- Every `/btw <prompt>` starts a new thread. Threads run at the same time, and closing the hub does not stop them.
- A thread starts from a one-time snapshot of the main conversation, and nothing from the thread goes back into it.
- Threads can only read, search and list files. They cannot edit files or run commands, but they can read any local path Pi can, so don't point them at secrets. See [context and the read-only boundary](docs/read-only-boundary.md).
- Each turn uses the main session's current model and thinking level.
- Threads are saved in the main session file and come back after a reload. See [persistence](docs/persistence.md).

For side work that changes files, use the main session or an extension such as [pi-subagents](https://github.com/woostack-labs/pi-subagents).

## Install

You need Node 22.19 or newer and Pi 1.5.2 or newer.

```sh
pi install npm:@howarewoo/pi-btw
```

Extensions run with Pi's operating-system permissions, so review the source before installing.

Restart Pi, or run `/reload` in an idle session. Then run `/btw` with no prompt: the empty hub opens without a model request, which shows the extension is loaded. Press Esc to close it.

[Installation and updates](docs/installation.md) covers installing from Git, updating, pinning a version, rolling back and replacing the older unscoped `pi-btw` extension. Before 1.0, a minor release can include breaking changes, so read the [changelog](CHANGELOG.md) before upgrading.

## Quick start

`/btw` needs interactive Pi and a model: choose one with Pi's `/login` and `/model` commands. Side threads send requests to that provider, so they can cost money.

In a project containing `README.md` and `package.json`:

1. Start a side question:

   ```text
   /btw Read README.md and summarize this project's purpose in three bullets.
   ```

2. Press **Esc** to close the hub, then start another question:

   ```text
   /btw Read package.json and explain the main npm scripts.
   ```

3. Use **Up / Down** to select either thread. After its request finishes, send a
   follow-up in that thread's composer.

The hub now lists two independent threads. Run `/btw` with no prompt to reopen it at any time. [Using the hub](docs/hub.md) lists every key, including how to stop a request and copy a reply.

## Contributing

See [AGENTS.md](https://github.com/woostack-labs/pi-btw/blob/main/AGENTS.md) to run and check the project, the [release guide](docs/releases.md) to publish it, and the [security policy](https://github.com/woostack-labs/pi-btw/blob/main/SECURITY.md) to report a vulnerability.

## License

MIT. Includes adapted SDK isolation patterns from Dan Bachelder's pi-btw and native
transcript rendering from Adam Woo's pi-extended-subagents. See [LICENSE](LICENSE).
