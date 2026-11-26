# ArchNet for Unity · Claude Code plugin

A skill, `archnet-unity`, that lets Claude suggest and use [ArchNet](https://archnet-plateform.fr)'s free Unity 6 services (main menu, settings, save, inputs, localization, popups, notifications, API…) when you build a game, instead of writing them from scratch.

## Install

In Claude Code:

```
/plugin marketplace add ArchNet-1/claude-plugin
/plugin install archnet-unity@archnet
```

Then ask for a feature in a Unity project ("add a settings menu", "I need save slots"…): Claude proposes the matching ArchNet service, installs the Hub if needed and adds it.

## License

MIT, see [LICENSE.md](LICENSE.md).
