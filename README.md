# hapifhir for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for hapifhir v9.0.0-1-tomcat,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/hapifhir/hapi-fhir-jpaserver-starter
Help / documentation: https://github.com/hapifhir/hapi-fhir-jpaserver-starter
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party connection disclosure: HAPI FHIR in this package sends nothing off the NAS by itself: remote terminology services, subscriptions (resthook and email), bulk import/export and implementation-guide upload are disabled in the image default configuration, and the web tester is set to refuse third-party URLs. No analytics or telemetry. Warning: there is no authentication at all; anyone who can reach the port can read, create, change and delete all FHIR resources over plain HTTP with CORS allowed from any origin. Trusted LAN only, never expose it to the internet, and do not store real patient data. Root-start exemption: the container starts as root only so the wrapper can prepare and chown the TOS data folder to the image user; Tomcat then runs as the unprivileged uid/gid 65532:65532 via setpriv, exactly as upstream

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party connection disclosure: HAPI FHIR in this package sends nothing off the NAS by itself: remote terminology services, subscriptions (resthook and email), bulk import/export and implementation-guide upload are disabled in the image default configuration, and the web tester is set to refuse third-party URLs. No analytics or telemetry. Warning: there is no authentication at all; anyone who can reach the port can read, create, change and delete all FHIR resources over plain HTTP with CORS allowed from any origin. Trusted LAN only, never expose it to the internet, and do not store real patient data.
