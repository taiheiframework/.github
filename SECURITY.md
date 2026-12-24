# Security policy

## Reporting a vulnerability

Please report security problems privately to **security@taihei.dev**. Do not open an issue, pull
request or discussion.

Include the library and version, a description of the problem and how it can be exploited, and, if
you can, a minimal reproduction.

## What happens next

- We acknowledge your report within five working days.
- We investigate, keep you informed, and agree on a disclosure date with you.
- We release a fix for every supported version line before the details become public. Where we
  publish the details, we credit you unless you prefer otherwise.

## Supported versions

On Maven Central, two version lines can still receive a security fix:

- `taihei-i18n` 4.x, for 12 months after the release of Taihei Tsuji 5.0.0;
- `taihei-lorem` 4.x, for 12 months after the release of Taihei Mihon 5.0.0.

Nothing else new is published there, so neither is a fix for Taihei Tsuji 5.0.x.

Of the versions that are not published openly, the latest major version of each library receives
security fixes. When a new major version is released, the previous major version receives security
fixes for 12 months after the new one ships, unless the library's README says otherwise.

## Verifying a version from Maven Central

The versions of the Taihei Framework libraries on Maven Central are signed by the Taihei Framework
release key, UID `Taihei Framework Releases <releases@taihei.dev>`, fingerprint
`5026 B299 6DDB 697E C463  0BCF 14A7 33E2 A507 702F`, published on keyserver.ubuntu.com and
keys.openpgp.org. A version may be signed by a signing subkey of that key. Fetch the key again
from either keyserver before you verify, because a subkey added later is not in a copy imported
earlier, and check that the signing key's primary key fingerprint is the one above (`gpg --verify`
shows it, or `gpg --list-keys --with-subkey-fingerprints`). The key also carries the UID
`Edo Framework Releases <releases@edoframework.com>`, from before the family was renamed.
