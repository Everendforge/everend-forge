<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/everend-forge-logo-on-dark.png">
    <img src="assets/everend-forge-logo-on-light.png" width="140" alt="Everend Forge mark">
  </picture>
</p>

<h1 align="center">Everend Forge</h1>
<p align="center">
  Three free, open-source apps for worldbuilding, branching stories, and publication.<br />
  Everend Forge Suite is the optional private, integrated desktop product.
</p>

<p align="center">
  <a href="README.es.md">Español</a> ·
  <a href="https://website-everend-forge.pages.dev/">Product site</a> ·
  <a href="https://github.com/SoleipDreams/everend-forge-worldnotion/releases/latest">Download WorldNotion</a> ·
  <a href="https://github.com/SoleipDreams/everend-forge-pathbranching/releases/latest">Download PathBranching</a> ·
  <a href="https://github.com/SoleipDreams/everend-forge-compendium/releases/latest">Download Compendium</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/apps-free%20%26%20open%20source-16815d.svg" alt="Free and open-source apps">
  <img src="https://img.shields.io/badge/standalone%20code-MIT%20OR%20Apache--2.0-blue.svg" alt="Code license MIT OR Apache-2.0">
  <img src="https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg" alt="Documentation license CC BY 4.0">
</p>

The suite is built around an open format rather than a single app. Canon lives in Markdown vaults, interactive stories export to JSON/YAML runtime packages, and engine plugins consume those packages without depending on authoring tools.

## How the tools connect

```mermaid
flowchart LR
  V[Portable Markdown vault] --> W[WorldNotion]
  V --> P[PathBranching]
  V --> C[Compendium]
  P --> C
  P --> R[Runtime package] --> E[Engine plugins]
  W --> S[Optional paid Suite]
  P --> S
  C --> S
```

## Start Here

- [Roadmap](ROADMAP.md): staged plan for the suite.
- [Architecture](docs/Docs/architecture.md): how the parts fit together.
- [Repository map](docs/Docs/repo-map.md): where each project lives.
- [Business model](docs/Docs/monetization.md): free apps, private Suite, and paid services.
- [Licenses](LICENSE): the license scope for this portal.
- [Brand policy](TRADEMARKS.md): permitted references to Everend projects and marks.
- [Contributing](CONTRIBUTING.md): how to choose the right repo for a change.
- [Governance](GOVERNANCE.md): early stewardship rules.

## Repositories

<table>
<tr>
<td width="72" align="center"><img src="assets/worldnotion-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-worldnotion"><b>Everend WorldNotion</b></a><br />Free desktop app for portable Markdown worldbuilding.</td>
</tr>
<tr>
<td width="72" align="center"><img src="assets/pathbranching-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-pathbranching"><b>Everend PathBranching</b></a><br />Free visual editor for branching stories and runtime exports.</td>
</tr>
<tr>
<td width="72" align="center"><img src="assets/everend-compendium-icon.png" width="56" alt=""></td>
<td><a href="https://github.com/SoleipDreams/everend-forge-compendium"><b>Everend Compendium</b></a><br />Free publisher for read-only, shareable world encyclopedias and stories.</td>
</tr>
</table>

- [Specs](https://github.com/SoleipDreams/everend-forge-specs): shared contracts for vaults, branching graphs, runtime packages, and validation reports.
- [Plugins](https://github.com/SoleipDreams/everend-forge-plugins): runtime adapters for game engines.
- [Demo world](https://github.com/SoleipDreams/everend-forge-demworld): a synthetic sample universe for trying the tools.

The standalone apps are free to download and licensed for open use. Everend Forge Suite is a separate paid product that bundles them with a unified workflow, integration, activation, updates, and support. Buying the Suite does not change the apps' open-source licenses.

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

Documentation is licensed under CC BY 4.0; source snippets are licensed under MIT OR Apache-2.0. The licenses apply only to their stated materials; Everend marks and logos are covered by [the brand policy](TRADEMARKS.md).

## Support

If Everend Forge is useful to you, you can support its development on [Ko-fi](https://ko-fi.com/heinzdbv).

