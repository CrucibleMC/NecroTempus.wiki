# Screenshot manifest

This manifest tracks real client captures for NecroTempus's user-facing visual features. `Pending` means no suitable image has been captured yet; filenames in those rows are reserved names, not links to existing files.

## Captures

### Boss bars

- **Status:** Complete
- **Filename:** `boss-bars.png`
- **Target:** [Boss bars](Boss-Bars), Display behavior
- **Alt text:** NecroTempus boss bar showing its title, fill, color, and style.
- **Caption:** Example custom boss bar rendered by a NecroTempus client.
- **Reproduction state:** Local Crucible 1.7.10 server. The test harness created a blue `NOTCHED_10` bar at 72 percent, added the connected player, and captured it with Minecraft's F2 screenshot function.
- **Image:** ![A blue NecroTempus boss bar shows its title, 72 percent fill, and notched style.](wiki-assets/screenshots/boss-bars.png)

### Titles

- **Status:** Complete
- **Filename:** `titles.png`
- **Target:** [Titles](Titles), Display behavior
- **Alt text:** A title and subtitle displayed together at the center of the game screen.
- **Caption:** Example title and subtitle with their configured fade timings.
- **Reproduction state:** Local Crucible 1.7.10 server. The test harness sent a `TitleComponent` with title and subtitle through `TitleManager`; captured while both were visible with F2.
- **Image:** ![A title and subtitle appear together at the center of the game screen.](wiki-assets/screenshots/titles.png)

### Action bars

- **Status:** Complete
- **Filename:** `action-bars.png`
- **Target:** [Action bars](Action-Bars), Display behavior
- **Alt text:** A NecroTempus action-bar message above the hotbar.
- **Caption:** Example action-bar text sent by server code.
- **Reproduction state:** Local Crucible 1.7.10 server. The test harness sent an `ActionBar` to the connected player through `ActionBarManager`; captured above the hotbar before the overlay counter expired. The `time` value's documented unit and valid range remain unknown.
- **Image:** ![A NecroTempus action-bar message appears just above the hotbar.](wiki-assets/screenshots/action-bars.png)

### Player list

- **Status:** Complete
- **Filename:** `player-list.png`
- **Target:** [Player list](Player-List), Display behavior
- **Alt text:** A custom player list shows its header, the Developer profile head and name, ping bars, and footer.
- **Caption:** Local Crucible Tab list with a custom header, one player cell, ping, and footer.
- **Reproduction state:** The local harness sent a `PlayerTab` with custom header, footer, and a player cell to the connected `Developer` profile. Captured manually with Tab held while pressing F2. This verifies the single-player cell; a multi-player layout was not tested.
- **Image:** ![A custom player list shows its header, the Developer profile head and name, ping bars, and footer.](wiki-assets/screenshots/player-list.png)

### Scoreboard

- **Status:** Complete
- **Filename:** `scoreboard-sidebar.png`
- **Target:** [Scoreboard](Scoreboard), Sidebar display
- **Alt text:** A scoreboard sidebar titled NecroTempus shows the Alpha entry while hiding its numeric score.
- **Caption:** Local test objective with one entry; `hideScores=true` suppresses the numeric value.
- **Reproduction state:** Fresh local creative world `NecroTempusWikiCapture`; `ScoreBoard=true`, `hideScores=true`, and `titleBackground=false`. Added objective `ntwiki` with title `NecroTempus`, set entry `Alpha` to 8, and displayed `ntwiki` in the sidebar. Captured with Minecraft 1.7.10's F2 screenshot function.
- **Image:** ![A NecroTempus sidebar displays Alpha with its numeric score hidden.](wiki-assets/screenshots/scoreboard-sidebar.png)

### Entity glow

- **Status:** Complete
- **Filename:** `entity-glow.png`
- **Target:** [Entity glow](Entity-Glow), Display behavior
- **Alt text:** A Pig is partly hidden behind a stone wall while its full cyan outline remains visible through the wall.
- **Caption:** The cyan entity outline reveals the full Pig silhouette where a stone wall obscures about half of its body.
- **Reproduction state:** Local Crucible 1.7.10 server with client `enableEntityGlow=true` and `glowOutlineWidth=1`. The test Pig received RGB `0x44AAFF`; captured with Minecraft's F2 function at 20:21:10 while it was partly behind a stone wall.
- **Image:** ![A Pig is partly hidden behind a stone wall while its full cyan outline remains visible through the wall.](wiki-assets/screenshots/entity-glow.png)

### Custom glyphs

- **Status:** Complete
- **Filename:** `glyphs-modern-fonts-chat.png`
- **Target:** [Custom glyphs](Custom-Glyphs), Captured example
- **Alt text:** The client chat shows the shipped cake texture for the custom glyph alongside Greek and Cyrillic text.
- **Caption:** The shipped U+1F7F glyph rendered as the cake texture in local client chat.
- **Reproduction state:** Local Minecraft 1.7.10 client in the fresh `NecroTempusWikiCapture` world, with `glyphs=true` and the shipped `assets/necrotempus/glyphs/glyphs.json` loaded. Send the U+1F7F character in chat and capture the rendered cake texture with F2. This capture used the development client and is not a compatibility matrix.
- **Image:** ![The U+1F7F custom glyph renders as a cake texture in chat.](wiki-assets/screenshots/glyphs-modern-fonts-chat.png)

### Modern fonts

- **Status:** Complete
- **Filename:** `glyphs-modern-fonts-chat.png`
- **Target:** [Modern fonts](Modern-Fonts), Captured example
- **Alt text:** Greek and Cyrillic text rendered in the modern font atlas in client chat.
- **Caption:** Greek and Cyrillic sample text rendered from the shipped modern-font atlas.
- **Reproduction state:** Same local Minecraft 1.7.10 client capture as the custom-glyph example; `modernFonts=true`, `angelicaModernFontsIntegration=true`, and the shipped `modern_fonts.json` providers loaded. Display `Γειά Жуки` in chat and capture with F2. The shared screenshot also shows the custom glyph.
- **Image:** ![Greek and Cyrillic text rendered in the modern font atlas in chat.](wiki-assets/screenshots/glyphs-modern-fonts-chat.png)

### Chat heads

- **Status:** Complete
- **Filename:** `chat-heads.png`
- **Target:** [Chat heads](Chat-Heads), Sender lookup
- **Alt text:** A player head appears beside a message from a recognized sender.
- **Caption:** Example chat message resolved to the sender's player profile.
- **Reproduction state:** Local Crucible 1.7.10 server. The connected `Developer` profile sent a normal chat message; the rendered message included its player head and was captured with F2. This confirms the local sender path; a second-player UUID lookup was not exercised.
- **Image:** ![A head appears beside a chat message from the local Developer profile.](wiki-assets/screenshots/chat-heads.png)

### Server detection

- **Status:** Complete
- **Filename:** `server-detection.png`
- **Target:** [Compatibility](Compatibility), Crucible server-list detection
- **Alt text:** A reachable Crucible server entry displays the NecroTempus icon in the multiplayer list.
- **Caption:** The local Crucible entry displays its NecroTempus icon from extended ping data.
- **Reproduction state:** Local Crucible 1.7.10 server advertised the `Crucible` and `necrotempus` mod-data keys. After refreshing the list, the local row showed the NecroTempus icon. Its hover text showed latency only, so the custom mod-count tooltip was not captured. Two unrelated disconnected saved entries are visible above it.
- **Image:** ![A reachable Crucible server entry displays a NecroTempus icon in the multiplayer list.](wiki-assets/screenshots/server-detection.png)

## See also

- [Feature index](Features)
- [Coverage report](Coverage-report)
- [Source evidence](Source-evidence)
