# Submitting to the Obsidian Community Plugin Store

Publishing a plugin to Obsidian's official community list is done via pull request to [obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases).

1. Make sure a tagged GitHub release exists on this repo whose tag/version matches `manifest.json`, with `manifest.json`, `main.js`, and `styles.css` attached as individual (non-zipped) release assets.
1. Fork [obsidianmd/obsidian-releases](https://github.com/obsidianmd/obsidian-releases) and edit `community-plugins.json`, adding an entry at the end of the array:
   ```json
   {
     "id": "metronome-plus",
     "name": "Metronome Plus",
     "author": "Alexander Kabanov",
     "description": "Add interactive metronomes to your notes.",
     "repo": "akabanov/obsidian-metronome-plugin"
   }
   ```
1. Open a pull request against `obsidian-releases` with that single change (only add your entry — don't reformat or touch other entries).

## Suggested PR message

> **Add Metronome Plus**
>
> This adds Metronome Plus, a plugin that lets you embed interactive, audible metronomes directly in your notes via a `metronome` code block — configurable tempo, meter, instrument, size, and visual style, with optional reading of tempo/meter from note frontmatter.
>
> It's a fork of Curt Grimes's original [Obsidian Metronome](https://github.com/curtgrimes/obsidian-metronome-plugin) plugin, now maintained independently under a new plugin ID (`metronome-plus`).
>
> - [x] I have tested the plugin on Desktop and mobile (tested on Desktop and iOS)
> - [x] My GitHub release contains all required files (`main.js`, `manifest.json`, `styles.css`)
> - [x] GitHub release name matches the exact version number in `manifest.json` (no `v` prefix)
> - [x] The `id` in my `manifest.json` matches the `id` in the `community-plugins.json` file
> - [x] My README.md describes the plugin's purpose and provides clear usage instructions
> - [x] I have read the [developer policies](https://docs.obsidian.md/Developer+policies)
> - [x] I have read the [submission requirements](https://docs.obsidian.md/Plugins/Releasing/Submission+requirements+for+plugins) and followed all guidelines
> - [x] I have added a license in the LICENSE file

## After submitting

The Obsidian bot runs automated checks against the PR; a maintainer then reviews it, which can take anywhere from a few days to several weeks. Address any review feedback by pushing further commits to the same branch — don't open a new PR.
