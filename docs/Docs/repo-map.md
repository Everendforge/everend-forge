# Repository Map

## Portal

- https://github.com/SoleipDreams/everend-forge

Main overview, roadmap, governance, contribution guide, and cross-repo coordination.

This repository is documentation-first during foundation work. After WorldNotion and PathBranching reach beta-quality integration surfaces, it is intended to also become the Everend Forge suite shell: a Tauri + React app that mounts the authoring apps as workspace pages while keeping them available as standalone tools.

## Spec

- https://github.com/SoleipDreams/everend-forge-specs

Shared contracts for vaults, entities, branching graphs, runtime packages, and validation reports.

## Apps

- https://github.com/SoleipDreams/everend-forge-worldnotion
- https://github.com/SoleipDreams/everend-forge-pathbranching
- https://github.com/SoleipDreams/everend-forge-compendium

WorldNotion is the worldbuilding vault app. PathBranching is the visual branching narrative editor.

Everend Compendium is a standalone static-site generator and public reader. It consumes the portable vault plus a deliberately limited editorial projection of saved PathBranching stories; it never writes authoring data and never publishes interactive logic.

Both apps should continue to own their product areas and expose public integration surfaces for the future suite. The suite should consume those surfaces by compatible release or pinned commit, not by assuming every latest development change is immediately suite-safe.

## Runtime adapters

- https://github.com/SoleipDreams/everend-forge-plugins

Shared runtime adapter roadmap. Engine-specific repos may split out later.
