# openlist for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for openlist 4.2.10,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/OpenListTeam/OpenList
Help / documentation: https://github.com/OpenListTeam/OpenList
Publisher: fe2131-art

## Package contents

The submitted package (`openlist-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `openlist-fe2131art.lang`, `openlist-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: OpenList is the community-maintained fork of AList, a separate project and release line. It connects only to the storages the administrator configures (for example Google Drive, OneDrive, Dropbox, S3, WebDAV, FTP/SFTP or SMB) with the credentials entered for them. The default logo and favicon are loaded by your browser from res.oplist.org, and the default settings point the OCR API at openlistteam-ocr-api-server.hf.space and office previews at Microsoft / Google viewer services when used; all can be changed in the settings. No analytics or telemetry. No fixed default credentials: a random admin password is generated on first start into data/initial-credentials.txt in the app data folder and the guest account is disabled. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: OpenList is the community-maintained fork of AList, a separate project and release line. It connects only to the storages the administrator configures (for example Google Drive, OneDrive, Dropbox, S3, WebDAV, FTP/SFTP or SMB) with the credentials entered for them. The default logo and favicon are loaded by your browser from res.oplist.org, and the default settings point the OCR API at openlistteam-ocr-api-server.hf.space and office previews at Microsoft / Google viewer services when used; all can be changed in the settings. No analytics or telemetry. No fixed default credentials: a random admin password is generated on first start into data/initial-credentials.txt in the app data folder and the guest account is disabled. Plain HTTP, trusted LAN only, never expose it to the internet.
