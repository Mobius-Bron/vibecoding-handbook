# Versioned Save State

<!-- id: design-versioned-save-state | tags: design-pattern, game, simulation -->

[简体中文](versioned-save-state.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when game progress must survive releases that change the runtime object model.

## Example

Save a format version, level ID, and recoverable player data. On load, choose a reader or migration for the version and rebuild runtime objects by stable ID.

## Trade-offs

Define which versions are supported and test migrations and corrupt input. A temporary file and platform-supported replacement can reduce damage from an interrupted write.

Reference [Godot, Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html).
