# Production release readiness

This is a release gate, not a record of successful verification. See [the full checklist](../RELEASE_CHECKLIST.md).

| Gate | Required evidence |
| --- | --- |
| SFTP server identity | Verify a trusted host key (known_hosts or explicitly configured fingerprint); reject mismatches; document migration and tests. |
| Credential storage | Move inline SSH private keys and passphrases to SecretStorage; preserve existing configuration safely; test migration and deletion. |
| Remote upload integrity | Stage remote transfers and publish through a supported atomic rename; preserve the old file on failure; document transport limitations. |
| Safe overwrite behavior | Make overwrite-on-save behavior explicit; review defaults and conflict handling, with regression tests. |
| CI | Successful compile, tests, dependency review and fresh VSIX build from the exact release commit. |
| Live compatibility | Complete disposable FTP, FTPS, SFTP and Teleport server checks, minimum supported VS Code and each advertised OS. |
| Product screenshots | Capture actual configuration, dry run and transfer progress on a disposable setup, redact all identifiers and credentials, add images with alt text to README. |
| Repository metadata | Correct the misspelled topic; add vscode-extension, rsync and file-sync; set the verified Marketplace URL after publishing. |
| Release | Verify the exact VSIX and version availability, publish a GitHub Release with a changelog and checksum, then publish to Marketplace only with publisher authorization. |

Keep existing version 3.2.1 until the maintainer decides whether a version bump is required. Do not label an unverified artifact production-ready.
