# Contributing to Starter Infinity Chest

Follow the [shared contribution guidelines](https://github.com/prprnya/.github/blob/main/CONTRIBUTING.md) and the project-specific requirements below.

[data.lua](data.lua) defines the item and entity. [control.lua](control.lua) registers the starting item through the freeplay interface and handles opening and closing the chest. Keep those handlers scoped to the starter chest.

## In-game verification

Use disposable saves and record the Factorio version, scenario, and enabled mods. Check the affected cases against [Usage](README.md#usage) and [Compatibility](README.md#compatibility).

- Start freeplay with the crash-site cutscene enabled and disabled. Check that each new player receives exactly one chest and that other starting items remain intact. Include a non-admin multiplayer player.
- Add the mod to an existing save. Check that existing players receive no retroactive grant and a newly created player receives one chest.
- Place, mine, and replace the unopened chest. Open it, verify that mining is blocked, configure filters, take items, and close it. Verify that the chest disappears and the taken items remain.
- Check filters with and without Quality. Confirm that opening and closing an ordinary infinity chest leaves it intact.

## Documentation and localization

Keep the [README](README.md) focused on players. When changing visible text, compare the section names and keys in [each locale](locale/) against [English](locale/en/). Check translated names, descriptions, and any rich text in the game.

## Commit messages

Write commit messages in English and follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Packaging and release

1. Set the release version in [info.json](info.json) and add a matching dated entry at the top of [changelog.txt](changelog.txt). Review the short description and README together. The Mod Portal displays them as the summary and full description.
2. A branch push runs [Package](.github/workflows/package.yml). It reads the mod name and version from the selected commit and uses `git archive` with the repository's [export rules](.gitattributes). Inspect `<name>_<version>.zip` for a single matching top-level directory, metadata, Lua files, locales, and assets. Test the packaged mod before tagging.
3. **Pushing a tag matching `v*.*.*` triggers publication.** Tag the verified commit as `v<version>`. For a manual [Release](.github/workflows/release.yml), supply the existing tag's version **without** the `v` prefix. Both paths package the tagged revision and check its version against the requested release.
4. Release uses the `FACTORIO_MOD_PORTAL_TOKEN` secret to upload the ZIP and then update the listing. Verify the published version, download, summary, and description. If the listing update fails, check whether the upload already succeeded before retrying.
