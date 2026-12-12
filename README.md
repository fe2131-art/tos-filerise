# filerise for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for filerise 3.49.0,
packaged unmodified from the official upstream Docker image.
Official site: https://filerise.net
Help / documentation: https://github.com/error311/FileRise
Source repository: https://github.com/fe2131-art/tos-filerise
Publisher: fe2131-art

## Package contents

The submitted package (`filerise-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `filerise-fe2131art.lang`, `filerise-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-filerise#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-filerise (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default FileRise sends nothing to external services and there is no telemetry; ClamAV signature auto-update and virus scanning are disabled in this package, so nothing is fetched at startup. Optional features you configure yourself can connect out: OIDC single sign-on to your identity provider, ONLYOFFICE to your own document server, WebDAV or other storage sources you add, share-link recipients, and the optional paid FileRise Pro bundle download from filerise.net, which is not included and not configured here. Your files, accounts, share links, logs and the generated persistent-tokens key stay in the app data folder only. Root-start exemption: the container starts as root because the upstream startup script remaps the www-data user to the configured PUID/PGID, generates the persistent-tokens key, fixes data folder ownership and starts Apache; the web workers that serve requests run as the unprivileged www-data user (uid 1000).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default FileRise sends nothing to external services and there is no telemetry; ClamAV signature auto-update and virus scanning are disabled in this package, so nothing is fetched at startup. Optional features you configure yourself can connect out: OIDC single sign-on to your identity provider, ONLYOFFICE to your own document server, WebDAV or other storage sources you add, share-link recipients, and the optional paid FileRise Pro bundle download from filerise.net, which is not included and not configured here. Your files, accounts, share links, logs and the generated persistent-tokens key stay in the app data folder only.
