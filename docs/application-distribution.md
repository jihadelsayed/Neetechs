# Neetechs application downloads and releases

**Status:** Distribution policy approved; production packages are not being built or published by this documentation change.

This public repository is the centralized distribution location for approved Neetechs application binaries. Individual proprietary application source repositories remain private.

## Finding applications

Use [Neetechs](https://neetechs.com) to discover web and desktop applications, or browse [GitHub Releases](https://github.com/jihadelsayed/Neetechs/releases) for published downloads. Neetechs Desktop is intended to install and manage compatible desktop programs from the same application catalog. Web-only products open in the default browser.

Only published, compatible releases should offer download/install actions. Absence of a release means that a package is not yet available.

## Release conventions

Each product has independent semantic versions and tags, for example `desktop-v1.0.0` or `browser-v1.0.0`. These are examples, not published versions.

A Windows release may include a standalone setup executable, a portable ZIP with runtime dependencies, a versioned manifest, SHA-256 checksums, a detached manifest signature and release notes. Release assets belong in GitHub Releases, not the Git source tree. Artifacts must identify product, version, OS and architecture. Published assets must not be silently replaced; issue a new version for corrections.

## Safety and licensing

Public release assets can be downloaded without a Neetechs or GitHub account. Premium services and account-specific features remain subject to server-side authorization. Public availability does not mean that proprietary application source code is open source. Existing repository licensing remains unchanged; distributed packages must carry their applicable license terms and third-party notices.

Obtain software through the official catalog or release page. Verify publisher signatures and checksums before installation. Never install a package that fails verification. Report suspected security issues privately through an official Neetechs support channel.

No release readiness or current platform availability is implied by this document.

## Distribution clarification

Django provides the authoritative application catalog, verified release URLs and server-side premium licensing. The website and Desktop consume the catalog; customers download directly from these public GitHub Releases without a GitHub account or token. Independent tags also include `vault-v1.0.0` (example only). Prefer Nuitka for Python packages. Require SHA-256 and trusted publisher signatures for standalone Windows installers and portable ZIPs. Do not distribute private source or credentials. Keep distribution provider replaceable by Cloudflare R2. No release is announced by this change.
