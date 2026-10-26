# Screenshot manifest

This manifest tracks real client captures for NecroTempus's user-facing visual features. `Pending` means no suitable image has been captured yet; filenames in those rows are reserved names, not links to existing files.

## Captures

### Boss bars

- **Status:** Pending
- **Filename:** `boss-bars.png`
- **Target:** [Boss bars](Boss-Bars), Display behavior
- **Alt text:** NecroTempus boss bar showing its title, fill, color, and style.
- **Caption:** Example custom boss bar rendered by a NecroTempus client.
- **Reproduction state:** On a compatible server, create a `BossBar` through `BossBarManager`, add the test player as a viewer, make it visible, and keep the bar active while capturing. A Wither boss was spawned during the local client session, but the display was out of view and no clean boss-bar image was obtained.

### Titles

- **Status:** Pending
- **Filename:** `titles.png`
- **Target:** [Titles](Titles), Display behavior
- **Alt text:** A title and subtitle displayed together at the center of the game screen.
- **Caption:** Example title and subtitle with their configured fade timings.
- **Reproduction state:** On a compatible server, send a `TitleComponent` containing both a title and subtitle to the test player through `TitleManager`; capture while both elements are visible.

### Action bars

- **Status:** Pending
- **Filename:** `action-bars.png`
- **Target:** [Action bars](Action-Bars), Display behavior
- **Alt text:** A NecroTempus action-bar message above the hotbar.
- **Caption:** Example action-bar text sent by server code.
- **Reproduction state:** On a compatible server, send an `ActionBar` to the test player through `ActionBarManager`; capture before the overlay counter expires. The `time` value's documented unit and valid range remain unknown.

### Player list

- **Status:** Pending
- **Filename:** `player-list.png`
- **Target:** [Player list](Player-List), Display behavior
- **Alt text:** A custom player list with header, player heads, ping, and footer.
- **Caption:** Example custom Tab list with a header and footer.
- **Reproduction state:** On a compatible server with at least one other player/profile available, send a `PlayerTab` containing header, footer, and a cell; open the player list and capture while visible.

### Scoreboard

- **Status:** Complete
- **Filename:** `scoreboard-sidebar.png`
- **Target:** [Scoreboard](Scoreboard), Sidebar display
- **Alt text:** A scoreboard sidebar titled NecroTempus shows the Alpha entry while hiding its numeric score.
- **Caption:** Local test objective with one entry; `hideScores=true` suppresses the numeric value.
- **Reproduction state:** Fresh local creative world `NecroTempusWikiCapture`; `ScoreBoard=true`, `hideScores=true`, and `titleBackground=false`. Added objective `ntwiki` with title `NecroTempus`, set entry `Alpha` to 8, and displayed `ntwiki` in the sidebar. Captured with Minecraft 1.7.10's F2 screenshot function.
- **Image:** ![A NecroTempus sidebar displays Alpha with its numeric score hidden.](wiki-assets/screenshots/scoreboard-sidebar.png)

### Entity glow

- **Status:** Pending
- **Filename:** `entity-glow.png`
- **Target:** [Entity glow](Entity-Glow), Display behavior
- **Alt text:** An entity outlined in the configured glow color and width.
- **Caption:** Example per-viewer entity outline.
- **Reproduction state:** On a compatible server, call `GlowManager.glow` for an entity visible to the test player, set a short positive duration, and capture before it expires. Record the selected RGB color and `glowOutlineWidth` in the final caption.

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

- **Status:** Pending
- **Filename:** `chat-heads.png`
- **Target:** [Chat heads](Chat-Heads), Sender lookup
- **Alt text:** A player head appears beside a message from a recognized sender.
- **Caption:** Example chat message resolved to the sender's player profile.
- **Reproduction state:** Join a server with a second player and send a message whose packet provides a sender UUID; keep `ChatHeads=true`, ensure the sender skin is available, and capture the message with its head.

### Server detection

- **Status:** Pending
- **Filename:** `server-detection.png`
- **Target:** [Compatibility](Compatibility), Crucible server-list detection
- **Alt text:** A Crucible server entry shows the NecroTempus icon and tooltip in the multiplayer list.
- **Caption:** Example server-list detection from Crucible extended ping data.
- **Reproduction state:** Configure a reachable Crucible server that advertises the `Crucible` and `necrotempus` mod-data keys in extended server-list ping data. Refresh the multiplayer list and capture its entry with the NecroTempus icon and tooltip.

## See also

- [Feature index](Features)
- [Coverage report](Coverage-report)
- [Source evidence](Source-evidence)
