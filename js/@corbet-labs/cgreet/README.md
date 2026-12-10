# cgreet

<!-- ccid:security:begin (rendered by ccid render; do not edit by hand) -->
**Security and dependencies:** watched by Renovate (with OSV vulnerability alerts); an update is merged only when its tests pass. See the [security policy](SECURITY.md).
<!-- ccid:security:end -->

> **Superseded by [`cnice`](https://git.corbet.ch/corbet-libre/cnice).**
> New development continues as `cnice.greet` (same API, same vectors);
> this crate stays frozen at 0.3.1 and published grants are unchanged.

**German salutations with the right titles and punctuation.**

[![crates.io](https://img.shields.io/crates/v/cgreet.svg)](https://crates.io/crates/cgreet) [![npm](https://img.shields.io/npm/v/@corbet-labs/cgreet.svg)](https://www.npmjs.com/package/@corbet-labs/cgreet) [![PyPI](https://img.shields.io/pypi/v/cgreet.svg)](https://pypi.org/project/cgreet/) [![Rust API](https://docs.rs/cgreet/badge.svg)](https://docs.rs/cgreet)

Turn an explicitly supplied honorific, academic titles, and surname into a formal salutation for Switzerland, Liechtenstein, Germany, or Austria. Deterministic rules, no model and no network calls.

```js
import { deSalutation } from '@corbet-labs/cgreet';

deSalutation('Frau Dr. Müller', 'ch');
// Sehr geehrte Frau Dr. Müller
```

## Install

| Environment | Command |
| --- | --- |
| Rust / Cargo | `cargo add cgreet` |
| Python / pip | `python -m pip install cgreet` |
| Python / uv | `uv add cgreet` |
| Node.js / npm | `npm install @corbet-labs/cgreet` |
| pnpm | `pnpm add @corbet-labs/cgreet` |
| Yarn | `yarn add @corbet-labs/cgreet` |
| Bun | `bun add @corbet-labs/cgreet` |
| Deno | `deno add npm:@corbet-labs/cgreet` |
| Typst | `#import "@preview/cgreet:0.2.1": *` |

The 0.3.1 JavaScript distribution includes compiled ESM, CommonJS,
TypeScript declarations, and a standalone browser module. Node.js 20+ is
supported; no TypeScript loader is required.

```js
// CommonJS
const { deSalutation } = require('@corbet-labs/cgreet');
```

```html
<script type="module">
  import { deSalutation } from 'https://cdn.jsdelivr.net/npm/@corbet-labs/cgreet@0.3.1/dist/browser.js';
  console.log(deSalutation('Frau Dr. Müller', 'ch'));
</script>
```

Python 3.10+ packages are available on [PyPI](https://pypi.org/project/cgreet/).
See the [installation guide](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/docs/installation.md)
for CLI commands and other distribution options.
JSR installation is documented there too. The Typst interface is available on
[Typst Universe](https://typst.app/universe/package/cgreet).

## Rust

```rust
use cgreet::{de_salutation, Region};

assert_eq!(de_salutation("Frau Dr. Müller", Region::Ch), "Sehr geehrte Frau Dr. Müller");
```

## Python

```python
from cgreet import de_salutation

assert de_salutation("Frau Dr. Müller", "ch") == 'Sehr geehrte Frau Dr. Müller'
```

## API

| Function | Purpose |
| --- | --- |
| `deSalutation` / `de_salutation` | Complete German salutation |
| `salutationHonorific`, `salutationTitles`, `salutationSurname` | Parse explicitly supplied recipient details |
| `parseRegion` / `parse_region` | Accept `ch`, `li`, `de`, or `at` |
| `recipientSalutationWarning`, `deHonorificWarning` | Report incomplete input |

Region codes are lowercase. German and Austrian salutations end with a comma; Swiss and Liechtenstein salutations do not. A recognized Professor title takes precedence over Dr. Missing honorifics or surnames produce the generic greeting. The library does not infer a person’s gender from their name.

## Correspondence family

| Library | Responsibility |
| --- | --- |
| [cletter](https://git.corbet.ch/corbet-libre/cletter) | Compose the correspondence helpers |
| [cnice](https://git.corbet.ch/corbet-libre/cnice) | Formulaic salutations and valedictions for every covered locale (`cnice.greet` + `cnice.farewell`) |
| [cgreet](https://git.corbet.ch/corbet-libre/cgreet) | German salutations and titles. Superseded by cnice; new development continues as `cnice.greet` |
| [cfarewell](https://git.corbet.ch/corbet-libre/cfarewell) | Locale-specific closings. Superseded by cnice; new development continues as `cnice.farewell` |
| [cdate](https://git.corbet.ch/corbet-libre/cdate) | Calendar-date formatting |
| [cink](https://git.corbet.ch/corbet-libre/cink) | Handwritten signature images |
| [cgrade](https://git.corbet.ch/corbet-libre/cgrade) | School grades and the Bavarian formula |
| [cnumber](https://git.corbet.ch/corbet-libre/cnumber) | Number and money formatting |
| [cbcp](https://git.corbet.ch/corbet-libre/cbcp) | BCP 47 locale IDs and vendor code mapping |


## Development

Behavior is defined by [the locale tables](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/tables)
and [shared conformance vectors](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/tests/vectors).
Rust, JavaScript, and Python run the same vectors. Selected CI checks exercise
installed JavaScript tarballs, Python wheels and command-line entrypoints, and
Typst packages. Release validation records the actual runtime and platform;
Linux results do not establish native Windows or macOS coverage.
All five Rust crates forbid unsafe code in their own source.

See [the release guide](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/docs/releasing.md)
for generation, verification, and publication commands.

## License

Copyright 2026 Julian Y. Richard Corbet. The 0.3.1 release line is licensed
under [LGPL-3.0-only](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/LICENSES/LGPL-3.0-only.txt)
[WITH LGPL-3.0-linking-exception](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/LICENSES/LGPL-3.0-linking-exception.txt),
with the incorporated [GPL version 3](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/LICENSES/GPL-3.0-only.txt).
Combined works may link statically or dynamically without relinking duties;
library modifications stay LGPL. Applications can use a different license
subject to the LGPL's conditions.
Versions 0.2.0 and 0.2.1 retain MIT OR Apache-2.0. The installation examples above refer to
available releases; 0.3.1 is published to registries.

See the [licensing notes](https://git.corbet.ch/corbet-libre/cgreet/src/branch/main/LICENSE.md) for distribution conditions and retained notices.
Contributions are accepted under the [Contributor License Agreement](CLA.md).
