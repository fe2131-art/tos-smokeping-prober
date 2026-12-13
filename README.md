# smokeping-prober for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for smokeping-prober v0.12.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/SuperQ/smokeping_prober
Help / documentation: https://github.com/SuperQ/smokeping_prober
Source repository: https://github.com/fe2131-art/tos-smokeping-prober
Publisher: fe2131-art

## Package contents

The submitted package (`smokeping-prober-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `smokeping-prober-fe2131art.lang`, `smokeping-prober-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-smokeping-prober#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-smokeping-prober (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Smokeping Prober sends ICMP echo requests only to the targets listed in smokeping_prober.yml in the app data folder (as packaged only 127.0.0.1 inside the container, so nothing leaves the NAS until you configure targets) and resolves configured host names through your DNS resolver. The packets carry the NAS source IP address and a fixed-size payload; no credentials or personal data are sent. Nothing is sent to the prober author or this package's publisher, and there is no telemetry. The metrics page at http://<NAS>:18980/metrics has no authentication as packaged and is plain HTTP: anyone who can reach the port can read the host names and IP addresses you monitor with their latency and loss, and can POST to /-/reload to re-read the target list, so keep it on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Smokeping Prober sends ICMP echo requests only to the targets listed in smokeping_prober.yml in the app data folder (as packaged only 127.0.0.1 inside the container, so nothing leaves the NAS until you configure targets) and resolves configured host names through your DNS resolver. The packets carry the NAS source IP address and a fixed-size payload; no credentials or personal data are sent. Nothing is sent to the prober author or this package's publisher, and there is no telemetry. The metrics page at http://<NAS>:18980/metrics has no authentication as packaged and is plain HTTP: anyone who can reach the port can read the host names and IP addresses you monitor with their latency and loss, and can POST to /-/reload to re-read the target list, so keep it on a trusted LAN only and never expose it to the internet.
