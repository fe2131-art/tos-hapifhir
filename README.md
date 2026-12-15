# hapifhir for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for hapifhir v9.0.0-1-tomcat-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/hapifhir/hapi-fhir-jpaserver-starter
Help / documentation: https://github.com/hapifhir/hapi-fhir-jpaserver-starter
Source repository: https://github.com/fe2131-art/tos-hapifhir
Publisher: fe2131-art

## Package contents

The submitted package (`hapifhir-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `hapifhir-fe2131art.lang`, `hapifhir-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-hapifhir#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-hapifhir (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: HAPI FHIR in this package sends nothing off the NAS by itself: remote terminology services, subscriptions (resthook and email), bulk import/export and implementation-guide upload are disabled in the image default configuration, and the web tester is set to refuse third-party URLs. No analytics or telemetry. Warning: there is no authentication at all; anyone who can reach the port can read, create, change and delete all FHIR resources over plain HTTP with CORS allowed from any origin. Trusted LAN only, never expose it to the internet, and do not store real patient data.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: HAPI FHIR in this package sends nothing off the NAS by itself: remote terminology services, subscriptions (resthook and email), bulk import/export and implementation-guide upload are disabled in the image default configuration, and the web tester is set to refuse third-party URLs. No analytics or telemetry. Warning: there is no authentication at all; anyone who can reach the port can read, create, change and delete all FHIR resources over plain HTTP with CORS allowed from any origin. Trusted LAN only, never expose it to the internet, and do not store real patient data.
