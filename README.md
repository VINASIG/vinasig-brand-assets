# VINASIG Brand Assets

The public reference archive for the VINASIG Logo System 1.0, its color palette, Space Grotesk typography and the accompanying creation records. VINASIG describes its agents as SI agents, using Super Intelligence as its naming convention.

<img src="01_Logos/Contained%20Mark/Exports/VINASIG%20Contained%20Brand%20Mark%20-%2040x%20-%201080x1080.png" alt="VINASIG contained mark" width="160" height="160">

Open the [palette website](https://brand.vinasig.io.vn/) to browse the base colors and deep tones, copy Hex colors and download the reviewed JSON or SVG. [English](https://brand.vinasig.io.vn/en/) is independently accessible. The original assets and their rights remain in this archive.

## Choose an asset

| Need                  | Asset                                                                                                                                                                                             | Selection notes                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Primary symbol        | [Primary mark SVG](<01_Logos/Primary Mark/Exports/VINASIG Primary Brand Mark - 25x25.svg>)                                                                                                        | Color symbol with a 25 by 25 master grid. The SVG has its own viewBox; the filename is not its pixel size.                   |
| Name and symbol       | [Primary horizontal lockup SVG](<01_Logos/Horizontal Lockup/Exports/VINASIG Primary Horizontal Lockup - Primary Color.svg>)                                                                       | Color symbol with a Core Graphite wordmark for light surfaces.                                                               |
| Dark surface          | [Reversed horizontal lockup SVG](<01_Logos/Horizontal Lockup/Exports/VINASIG Primary Horizontal Lockup - Reversed.svg>)                                                                           | Color symbol with a white wordmark. Check the symbol's contrast on the actual background.                                    |
| Avatar or square tile | [Contained mark PNG, 1080 px](<01_Logos/Contained Mark/Exports/VINASIG Contained Brand Mark - 40x - 1080x1080.png>)                                                                               | Square mark with an opaque white background and built-in padding.                                                            |
| Small contained PNG   | [54 px](assets/contained-mark-54.png), [108 px](assets/contained-mark-108.png)                                                                                                                    | Copies with corrected dimension names; the archival source bytes remain unchanged.                                           |
| Browser favicon       | [16 px](<01_Logos/Favicon/Exports/VINASIG Favicon - 16x16.png>), [32 px](<01_Logos/Favicon/Exports/VINASIG Favicon - 32x32.png>), [48 px](<01_Logos/Favicon/Exports/VINASIG Favicon - 48x48.png>) | Existing PNG exports. The 16 px image is opaque; 32 and 48 px include an alpha channel.                                      |
| Typography            | [Space Grotesk variable TTF](<02_Typography/Space Grotesk/fonts/variable/SpaceGrotesk-VariableFont_wght.ttf>)                                                                                     | Weight axis 300 through 700. Five static weights are also included. Retain [OFL.txt](<02_Typography/Space Grotesk/OFL.txt>). |

See [asset selection and integration](docs/assets.md) for monochrome variants, dimensions, colors and typography. [asset-catalog.json](asset-catalog.json) inventories all 52 asset files with their actual metadata and SHA-256 digests. It includes 48 original files, two corrected filename copies and the current palette JSON and SVG.

## Color palette

![VINASIG base colors and deep tones](assets/palette.svg)

The [current color guide](docs/colors.md) defines the shared VINASIG palette with five preserved identity anchors, supporting accents, neutrals and deep tones. There are 16 base colors, 30 deep tones and 45 distinct Hex values. Web Design System adopts the same names, Hex values and CSS tokens from a pinned copy of this data.

Use [palette.json](assets/palette.json) for exact values and source decisions, or the [Hex and RGB reference](docs/palette-reference.md) for copyable tables. A base/deep pair is not automatically an accessible text pair. The guide records measured contrast and the two retained RGB/Hex corrections.

## Rights and notices

The [asset rights notice](ASSET_RIGHTS.md) and [VINASIG Brand Usage Policy](BRAND_POLICY.md) apply to the logo exports and editable sources. They permit specified truthful references without opening the identity artwork under a software license. Space Grotesk retains its original SIL Open Font License 1.1. Local tooling uses GPL-3.0-or-later and authored documentation uses CC-BY-SA-4.0. This repository does not publish an npm package.

## Repository map

| Path                                                         | Purpose                                                                                   |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| [01_Logos](01_Logos)                                         | Original exports, editable sources and historical source canvases.                        |
| [02_Typography/Space Grotesk](<02_Typography/Space Grotesk>) | Original variable and static TTF fonts with their font notice.                            |
| [assets](assets)                                             | Two corrected contained-mark copies and the current palette source and SVG.               |
| [99_Evidence](99_Evidence)                                   | Original creation record, inventory, checksum baseline and the documented story revision. |
| [VINASIG_Logo_Story.md](VINASIG_Logo_Story.md)               | Preserved design rationale and identity palette.                                          |
| [AGENTS.md](AGENTS.md)                                       | Asset preservation rules and the pinned VINASIG SI agent standards entrypoint.            |
| [docs/standards.md](docs/standards.md)                       | Snapshot provenance and the consumer adoption contract.                                   |
| [scripts](scripts), [tests](tests)                           | Asset and standards integrity gates and their regression checks.                          |

## Verify the archive

Use Node 24.23.0 and npm 12.2.3, pinned in `.node-version` and `package.json`. Development dependencies only support repository checks; asset consumers do not need Node or npm.

```sh
npx --yes npm@12.2.3 ci --ignore-scripts
npx --yes npm@12.2.3 run check
npx --yes npm@12.2.3 test
```

If npm 12.2.3 is the active executable, `npm ci --ignore-scripts` is the equivalent installation command. The [toolchain record](docs/toolchain.md) explains the verified versions and TypeScript compatibility constraint.

The asset gate verifies every current asset, the complete original asset set, actual PNG/SVG/font metadata, the unchanged historical evidence and both corrected copies. Reports are written to ignored `output/checks/`. The PowerShell entrypoint also runs this gate:

```powershell
./99_Evidence/GENERATE_SHA256.ps1
```

This writes `output/checks/SHA256SUMS-current.txt`; it never rewrites the historical checksum list or scans `.git`. [CI](https://github.com/VINASIG/vinasig-brand-assets/actions/workflows/check.yml) runs strict type checking, lint, formatting, integrity checks and regression tests on Linux and Windows.

## Build and publish the website

The website is pre-rendered from `assets/palette.json`. It has no framework, runtime package, analytics or external font service. The shared header, footer and preference runtime come from a pinned Web Design System revision. The default entrypoint follows browser language and system appearance. Explicit language and appearance choices synchronize with other HTTPS VINASIG subdomains through finite shared preference cookies. Origin-local storage is a fallback when cookies are unavailable. An external language change preserves ongoing work and applies on the next load.

```sh
npm run build
npm run preview
```

Preview at `http://127.0.0.1:4178/vinasig-brand-assets/`. `npm run check` also builds and validates all four localized palette/license pages. To run browser regressions after installing the pinned development packages:

```sh
npx playwright install chromium firefox webkit
npm run test:web
```

[GitHub Actions](https://github.com/VINASIG/vinasig-brand-assets/actions/workflows/check.yml) publishes the Ubuntu build only after both Ubuntu and Windows checks pass. Pull requests cannot publish. The deployed `build-record.json` gives the source revision and artifact checksums. Original palette, logo, font and notice bytes are checked independently from web layout. See [deployment, scope and validation](docs/website.md).

## Archive history

The existing `v1.0` tag and [release](https://github.com/VINASIG/vinasig-brand-assets/releases/tag/v1.0) preserve the initial private archive. Their history remains intact. The initial checksum baseline has 49 entries: 48 asset and font files plus the original story. The story's subsequent SI terminology change is recorded in [the revision note](99_Evidence/TERMINOLOGY_UPDATE_2026-10-02.md). Current checks validate that recorded revision without replacing the initial baseline.

These records document the archive and its integrity. They do not establish an independent determination of authorship or formal registration. See [the public preparation audit](docs/audits/publication-2026-10-03.md) and [changelog](CHANGELOG.md).

## Related VINASIG repositories

- [Agent Standards](https://github.com/VINASIG/agent-standards) provides reusable SI agent policies and workflows.
- [Web Design System](https://github.com/VINASIG/web-design-system) owns web interface guidance, including Space Grotesk, Lucide interface icons and Simple Icons for third-party brand icons.
- [Favicon Forge](https://github.com/VINASIG/favicon-forge) creates favicon packages for authorized assets.

See [contributing](CONTRIBUTING.md) for archive changes and [security reporting](SECURITY.md) for sensitive findings.

## License scopes

VINASIG-authored software uses **GPL-3.0-or-later**. Authored documentation uses **CC-BY-SA-4.0**. Commercial use is allowed under those standard licenses. Fonts and third-party components retain their original terms. Official VINASIG identity assets follow the separate brand policy.

Read [LICENSE](LICENSE), [LICENSES.md](LICENSES.md), [VINASIG Brand Usage Policy](BRAND_POLICY.md) and [the licensing review](docs/audits/licensing-2026-10-04.md) for exact scopes, rationale and remaining review.

## Shared appearance

The interface uses the approved [VINASIG neutral theme](docs/THEME.md). Identity artwork and archived palette colors remain unchanged.
