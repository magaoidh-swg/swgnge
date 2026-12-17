# Agent guide: magaoidh-swg/swgnge

This fork of SWG-Source/swg-main is what one private NGE server's image is built from. Its
submodules point at the magaoidh-swg `swgsource-*` forks, pinned here; the build takes the pins
of this repository.

## What kind of server this builds

A private, single-user server for development. Test accounts and test characters on the
deployed server are fine and expected: work is verified there with them, in game and in the
server's logs, before an issue is closed.

- Never act on the owner's own accounts or characters.
- Restart the server only with nobody online and after a backup.
- Never try a destructive tool on the deployed server just to see it refuse.
- This repository is public: no host names, addresses, account names or keys in commits,
  issues or pull requests.

## Changes

Keep this fork close to upstream: move the submodule pins, and nothing else, unless a build
needs it. Game-side changes go in the `swgsource-*` forks, each as the smallest possible diff.
Agent skills for SWG Source servers are in
[magaoidh-swg/swg-server-skills](https://github.com/magaoidh-swg/swg-server-skills) (plugin
`swg-source`).
