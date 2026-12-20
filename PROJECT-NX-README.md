# Project NX — Xbox Series X|S Dev Mode (development fork)

This repository is a development fork based on the supplied Jadyx 0.4.4.4 source archive. The upstream emulator code and GPL-3.0-or-later notices are retained. Project NX features described in the roadmap are **not all implemented**; this package establishes a reproducible GitHub Actions build path and a place to develop/test them.

## Build in GitHub Actions

1. Create an empty GitHub repository.
2. Upload the *contents* of this folder to its root (including `.github`).
3. Open **Actions → Project NX - Xbox Series build → Run workflow**.
4. Leave `build_package` enabled to request a Dev Mode APPX artifact.
5. Download `Project-NX-DevMode-package` from the completed run.

The workflow creates a **temporary 30-day self-signed certificate** for the package. Install `ProjectNX-temporary.cer` as a trusted certificate on the Xbox before installing the APPX. A later build uses a different temporary certificate and must be trusted again. This is for personal Dev Mode testing, not public distribution or in-place updates.

The build may fail if upstream dependencies, hosted runner images, or the upstream workflow change. Review the Actions log rather than assuming success.

## Important scope

This is not yet the finished Project NX Ultimate. It is the upstream Jadyx 0.4.4.4 codebase plus a Project NX build workflow. The proposed Smart Engine, additional per-game tuning, expanded benchmark UI, and all performance claims still require implementation and Xbox Series S measurements. Existing Jadyx features remain credited to their authors.

## Legal and safety

Licensed GPL-3.0-or-later. Preserve copyright and license notices and publish corresponding source for distributed binaries. This project contains no Nintendo firmware, keys, commercial games, or proprietary game data. Use only files you are legally entitled to use.
