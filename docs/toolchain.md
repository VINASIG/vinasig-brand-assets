# Toolchain selection

Official registry and release metadata were verified on 7 December 2026. The archive's development tooling remains pinned to Node 24 LTS and exact npm dependency versions. Published assets do not require Node or npm.

| Tool                        | Latest stable verified                    | Selected | Reason                                                                                                              |
| --------------------------- | ----------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------- |
| Node.js                     | 24.23.0 LTS in the supported Node 24 line | 24.23.0  | Latest patch release in the repository's supported runtime major.                                                   |
| npm                         | 12.2.3                                    | 12.2.3   | Latest stable and compatible with Node 24.23.0.                                                                     |
| TypeScript                  | 7.0.2                                     | 6.0.3    | `typescript-eslint` 8.74.0 supports TypeScript `<6.1.0`; TypeScript 7 is excluded until the peer range supports it. |
| `typescript-eslint`         | 8.74.0                                    | 8.74.0   | Latest stable release with the repository's strict typed-lint setup.                                                |
| ESLint                      | 10.16.0                                   | 10.16.0  | Latest stable release in the supported ESLint 10 line.                                                              |
| `@eslint/js`                | 10.0.1                                    | 10.0.1   | Latest stable release compatible with ESLint 10.                                                                    |
| `@types/node`               | 26.6.11 overall; 24.19.4 for Node 24      | 24.19.4  | Type declarations follow the pinned Node 24 runtime.                                                                |
| `@axe-core/playwright`      | 4.14.1                                    | 4.14.1   | Latest stable release.                                                                                              |
| `@playwright/test`          | 1.65.2                                    | 1.65.2   | Latest stable release.                                                                                              |
| `html-validate`             | 11.27.0                                   | 11.27.0  | Latest stable release in the supported major.                                                                       |
| Prettier                    | 3.10.2                                    | 3.10.2   | Latest stable release.                                                                                              |
| Stylelint                   | 18.2.0                                    | 18.2.0   | Latest stable release, compatible with Node 24.23.0.                                                                |
| `stylelint-config-standard` | 41.1.0                                    | 41.1.0   | Latest stable release; its peer range requires Stylelint 18.                                                        |

The updated direct packages retain their declared licenses: `@axe-core/playwright` uses MPL-2.0, `@playwright/test` uses Apache-2.0, and the other updated direct packages use MIT. These are development tools and are not bundled into the published site. `LICENSES.md` continues to preserve the scope and notices for installed dependencies.

Direct npm dependencies are pinned exactly and resolved through `package-lock.json`. Selection uses the npm registry's stable `latest` version, except where runtime or peer compatibility requires the latest compatible version. TypeScript 7.0.2 and `@types/node` 26.6.11 remain excluded for the documented compatibility reasons. The native `npm audit` reported zero known vulnerabilities for the updated lockfile on 7 December 2026.

Sources include the [Node.js release index](https://nodejs.org/dist/index.json), [Node.js release policy](https://nodejs.org/en/about/previous-releases), npm registry metadata for each package, and the `typescript-eslint` and `stylelint-config-standard` peer dependency declarations.

## GitHub Actions

Workflow references use full commit digests for the latest stable releases verified in the official action repositories on 7 December 2026.

| Action                                                                                                | Release | Commit                                     |
| ----------------------------------------------------------------------------------------------------- | ------- | ------------------------------------------ |
| [actions/checkout](https://github.com/actions/checkout/releases/tag/v7.0.1)                           | 7.0.1   | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| [actions/setup-node](https://github.com/actions/setup-node/releases/tag/v7.2.0)                       | 7.2.0   | `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce` |
| [actions/upload-artifact](https://github.com/actions/upload-artifact/releases/tag/v7.0.2)             | 7.0.2   | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` |
| [actions/configure-pages](https://github.com/actions/configure-pages/releases/tag/v6.0.0)             | 6.0.0   | `45bfe0192ca1faeb007ade9deae92b16b8254a0d` |
| [actions/upload-pages-artifact](https://github.com/actions/upload-pages-artifact/releases/tag/v5.0.0) | 5.0.0   | `fc324d3547104276b827a68afc52ff2a11cc49c9` |
| [actions/deploy-pages](https://github.com/actions/deploy-pages/releases/tag/v5.0.1)                   | 5.0.1   | `368f82528645a54fb793d4d04e342629a3f51346` |

Dependabot checks npm and GitHub Actions at 09:00 in `Asia/Ho_Chi_Minh` on the first day of January, April, July, and October. GitHub.com does not support the `quarterly` interval value, so the equivalent cron schedule is used. Updates are grouped into patch/minor and major proposals, with a limit of two open version-update PRs per ecosystem. Security updates are not grouped or delayed by this schedule. There is no automatic merge policy.
