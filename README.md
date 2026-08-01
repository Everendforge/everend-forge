<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/everend-forge-logo-on-dark.png">
    <img src="assets/everend-forge-logo-on-light.png" width="140" alt="Everend Forge mark">
  </picture>
</p>

<h1 align="center">Everend Forge</h1>
<p align="center">
  An open source narrative creation suite for portable worldbuilding,<br />
  branching narrative design, and engine runtime integration.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg" alt="Docs license CC BY 4.0">
  <img src="https://img.shields.io/badge/code-MIT%20OR%20Apache--2.0-blue.svg" alt="Code license MIT OR Apache-2.0">
  <img src="https://img.shields.io/badge/model-open%20core-0a0e1a.svg" alt="Open core model">
</p>

The suite is built around an open format rather than a single app. Canon lives in Markdown vaults, interactive stories export to JSON/YAML runtime packages, and engine plugins consume those packages without depending on authoring tools.

## Start Here

- [Roadmap](ROADMAP.md): staged plan for the suite.
- [Architecture](docs/architecture.md): how the parts fit together.
- [Repository map](docs/repo-map.md): where each project lives.
- [Monetization](docs/monetization.md): open source friendly business options.
- [Contributing](CONTRIBUTING.md): how to choose the right repo for a change.
- [Governance](GOVERNANCE.md): early stewardship rules.

## Repositories

<table>
<tr>
<td width="72" align="center"><img src="assets/worldnotion-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-worldnotion"><b>EF Worldnotion</b></a><br />Desktop worldbuilding vault app.</td>
</tr>
<tr>
<td width="72" align="center"><img src="assets/pathbranching-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-pathbranching"><b>EF Pathbranching</b></a><br />Visual branching narrative editor.</td>
</tr>
<tr>
<td width="72" align="center"><img src="assets/everend-compendium-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-compendium"><b>EF Compendium</b></a><br />Static, public reading compendium for vault canon and editorial story scenes.</td>
</tr>
</table>

- [Specs](https://github.com/SoleipDreams/everend-forge-specs): shared contracts for vaults, branching graphs, runtime packages, and validation reports.
- [Aux Plugins](https://github.com/SoleipDreams/everend-forge-plugins): runtime plugin coordination and engine adapter roadmap.

## Principles

- Users own their files.
- Canon stays portable and readable in Markdown tools such as Obsidian.
- Runtime packages are data, not app-private state.
- Authoring apps are independent clients over the spec.
- The open source core remains useful without proprietary lock-in.
- Public examples use synthetic content, not private canon.

## Current Status

Everend Forge is in early foundation work. The first milestone is to stabilize Everend Spec v0.1 and then build Everend WorldNotion against it.

## Local Workspace

If you clone all Everend Forge repositories as sibling folders, open [everend-forge.code-workspace](everend-forge.code-workspace) in VS Code-compatible editors to work across the suite.

## License

This portal repository is documentation-first. Documentation is licensed under CC BY 4.0. Code snippets and future code in this repository should use MIT OR Apache-2.0 unless stated otherwise.

## Support

If Everend Forge is useful to you, you can support its development on [Ko-fi](https://ko-fi.com/heinzdbv).
