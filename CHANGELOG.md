# Change Log

All notable changes to the "vscode-wago-cc100" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [Unreleased]

## [0.2.14] - 2026-12-07

### Fixed

- CVE-2026-137198: cross-spawn: Argument injection on Windows via backslashes before a double quote
- CVE-2026-110816: qs : qs.stringify with arrayFormat 'comma' throws an uncaught TypeError on array elements carrying a non-callable own toString (DoS)
- CVE-2026-140235: node-tar parses PAX extended headers by newline-splitting instead of length-delimiting, causing record dropping and forged-field injection
- CVE-2026-140237: node-tar: ReadEntry pending PAX size reapplication permits metadata-body file smuggling
- CVE-2026-140241: node-tar crashes the process with an uncaught exception on a 4-byte zstd magic header when the Node runtime lacks native zstd
- CVE-2026-140242: node-tar: Non-finite PAX size (Infinity) bypasses validation, causing extraction entry loss and an uncaught exception when re-packing
- CVE-2026-140245: node-tar: Symlink linkpath containment bypass via entry paths ending in '/.'
- CVE-2026-140248: node-tar: Nested symlink target can escape node-tar extraction root
- CVE-2026-140249: node-tar: Symlink target escapes the extraction directory through an in-archive symlink chain
- CVE-2026-140250: node-tar: Symlink containment bypass via chained symlinks lets tar.x() create links that resolve outside the extraction directory (regression since 7.5.5)
- CVE-2026-140251: node-tar async extraction deadlocks permanently when an entry's linkpath is a hierarchical relative of its own path
- CVE-2026-140252: node-tar UnpackSync never completes sync-stream extraction after any failing entry (PEND/UNPEND imbalance)

### Changed

- Run npx npm-check-updates -u
- Change `vscode` dependency to "^1.110.0"
- Change `@types/vscode` dependency to "^1.110.0"

## [0.2.13] - 2026-11-03

### Fixed

- CVE-2026-109461: MSAL Node authorization code flow may disclose parameters to an attacker-controlled endpoint

### Changed

- Use the version tag as the GitHub release name without a "Release" prefix

## [0.2.12] - 2026-10-27

### Fixed

- CVE-2026-102422: shell-quote: `quote()` command injection via a line terminator in a token after a `{ comment }` token
- CVE-2026-93749: source-map-js allows event-loop denial of service through indexed source-map section offsets
- CVE-2026-113657: ApostropheCMS sanitize-html: SMIL animation namespace-prefix bypass allows javascript: URI injection (XSS)
- CVE-2026-113654: ApostropheCMS sanitize-html: nonTextTags discard region ends early on an implied close, letting <noscript> content render
- CVE-2026-113661: ApostropheCMS: Incomplete CVE-2026-53606: `meta http-equiv=refresh` `content` still ships `javascript:` / `data:` URLs

## [0.2.11] - 2026-09-15

### Fixed

- CVE-2026-84375: js-yaml: maxTotalMergeKeys does not limit CPU use for empty merge sources
- CVE-2026-76172: fast-uri vulnerable to host confusion via percent-encoded scheme normalization
- CVE-2026-75931: fast-uri vulnerable to host confusion via skipped IDN canonicalization on scheme-relative references
- CVE-2026-75975: fast-uri vulnerable to server-side request forgery via malformed IPv6 normalization
- CVE-2026-75899: fast-uri vulnerable to server-side request forgery via repeated hostname percent-decoding
- CVE-2026-84371: ApostropheCMS: Stored XSS via SVG SMIL URI-list scheme-policy bypass
- Removed dev dependency "@types/yaml"
- Update npm packages

## [0.2.10] - 2026-08-10

### Fixed

- CVE-2026-59873 node-tar: Decompression/parse DoS via unlimited input
- CVE-2026-59874 node-tar: Negative tar entry size causes infinite loop in archive replace
- CVE-2026-59871 node-tar: Process crash via PAX numeric path type confusion
- CVE-2026-59875 node-tar: Uncaught Exception DoS via NUL byte in PAX path/linkpath records
- No CVE node-tar: Uncontrolled recursion in mapHas/filesFilter allows uncatchable stack-overflow DoS via crafted long-path tar with member selection
- CVE-2026-13311 shell-quote: Quadratic-complexity Denial of Service in `parse()` (CWE-407)
- CVE-2026-13149 brace-expansion: DoS via exponential-time expansion of consecutive non-expanding {} groups
- CVE-2026-59869 js-yaml: YAML merge-key chains can force quadratic CPU consumption
- CVE-2026-13676 fast-uri vulnerable to host confusion via failed IDN canonicalization
- CVE-2026-18446 fast-uri vulnerable to host confusion via backslash authority introducer
- CVE-2026-16221 fast-uri vulnerable to host confusion via literal backslash authority delimiter
- CVE-2026-59887 linkify-it: Quadratic-complexity DoS via the `mailto:` validator scan-loop on attacker text
- CVE-2026-13697 undici vulnerable to cross-user information disclosure and parse-time crash via degenerate private cache directives
- CVE-2026-14643 undici vulnerable to cross-user information disclosure via whitespace around equals in Cache-Control directives
- CVE-2026-16728 undici vulnerable to downstream response desynchronization via retry interceptor
- CVE-2026-16729 undici vulnerable to cookie attribute injection via unsanitized domain and unparsed setCookie fields
- CVE-2026-15157 undici vulnerable to CRLF Injection via blob-like body 'type' property
- No CVE PostCSS: Path Traversal in Previous Source Map Auto-Loading (sourceMappingURL) leads to Arbitrary .map File Disclosure
- Update npm packages

## [0.2.9] - 2026-06-16

### Fixed

- Security Issue: esbuild allows arbitrary file read when running the development server on Windows
- CVE-2026-49982 tmp: Type-confusion bypass of _assertPath allows path traversal via non-string prefix/postfix/template
- Update verify-marketplace-pat.yml workflow to correct wrong parameter for `vsce verify-pat` command

## [0.2.8] - 2026-05-27

### Fixed

- CVE-2026-44705 tmp has Path Traversal via unsanitized prefix/postfix that enables directory escape

## [0.2.7] - 2026-05-27

### Changed

- Update npm packages
- Fix workflow chain: use `workflow_call` to invoke Build VSIX from Create GitHub Release (events created by `GITHUB_TOKEN` do not trigger other workflows)

### Fixed

- CVE-2026-44990 Apostrophe has default XSS via `xmp` raw-text passthrough in `sanitize-html`
- CVE-2026-8723 qs has a remotely triggerable DoS: qs.stringify crashes with TypeError on null/undefined entries in comma-format arrays when encodeValuesOnly is set

## [0.2.6] - 2026-05-13

### Changed

- Add workflow to create release on PR merge to main

### Fixed

- uuid: Missing buffer bounds check in v3/v5/v6 when buf is provided
- Fix missing ssh2 transitive dependencies (asn1, safer-buffer, bcrypt-pbkdf, tweetnacl) in `.vscodeignore`
- CVE-2026-6321 fast-uri vulnerable to path traversal via percent-encoded dot segments
- CVE-2026-6322 fast-uri vulnerable to host confusion via percent-encoded authority delimiters

## [0.2.5] - 2026-04-17

### Changed

- Force Node 24 for workflows
- Deployment setting in workflow files updated
- Update packages

### Fixed

- CVE-2026-40186 sanitize-html allowedTags Bypass via Entity-Decoded Text in nonTextTags Elements
- CVE-2026-4800 lodash vulnerable to Code Injection via `_.template` imports key names
- CVE-2026-2950 lodash vulnerable to Prototype Pollution via array path bypass in `_.unset` and `_.omit`

## [0.2.4] - 2026-03-27

### Added

- Update npm packages
- Add Github action workflow which creates a release branch
- Add Github action workflow which takes the VSIX from a release and publishes it to the marketplace using the VSCE_PAT secret for authentication
- Add Github action workflow which can be manually triggered to verify that the VSCE_PAT is working
- Add [documentation](.github/workflows/README.md) for all workflows in the `.github/workflows` folder

### Changed

- Update workflow `release.yml` to use node.js version 24 for building the vsix package, as version 20 is going to be deprecated soon
- Renamed workflow `release.yml` to `build-vsix.yml` to better reflect its purpose
- Add manual triggering to workflow on release, tag, branch or any commit
- Manually triggered `build-vsix.yml` workflow runs do attach the resulting VSIX as artifact with commit hash in the name for better traceability

### Fixed

- CVE-2026-33532 yaml is vulnerable to Stack Overflow via deeply nested YAML collections
- Add `ssh2` as external dependency in `esbuild.js` to avoid build issues related to the `ssh2` package when using esbuild for bundling

## [0.2.3] - 2026-03-16

### Added

- Add esbuild bundler for optimized extension packaging

### Fixed

- Update NPM packages
- Update node.js to version 20 in release.yml workflow for Github Actions to fix build issue
- CVE-2026-1528 Undici: Malicious WebSocket 64-bit length overflows parser and crashes the client
- CVE-2026-1525 Undici has an HTTP Request/Response Smuggling issue
- CVE-2026-1527 Undici has CRLF Injection in undici via `upgrade` option

### Removed

- Update .vscodeignore: devDocs, .github and .prettierignore

## [0.2.2] - 2026-03-10

### Added

- Add `release.yml` workflow for Github Actions to automatically build the vsix and attach the file to the release when a new release is created on Github
- Add 751-9401  for supported WAGO CC100 devices

### Fixed

- Updated NPM packages
- CVE-2026-29786 tar has Hardlink Path Traversal via Drive-Relative Linkpath

### Removed

- The workflow file for vsix distributionn to the marketplace failed. Deactivated for now

## [0.2.1] - 2026-03-04

### Fixed

- Updated NPM packages
- CVE-2026-27903 minimatch has ReDoS: matchOne() combinatorial backtracking via multiple non-adjacent GLOBSTAR segments
- CVE-2026-26960 Arbitrary File Read/Write via Hardlink Target Escape Through Symlink Chain in node-tar Extraction
- CVE-2026-2391 qs's arrayLimit bypass in comma parsing allows denial of service

## [0.2.0] - 2026-02-05

### Added

- Controller management view in the Activity Bar (add/configure/rename/reset/remove controllers)
- Project workflows: **Create Project**, **Init Project**, **Open Project** (including project version detection and updated templates)
- **Upload All** command for multi-controller uploads
- Remote debugging integration ("Remote cc100 debugger") and controller selection for debugging
- Developer documentation under `res/devDocs` (architecture/sequence diagrams)
- Prettier configuration and npm scripts (`format`, `build`)

### Changed

- Major internal refactor: new extension core modules (manager/factories/shared types/constants) and a new connection management implementation
- More VS Code-native integration (Activity Bar view, commands, welcome views, and context menus)
- Updated dependencies (removed unused packages, added `tar` and `yaml`, updated `ssh2`)
- Updated project template layout (introduced `wago.yaml` and controller templates; removed legacy template libs)
- Updated/renamed media assets for better cross-platform path/case consistency; updated extension icon

### Fixed

- "Create Project" error when the target folder already exists
- SSH key generation and remote folder creation issues
- Upload robustness: preserve directory structure, ensure target directories exist, improved cleanup/reset behavior, and more reliable Docker image handling
- Upload behavior: ensure the uploaded Python application starts correctly; improved multi-upload behavior
- Network/address handling improvements (allow DNS hostnames; fix IP switching issues; improved gateway/netmask validation)
- IO-Check issues (analog write) and minor label typo (digital input)

### Removed

- Legacy menu/settings/homepage webview assets and other unused media/resources
- Bundled legacy Python 3.7.6 `.ipk` file from the repository

## [0.1.11] - 2026-01-30

### Fixed

- CVE-2025-13465 Lodash has Prototype Pollution Vulnerability in `_.unset` and `_.omit` functions
- Updated NPM packages
- Update download URL for CC100IO.py to Tag V1.1

## [0.1.10] - 2026-01-12

### Fixed

- CVE-2025-15284 qs's arrayLimit bypass in its bracket notation allows DoS via memory exhaustion
- Updated NPM packages
- Corrected markdown issues in README

## [0.1.9] - 2025-12-05

### Fixed

- CVE-2025-65945 auth0/node-jws Improperly Verifies HMAC Signature
- Updated NPM packages

## [0.1.8] - 2025-11-19

### Fixed

- CVE-2025-64756 glob CLI: Command injection via -c/--cmd executes matches with shell:true

## [0.1.7] - 2025-11-18

### Fixed

- CVE-2025-54798 tmp allows arbitrary temporary file / directory write via symbolic link `dir` parameter (closes #7)
- CVE-2025-59343 tar-fs has a symlink validation bypass if destination directory is predictable with a specific tarball (closes #8)
- CVE-2025-64718 js-yaml has prototype pollution in merge (<<) (closes #10)

## [0.1.6] - 2025-07-29

### Fixed

- CVE-2025-7783 Critical severity

## [0.1.5] - 2025-06-03

### Fixed
  
- CVE-2025-47279 undici Denial of Service attack via bad certificate data
- CVE-2025-48387 tar-fs can extract outside the specified dir with a specific tarball

## [0.1.4] - 2025-01-21

### Fixed

- CVE-2024-55565 issue with nanoid < 3.3.8
  Did `npm update --save sanitize-html`, since sanitize-html brought in the dependency

## [0.1.3] - 2024-12-11

### Fixed

- use `ssh2.utils.generateKeyPair()` instead of local ssh client (closes #10)
- Use external browser for help (closes #3)
- WAGO W Logo changed to a square 256x256 image (closes #8)

## [0.1.2] - 2024-11-29

### Added

- Added script for continuous integration and deployment to VS Code Marketplace
  (Tests still missing)

### Fixed

- Issue #3: Broken link. Changed from old documentation to current README

## [0.1.1] - 2024-11-08

### Fixed

- Issue #1: renamed `CC100 programming interface` to `WAGO CC100`
- Issue #2: links repaired

## [0.1.0] - 2024-11-08

- Initial release
