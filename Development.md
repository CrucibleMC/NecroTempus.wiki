# Development

This page records the verified build environment, Gradle tasks, and source layout for contributors to NecroTempus.

## Build environment

- The repository targets Minecraft 1.7.10 and Forge 10.13.4.1614.
- CI and the release workflows set up JDK 25. The checked-in `.java-version` also selects 25.
- The README lists Java 8 for users. `gradle.properties` selects Jabel syntax support, which compiles modern syntax to Java 8 bytecode; this does not make Java 8 the project's documented build JDK.

## Gradle commands

Run these commands from the repository root. The task names were verified with `gradlew.bat tasks --all` at the wiki's source revision.

```powershell
.\gradlew.bat build
.\gradlew.bat test
.\gradlew.bat runClient
.\gradlew.bat runServer
```

The CI workflow runs `./gradlew build`. The release workflow runs `./gradlew clean --refresh-dependencies build` before packaging.

## Source layout

- `src/main/java/.../api/` contains the public action-bar, boss-bar, glow, player-tab, and title APIs.
- `src/main/java/.../modules/features/` contains feature models, client rendering, and network handlers.
- `src/main/java/.../modules/mixin/` contains mixin definitions and integration gates.
- `src/main/resources/assets/necrotempus/` contains glyph, font, and other mod resources.
- `src/test/java/` contains unit tests for selected models, render policy, packet behavior, and sender detection.

## Documentation boundary

Keep user instructions in the feature pages and exact method signatures in [Server API](Server-API) and its child pages. Update [Source evidence](Source-evidence) when a documentation claim changes, and keep unsupported runtime compatibility claims marked as TODO.

## See also

- [Contributing](Contributing)
- [Configuration](Configuration)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
