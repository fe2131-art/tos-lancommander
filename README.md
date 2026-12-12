# lancommander for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lancommander v2.2.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/LANCommander/LANCommander
Help / documentation: https://lancommander.app
Source repository: https://github.com/fe2131-art/tos-lancommander
Publisher: fe2131-art

## Package contents

The submitted package (`lancommander-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lancommander-fe2131art.lang`, `lancommander-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lancommander#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lancommander (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default LANCommander sends no account or library data to any external service. Optional features an administrator enables can contact LANCommander HQ (api.lancommander.app), metadata lookups on IGDB, SteamGridDB and PCGamingWiki, and media or trailer downloads with the bundled yt-dlp. The optional SteamCMD and WINE installers are not run by this package, so nothing is downloaded at start and Steam import features are unavailable. First start: complete the first-time setup at once to create the administrator account; there is no default account, public registration is seeded off, and the administrator creates further accounts. Only distribute games you own and have the right to share. The HTTP is unencrypted, so keep it on your trusted LAN only and never forward the port to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default LANCommander sends no account or library data to any external service. Optional features an administrator enables can contact LANCommander HQ (api.lancommander.app), metadata lookups on IGDB, SteamGridDB and PCGamingWiki, and media or trailer downloads with the bundled yt-dlp. The optional SteamCMD and WINE installers are not run by this package, so nothing is downloaded at start and Steam import features are unavailable. First start: complete the first-time setup at once to create the administrator account; there is no default account, public registration is seeded off, and the administrator creates further accounts. Only distribute games you own and have the right to share. The HTTP is unencrypted, so keep it on your trusted LAN only and never forward the port to the internet.
