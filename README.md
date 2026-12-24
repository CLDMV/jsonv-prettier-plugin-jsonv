# @cldmv/prettier-plugin-jsonv

[![npm version]][npm_version_url] [![npm downloads]][npm_downloads_url] [![GitHub downloads]][github_downloads_url] [![Last commit]][last_commit_url] [![npm last update]][npm_last_update_url]

[![Contributors]][contributors_url] [![Sponsor shinrai]][sponsor_url]

A Prettier plugin for formatting [JSONV](https://github.com/CLDMV/jsonv) files.

## ✨ What's New

### Latest: v1.2.7 (December 2026)

- **Test runner bump, no runtime change** — `@cldmv/vitest-runner` moves to 2.2.4, which loads `flatted` from its own dependencies and passes a `--config` through to the coverage merge ([#130](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/130), [#132](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/132), [#134](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/134), [#136](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/136), [#138](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/138), [#139](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/139), [#141](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/pull/141)). `@cldmv/fix-headers` 2.9.0 and `@cldmv/configs` 1.8.1 come along too. Dev dependencies only; no runtime code changed.
- [View full v1.2.7 Changelog](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/master/docs/changelog/v1/v1.2.7.md)

### Recent Releases

- **v1.2.6** (December 2026) — `@cldmv/fix-headers` 2.6.4, `@cldmv/configs` 1.7.0 and `@cldmv/vitest-runner` 2.1.0, plus the `mark-implemented-dev` workflow; no runtime change ([Changelog](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/master/docs/changelog/v1/v1.2.6.md))
- **v1.2.5** (December 2026) — `require()` keeps `.default` and `.plugin`; formatting is unchanged ([Changelog](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/master/docs/changelog/v1/v1.2.5.md))
- **v1.2.4** (November 2026) — CI configuration only: `dependabot.yml` takes the CLDMV/.github v4.47.0 groups; the published package is the same as v1.2.3 ([Changelog](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/master/docs/changelog/v1/v1.2.4.md))
- **v1.2.3** (November 2026) — the CommonJS entry is the generic CLDMV shim, with `require()` unchanged; the suite also runs against `dist/`; CI cancels superseded runs; dev toolchain on `@cldmv/vitest-runner` 1.11.3 ([Changelog](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/master/docs/changelog/v1/v1.2.3.md))

📚 **For complete version history, see [docs/changelog/](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/tree/master/docs/changelog/) and the [GitHub Releases](https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/releases).**

## Features

- Formats `.jsonv` files using the @cldmv/jsonv parser
- Supports all ES2015-2025 features (JSON5, binary/octal literals, BigInt, numeric separators, etc.)
- Configurable year-based feature detection
- Proper handling of comments and whitespace
- Integrates with Prettier's configuration system

## Installation

```bash
npm install --save-dev @cldmv/prettier-plugin-jsonv prettier @cldmv/jsonv
```

## Usage

The plugin needs Node.js 18.0.0 or later and Prettier 3. It ships an ES module entry and a CommonJS entry, so it loads from either kind of Prettier config; `require()` needs Node.js ^20.19.0 or >=22.13.0.

Developing this package needs Node.js 22.22.0 or later (`devEngines`).

### Using `.prettierrc.mjs` or `prettier.config.mjs`:

```javascript
import jsonv from "@cldmv/prettier-plugin-jsonv";

export default {
	plugins: [jsonv],
	overrides: [
		{
			files: "*.jsonv",
			options: {
				jsonvYear: 2025,
				strictBigInt: false
			}
		}
	]
};
```

### Using `.prettierrc.cjs` or `prettier.config.cjs`:

```javascript
module.exports = {
	plugins: [require("@cldmv/prettier-plugin-jsonv")],
	overrides: [
		{
			files: "*.jsonv",
			options: {
				jsonvYear: 2025,
				strictBigInt: false
			}
		}
	]
};
```

`require("@cldmv/prettier-plugin-jsonv")` returns the plugin object itself. In a JSON `.prettierrc`, list the plugin by name instead: `"plugins": ["@cldmv/prettier-plugin-jsonv"]`.

## Configuration Options

| Option         | Type    | Default | Description                                    |
| -------------- | ------- | ------- | ---------------------------------------------- |
| `jsonvYear`    | number  | 2025    | The year to use for JSONV features (2015-2025) |
| `strictBigInt` | boolean | false   | Whether to enforce strict BigInt parsing       |

### Trailing commas

The plugin honours Prettier's [`trailingComma`](https://prettier.io/docs/options#trailing-commas) option the way Prettier's JavaScript printer does for object and array literals:

- `"all"` (Prettier's default) and `"es5"` put a comma after the last entry of every object or array that breaks across lines. Non-empty objects and arrays are always printed one entry per line, so only empty ones (`{ }`, `[]`) are printed on a single line, and they never get a comma.
- `"none"` never adds one.

Trailing commas already in the source are not kept as written: the option normalizes them, adding or removing the comma after the last entry. Every jsonv year (2011-2025) allows trailing commas, so the comma never makes a document invalid, and it never changes the parsed value. Comments next to the last entry stay in place: `a: 1, // note` keeps the comment after the comma, `a: 1 /* note */,` keeps it before.

## Development

The published package contains only the built `dist/` (`dist/index.mjs`, and `dist/index.cjs` for `require()`) plus the generated `types/`. In a checkout, the `prettier-plugin-jsonv-dev` export condition points the package at `src/` instead:

| Run                                                       | Loads                                        |
| --------------------------------------------------------- | -------------------------------------------- |
| `node app.mjs`                                            | `dist/index.mjs` (run `npm run build` first) |
| `node --conditions=prettier-plugin-jsonv-dev app.mjs`     | `src/index.mjs`                              |
| `require()` with `--conditions=prettier-plugin-jsonv-dev` | `src/index.cjs`, which loads `src/index.mjs` |

Set it once per shell with `export NODE_OPTIONS=--conditions=prettier-plugin-jsonv-dev`. `npm test` runs the Vitest suite against `src/` with the condition, then builds and checks the CommonJS entry in `dist/` with `node --test`. `npm run test:dist` builds and runs the Vitest suite against `dist/` instead.

## License

[![GitHub license]][github_license_url] [![npm license]][npm_license_url]

Apache-2.0 © Shinrai / CLDMV

[npm version]: https://img.shields.io/npm/v/%40cldmv%2Fprettier-plugin-jsonv.svg?style=for-the-badge&logo=npm&logoColor=white&labelColor=CB3837
[npm_version_url]: https://www.npmjs.com/package/@cldmv/prettier-plugin-jsonv
[npm downloads]: https://img.shields.io/npm/dm/%40cldmv%2Fprettier-plugin-jsonv.svg?style=for-the-badge&logo=npm&logoColor=white&labelColor=CB3837
[npm_downloads_url]: https://www.npmjs.com/package/@cldmv/prettier-plugin-jsonv
[npm last update]: https://img.shields.io/npm/last-update/%40cldmv%2Fprettier-plugin-jsonv?style=for-the-badge&logo=npm&logoColor=white&labelColor=CB3837
[npm_last_update_url]: https://www.npmjs.com/package/@cldmv/prettier-plugin-jsonv
[npm license]: https://img.shields.io/npm/l/%40cldmv%2Fprettier-plugin-jsonv.svg?style=for-the-badge&logo=npm&logoColor=white&labelColor=CB3837
[npm_license_url]: https://www.npmjs.com/package/@cldmv/prettier-plugin-jsonv
[github downloads]: https://img.shields.io/github/downloads/CLDMV/jsonv-prettier-plugin-jsonv/total?style=for-the-badge&logo=github&logoColor=white&labelColor=181717
[github_downloads_url]: https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/releases
[last commit]: https://img.shields.io/github/last-commit/CLDMV/jsonv-prettier-plugin-jsonv?style=for-the-badge&logo=github&logoColor=white&labelColor=181717
[last_commit_url]: https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/commits
[github license]: https://img.shields.io/github/license/CLDMV/jsonv-prettier-plugin-jsonv.svg?style=for-the-badge&logo=github&logoColor=white&labelColor=181717
[github_license_url]: https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/blob/HEAD/LICENSE
[contributors]: https://img.shields.io/github/contributors/CLDMV/jsonv-prettier-plugin-jsonv.svg?style=for-the-badge&logo=github&logoColor=white&labelColor=181717
[contributors_url]: https://github.com/CLDMV/jsonv-prettier-plugin-jsonv/graphs/contributors
[sponsor shinrai]: https://img.shields.io/github/sponsors/shinrai?style=for-the-badge&logo=githubsponsors&logoColor=white&labelColor=EA4AAA&label=Sponsor
[sponsor_url]: https://github.com/sponsors/shinrai
