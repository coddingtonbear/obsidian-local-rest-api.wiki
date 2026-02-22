On OSX, a feature called "AppNap" can interfere with interacting with Obsidian Local REST API while Obsidian is in the background because, when Obsidian is backgrounded, the app is suspended to save power.

> [!WARNING]
> This solution was contributed by a community member (see https://github.com/coddingtonbear/obsidian-local-rest-api/issues/222 ) and has not been verified by the maintainer team. Use this solution at your own risk!


# How to disable AppNap for Obsidian

You can disable this feature for Obsidian by running the following command:

```bash
defaults write md.obsidian NSAppSleepsWhenInactive -bool NO
```

# How to re-enable AppNap for Obsidian

If you at some point want to re-enable AppNap, you can run:

```bash
defaults delete md.obsidian NSAppSleepsWhenInactive
```

