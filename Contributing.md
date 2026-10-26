# Contributing

This page gives a small, source-aligned checklist for code and documentation contributions.

## Before opening a change

1. Keep the change focused and follow the surrounding source conventions.
2. For code changes, run the project build and tests with the verified JDK 25 environment:

   ```powershell
   .\gradlew.bat build
   ```

3. For documentation changes, verify names, defaults, and examples against source at the documented revision. Update [Source evidence](Source-evidence) when claims change.
4. Include the affected Minecraft/Forge side and any relevant mod versions in a bug report or pull request description.

## Public API changes

Update the matching API page when changing public signatures, defaults, packet behavior, or serialized fields. Keep examples limited to signatures and ZenScript methods present in the source. Do not claim a wider compatibility range than the project has verified.

## See also

- [Development](Development)
- [Server API](Server-API)
- [Source evidence](Source-evidence)
