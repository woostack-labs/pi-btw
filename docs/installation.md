# Installation and updates

The [README](../README.md#install) covers the normal npm installation and the versions you need.
Newer Pi versions are allowed, but each release is tested only against the Pi version pinned in its
`package.json`.

## Install from Git

```sh
pi install git:github.com/woostack-labs/pi-btw
```

This follows the default branch, including unreleased commits. Use only one source: remove the
registered one before switching between npm, Git and a local checkout, or Pi loads the extension
twice.

## Moving from the older unscoped pi-btw extension

This package replaces the unscoped `pi-btw` npm package and is not an upgrade of it. Find the old
one with `pi list` and `pi config`, remove or disable it, then install this one and reload. With
both enabled, each registers `/btw` and Pi may rename the commands. The old extension's aliases,
mode commands and model overrides do not exist here. Its saved history is neither imported nor
deleted.

## Updates and rollback

Let side requests finish first, because a reload stops them. Update, then restart Pi or run
`/reload`:

```sh
# This extension, installed from npm
pi update npm:@howarewoo/pi-btw

# This extension, installed from Git
pi update git:github.com/woostack-labs/pi-btw

# All installed extensions
pi update --extensions
```

Plain `pi update` updates only Pi itself.

To pin a version or go back to one, install it by number from the
[npm version list](https://www.npmjs.com/package/@howarewoo/pi-btw?activeTab=versions), or by Git tag:

```sh
pi install npm:@howarewoo/pi-btw@<version>
pi install git:github.com/woostack-labs/pi-btw@v<version>
```

A pinned installation stays on that version until you install another. Going back does not undo
changes a newer version made to saved threads, so check the [changelog](../CHANGELOG.md) for
migration notes first.
