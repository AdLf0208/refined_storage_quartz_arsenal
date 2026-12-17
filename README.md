# Refined Storage - Quartz Arsenal for Horizon

A Horizon port of **Refined Storage - Quartz Arsenal 1.0.8**
(`refinedmods/refinedstorage-quartz-arsenal`, MIT) for Minecraft 26.3.

Despite the name, the addon contains **no tool, weapon or block**: its whole content is
two items — `refinedstorage_quartz_arsenal:wireless_crafting_grid` and
`refinedstorage_quartz_arsenal:creative_wireless_crafting_grid` — with four item models,
two textures, eighteen locales and one shaped recipe. That is what this port carries, and
nothing is invented around the name.

**Format: the SDK package (Horizon mod API 0.2).** One flat
`refinedstorage_quartz_arsenal.hmod` holds `horizon-mod.toml`, `Cargo.toml`,
`src/lib.rs` (the one `impl mod_api::Hooks` — no hook, because this slice is a content
carry), `src/runtime.rs` (the campaign's pure census, byte-identical to the retired
`.hnmod` port, 10 tests) and the content in `assets/` + `data/`. See
[notes.md § "Migration to the SDK format"](notes.md) for the file map, the census, the
gaps and the traps.

## What a player gets, and what they do not

Both grids register, give with `/give`, draw their carried models and occupy one slot each
(`max_stack_size: 1`, because the item holds per-stack state upstream). **Right-clicking one
does not open a crafting grid**: the parent port (`refinedstorage`) now ships a crafting
grid *block* with its 9x6 menu and the `#refinedstorage:crafting_grids` tag, but there is
still no item-reachable crafting surface and no `refinedstorage:network_bound` property or
parent-exposed network binding for this addon's items to use. The active/inactive model
switch, the item's FE buffer, the network binding, the key bind, the config knobs and a
creative tab are all open; see `notes.md` for the full gap list.

## Build and test

The slice pipeline is GitHub-hosted (Tier G primary): the author repo
`AdLf0208/refined_storage_quartz_arsenal` workflow on branch
`test/github-actions-refinedstorage_quartz_arsenal` runs fmt, clippy, the unit tests, the
package build (twice, compared byte-identical), `check`, `fits` and the in-game e2e with an
inverted SELFTEST leg. The entry point is `ports/tools/gh-slice.sh`
(`prepare`, `dispatch`, `watch-bg`, `await`, `mirror`); `mirror` deploys the verified
`.hmod` back to the port root. The canonical procedure is
`ports/_shared/github-actions-pipeline.md`. Local cargo runs are fallback-only and are
not used here.

Static content checks that need no build:

```sh
python3 tools/check_content.py      # the carried tree's cross-reference check
python3 tools/gen_content.py --check  # re-derives assets/+data/ from the jar
```

## In-game check

`tools/e2e.sh` is the scenario: both ids give, `/give 2` lands as two stacks of one, a
plausible absent sibling id is refused while a vanilla stick still gives, and a
counterfactual run on an unmodded control game proves the differential; `SELFTEST=1`
inverts the stack-shape assertion and must fail. The hosted workflow runs the default leg
and the inverted SELFTEST leg; the 0.2.1 evidence (default PASS + `EXIT:0`, control PASS,
SELFTEST FAIL + `EXIT:1`) is recorded in `notes.md` and
`../_shared/evidence/refinedstorage_quartz_arsenal/`.
