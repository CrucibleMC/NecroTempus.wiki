# Installation

This page covers NecroTempus installation for Minecraft 1.7.10 clients and servers.

## Requirements

- Minecraft 1.7.10 with Forge 10.13.4.1614.
- Java 8, as listed by the project README.
- Omniconfig, declared as a required mod dependency by NecroTempus.
- A Mixin provider; the README lists 0.8.5 or newer and gives UniMixins as an example. The three checked-in Mixin configurations specify `minVersion: 0.8.5-GTNH`; confirm that the provider bundled with your instance satisfies that value.

The project's Gradle dependencies also list Crucible, Angelica, Botania, Baubles, CustomNPC+, and CraftTweaker, but most are compile-only or non-publishable development dependencies. They are not all general installation requirements. See [Compatibility](Compatibility) for source-confirmed integration points.

## Client installation

1. Use a Minecraft 1.7.10 Forge 10.13.4.1614 instance.
2. Place the NecroTempus, Omniconfig, and compatible Mixin-provider JARs in that instance's `mods` folder.
3. Start or restart the instance.

Install NecroTempus on clients that should render its server-driven UI features.

## Server installation

1. Use the server platform and Forge environment required by your modpack.
2. Place NecroTempus and its required runtime dependencies in the server's `mods` folder.
3. Restart the server.

Crucible is the project's server API integration target. The source does not provide a complete platform/version matrix for every server-side API method. **TODO:** confirm the minimum supported server distribution and Crucible revision with a maintainer.

## Updating and removal

Stop the client or server before replacing or removing JARs. Back up the instance configuration and server world before an update. Replace the NecroTempus JAR and restart; keep Omniconfig and the Mixin provider if another installed mod uses them. To remove NecroTempus, remove its JAR and restart. The repository does not document version-specific config migrations or automatic cleanup of generated configuration, so retain a backup and review the config before deleting it.

## Verification checklist

- The instance uses Minecraft 1.7.10 and Forge 10.13.4.1614.
- NecroTempus, Omniconfig, and a compatible Mixin provider are present in the appropriate `mods` folder.
- The game or server starts without missing-dependency or Mixin configuration errors.
- The instance creates or loads `NecroTempusConfig.cfg`; see [Configuration](Configuration).
- Verify a feature with a server or script that actually sends it; a client install alone does not create server content.

## TODO

> Confirm the provider/version combination that satisfies the checked-in `0.8.5-GTNH` Mixin minimum, and document the supported server distribution and Crucible versions.

## See also

- [Configuration](Configuration)
- [Compatibility](Compatibility)
- [Troubleshooting](Troubleshooting)
