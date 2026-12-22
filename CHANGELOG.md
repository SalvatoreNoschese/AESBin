# Changelog

All notable changes to AESBin are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.5] - 2026-12-22

### Changed

- On share, privacy and "not found" pages the logo opens the help page instead of the owner's login. The help page's title and the page of a broken share link no longer lead there either.
- Updated the ALTCHA widget to 3.9.1.
- The page content is slightly wider: 960px on the dashboard, the share and privacy pages and the help page.

### Fixed

- Share links opened from a sandboxed page, such as WordPress Playground, were blocked by the browser (`NS_ERROR_DOM_COOP_FAILED`). Share, privacy, help and "not found" pages no longer send `Cross-Origin-Opener-Policy: same-origin`; login and dashboard still do.

## [1.0.4] - 2026-12-16

### Added

- The activity log says why access to a share link failed: wrong key or wrong password.

### Changed

- Updated the ALTCHA widget to 3.9.0 and `altcha-lib-php` to 2.5.0. The widget now needs Chrome/Edge 107+, Firefox 104+ or Safari 15.4+.
- Removed the translations of ALTCHA's image/audio code challenge, which AESBin does not use.
- The download, preview and link counts on a file's or folder's buttons show the exact number instead of "99+".

### Fixed

- On a phone, a count of three characters on those buttons broke onto several lines.

## [1.0.3] - 2026-12-05

### Changed

- Updated the ALTCHA widget to 3.8.0.

### Fixed

- The update card no longer reports the previous version as installed after an upgrade.
- Long unbroken strings in titles, descriptions and checksums now wrap instead of overflowing the file card.

## [1.0.2] - 2026-11-20

### Added

- ALTCHA verification now supports server API key validation (`VerifyServerApiKey`).
- Expanded font license details in `LICENSE.txt`.

### Changed

- Updated ALTCHA widget and `altcha-lib-php`.
- Updated `bin/fetch-vendor.sh`, `bin/make-release.sh`, and vendored library documentation.
- Reworked `bin/lint.sh` and updated the lint workflow.

### Fixed

- Fixed German (`de`) and English (`en`) flag SVGs.
- Fixed `.htaccess` rules.

## [1.0.1] - 2026-11-08

### Added

- The interface is set in Ubuntu Sans and Ubuntu Sans Mono (1.006,
  OFL-1.1), self-hosted in `public/assets/fonts/`, with Ubuntu Sans
  preloaded on every page. Characters outside the fonts' Latin subset fall
  back to the system font. Both are listed in About → Credits.

### Changed

- pdf.js 6.4.299 → 6.5.438.
- CSP: `font-src 'self'`. `public/.htaccess` serves `.woff2`.
- CI: PHPStan 2.3.5, stylelint 18.0.0.

## [1.0.0] - 2026-10-31

First public release.

- Single-user file manager with files, folders and descriptions, all stored
  as AES-256-GCM ciphertext: per-file keys wrapped by a master key, filenames
  and MIME types included.
- Keys derived from the master password with Argon2id; TOTP is mandatory; passkey login
  through WebAuthn PRF, with password + TOTP as the fallback.
- 10-word recovery phrase that can reset the password, the TOTP secret and
  itself. Recovery is off by default and is opened from the server
  (`config.php` plus a one-time code read from a file).
- Share links for files and folders, with the key in the URL fragment,
  optional password and expiry, and retargeting: the same link can point at a
  new file. Visitors are never identified: visits are counted and logged
  without their address or browser.
- Preview for images, SVG, audio, video, PDF and syntax-highlighted source
  code; Markdown is shown as source on purpose.
- Uploads checked by their content: a file named for another format gets its
  real extension back, and a format outside the list (what AESBin previews or
  edits, plus everyday documents, archives, installers and fonts) is refused,
  to be uploaded as a .zip.
- Text editor that keeps each file's encoding and line endings (UTF-8 with or
  without BOM, UTF-16, Windows-1252; LF, CRLF, CR) and lets you change them;
  it asks before Escape, a click outside or Back discards unsaved text.
- Trash with one-click restore; permanent delete and "Empty trash" ask for
  the password again.
- Metadata removal in the browser before upload, for JPEG, PNG, WebP, MP4,
  M4V and MOV (M4A audio: location only); the dashboard lists the metadata a
  file carries.
- Guarded installer: finishing the install requires reading a file on the
  server.
- Self-hosted ALTCHA captcha, strict CSP with a per-request nonce, `__Host-`
  cookies, per-tab session isolation, independent rate limits.
- English, Italian, Spanish, French and German.
- No Composer, no npm, no build step, no CDN. Third-party libraries are
  vendored unmodified; `bin/fetch-vendor.sh` downloads new releases without
  installing them.
- `bin/lint.sh`: syntax, language files, CSP invariants, vendored versions,
  a JavaScript smoke test, PHPStan, and that GitHub's *Source code* archive of
  a tag holds the site only.

The full list, with the reasoning behind the non-obvious choices, is in
`docs/features.md`; the security posture, including the risks accepted on
purpose, in `SECURITY.md`.

[1.0.5]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.5
[1.0.4]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.4
[1.0.3]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.3
[1.0.2]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.2
[1.0.1]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.1
[1.0.0]: https://github.com/SalvatoreNoschese/AESBin/releases/tag/v1.0.0
