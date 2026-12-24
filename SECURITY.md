# Security policy

**For now, we work only on the private versions of the Taihei Framework libraries. The versions on
Maven Central stay available as they are and receive no updates, security fixes included.**

## Reporting a vulnerability

Please report security problems privately to **security@taihei.dev**, also when they are in a
version on Maven Central. Do not open an issue, pull request or discussion.

Include the library and version, a description of the problem and how it can be exploited, and, if
you can, a minimal reproduction.

## What happens next

- We read your report and answer it within five working days.
- We investigate the problem and tell you what we find.
- If it affects a supported version, we release a fix for that version line.

## Supported versions

Only private versions are supported. The latest major version of each library receives security
fixes. When a new major version is released, the previous major version receives security fixes for
12 months after the new one ships, unless the library's README says otherwise.

## Verifying a version from Maven Central

The versions of the Taihei Framework libraries on Maven Central are signed by the Taihei Framework
release key, UID `Taihei Framework Releases <releases@taihei.dev>`, fingerprint
`5026 B299 6DDB 697E C463  0BCF 14A7 33E2 A507 702F`, published on keyserver.ubuntu.com and
keys.openpgp.org. A version may be signed by a signing subkey of that key. Fetch the key again
from either keyserver before you verify, because a subkey added later is not in a copy imported
earlier, and check that the signing key's primary key fingerprint is the one above (`gpg --verify`
shows it, or `gpg --list-keys --with-subkey-fingerprints`). The key also carries the UID
`Edo Framework Releases <releases@edoframework.com>`, from before the family was renamed.
