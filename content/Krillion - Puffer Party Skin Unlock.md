---
created: 2026-11-27T12:15
updated: 2026-11-27T12:18
tags:
  - publish
publish: true
---
I have been playing krillion.io way too much. Its puffer party minigame is a nice way to demonstrate superiority between friends. To further increase my status in krillion I vibe-engineered a script to unlock all the skins.

The game tracks daily streaks for guest players client-side, thus the script modifies `localStorage` (`krillion:stats:v1`) to create missing daily history entries.

![[Krillion - Puffer Party Skin Unlock_.png]]

[GitHub Gist](https://gist.github.com/riberoc/8198b0d3ab4a7f1b4c64b6b2b4f54e5d)