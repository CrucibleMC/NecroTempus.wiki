# Troubleshooting

This page gives source-backed checks for common NecroTempus installation and rendering problems.

## The game or server does not start

- Confirm the instance runs Minecraft 1.7.10 and Forge 10.13.4.1614.
- Check that Omniconfig and a compatible Mixin provider are installed. The project's Mixin JSON files declare `minVersion: 0.8.5-GTNH`; the exact provider/version combination still needs maintainer confirmation.
- Review the client or server startup log for missing-mod, dependency, or Mixin errors. Include the relevant error and mod list when requesting help; remove account tokens and other private values first.

## A server-driven feature is missing

- Confirm the viewer's client has NecroTempus installed and enabled for that feature.
- Verify that server code or a script actually sent the action bar, title, player tab, boss bar, or glow update to the intended player.
- For Crucible Bukkit API hooks, check that the server is a compatible Crucible environment; source mixins target CraftBukkit `v1_7_R4` classes.
- Confirm the setting for features that expose one (`PlayerTab`, `ScoreBoard`, `glyphs`, `modernFonts`, `ChatHeads`, or `enableEntityGlow`) and restart the client after changing configuration. The config class is marked non-reloadable.

## Glyphs or fonts do not update

Check `glyphs` or `modernFonts`, the matching Angelica integration option if using Angelica, and the resource paths in the JSON definitions. Restart the client after changing font resources: the modern-font loader keeps its initialized map across later resource reloads.

## Chat heads do not identify a sender

Review `senderDetection`, `handleSystemMessages`, `detectNameAliases`, and `nameAliases` in [Configuration](Configuration). `UUID_ONLY` has no name fallback when the packet UUID is absent. Name-based detection requires a profile discoverable from server player information or a loaded entity, and Minecraft 1.7.10 does not reliably distinguish system chat from player chat.

## Angelica rendering differs

Make sure the main feature is enabled as well as its corresponding Angelica option. For example, `angelicaGlyphsIntegration` has no effect when `glyphs` is disabled. Glow also depends on `enableEntityGlow` because its entity-rendering mixins are gated by that setting.

## CraftTweaker methods are unavailable

Check that CraftTweaker and NecroTempus are both loaded on the client and that the startup log contains no script registration errors. The source emits `CraftTweaker is not available.` when its reflective registration attempt fails.

## Information to include in a support report

Include Minecraft and Forge versions, NecroTempus and relevant integration mod versions, whether the problem occurs on the client or server, the relevant config entries, reproduction steps, and the matching startup-log section. Redact usernames, server addresses, tokens, and other private information.

## See also

- [Installation](Installation)
- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Source evidence](Source-evidence)
