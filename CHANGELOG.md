# Changelog

## [0.1.1](https://github.com/uFawkes/java-fawkes-path/compare/v0.1.0...v0.1.1) (2026-12-26)


### Added

* attach the OpenTelemetry agent from the app (paruff/fawkes[#3220](https://github.com/uFawkes/java-fawkes-path/issues/3220)) ([333983c](https://github.com/uFawkes/java-fawkes-path/commit/333983c4412983bfea21b4696808154610b538e0))
* attach the OpenTelemetry agent from the app (paruff/fawkes[#3220](https://github.com/uFawkes/java-fawkes-path/issues/3220)) ([1d1b7aa](https://github.com/uFawkes/java-fawkes-path/commit/1d1b7aaf31c5ec412a02a84251aa8e8b5d85428a))
* bootstrap java-fawkes-path from templates/java-service ([dd0790e](https://github.com/uFawkes/java-fawkes-path/commit/dd0790e126145e32bfe215476c0cd5231d92d099))
* **ci:** onboard to the uFawkesPipe pipeline contract ([0cbdcd9](https://github.com/uFawkes/java-fawkes-path/commit/0cbdcd9f9596742d16724aee2290ed8830cfa6ef))
* **observability:** send traces to Tempo with the OpenTelemetry Java agent ([ee906d7](https://github.com/uFawkes/java-fawkes-path/commit/ee906d7e68342db20d0014c9236144b8e51fca20))
* **observability:** send traces to Tempo with the OpenTelemetry Java agent ([c2ed207](https://github.com/uFawkes/java-fawkes-path/commit/c2ed2072ee96d9c2d1b0e1cabbc70214bc8ea07c))


### Fixed

* **ci:** add missing registry credentials to sign job, revert SBOM name ([ab0d2b2](https://github.com/uFawkes/java-fawkes-path/commit/ab0d2b2283ab21b91b91ebdeb7dd30c48f78e74c))
* **ci:** include owner prefix in image-name for sign/sbom jobs ([a24ae4f](https://github.com/uFawkes/java-fawkes-path/commit/a24ae4f29caf70b0105f95b62c4ab1e5bbd071e6))
* **ci:** re-enable dependency-scan, use fixed generator output ([ac9c8c2](https://github.com/uFawkes/java-fawkes-path/commit/ac9c8c28f0a1a0e5fb9fe3d85c96a01a12142f19))
* **ci:** rename hyphenated step output to avoid expression ambiguity ([dc8b7e6](https://github.com/uFawkes/java-fawkes-path/commit/dc8b7e6e8bb482c242af0fb5e6b265a675fdf2db))
* **ci:** use image-ref (not image-name/image-tag) for reusable-security-scanning.yml ([f0ff88c](https://github.com/uFawkes/java-fawkes-path/commit/f0ff88cd4a7ab64443acf1fdc22920c4f68f729e))
* **deps:** move to Spring Boot 4.2.1 for Tomcat 11.0.30 ([4406f93](https://github.com/uFawkes/java-fawkes-path/commit/4406f93f704ac7eb7cbc79e3667023d7a4b7aa4f))
* **deps:** move to Spring Boot 4.2.1 for Tomcat 11.0.30 ([1cfbecc](https://github.com/uFawkes/java-fawkes-path/commit/1cfbecc708e319d5de3e29f6439268ef1f450464))
* **docker:** use existing nobody UID/GID instead of creating a duplicate ([fe2be1f](https://github.com/uFawkes/java-fawkes-path/commit/fe2be1ffe178dfa39ada042eb855d37cc5ed3069))


### Docs

* **governance:** add MIT LICENSE, CODE_OF_CONDUCT, SECURITY.md, FUNDING.yml ([f5095ef](https://github.com/uFawkes/java-fawkes-path/commit/f5095ef4c182f7d47cc4cbb872d2df456b2e8004))
* **governance:** add MIT LICENSE, CODE_OF_CONDUCT, SECURITY.md, FUNDING.yml ([db25041](https://github.com/uFawkes/java-fawkes-path/commit/db25041bb72ef9a987048176fe02435137156dd4))
* **readme:** name Tekton as the CI/CD pipeline ([2d240b1](https://github.com/uFawkes/java-fawkes-path/commit/2d240b1ef0ab00740461954b36984123f8e68e31))
* **readme:** name Tekton as the CI/CD pipeline ([745de10](https://github.com/uFawkes/java-fawkes-path/commit/745de10c73a78d4a0a4524528bb68a469f7bd304))
* remove stray empty bullet from the README ([230061c](https://github.com/uFawkes/java-fawkes-path/commit/230061cd228b2370e1121b660d57a559ff0c5c39))
* remove stray empty bullet from the README ([a9e6562](https://github.com/uFawkes/java-fawkes-path/commit/a9e65624e9ecdea2c1beeb659fe468ea345de5f3))
* show the Paketo builder the pipeline pins (0.0.250) ([ae05516](https://github.com/uFawkes/java-fawkes-path/commit/ae05516960c33985dbac8880ced506bbe730823d))


### Chores

* **ci:** retrigger pipeline after PAT scope fix ([00181f1](https://github.com/uFawkes/java-fawkes-path/commit/00181f187944a381400d91b1f81b644770b431f7))
* **ci:** retrigger pipeline after PAT update ([eda6f6a](https://github.com/uFawkes/java-fawkes-path/commit/eda6f6a79d36070bc0fc31847d3587aa02f12ccf))
* release automation and PR/issue templates (suite polish Phases 2–3) ([bcecf8d](https://github.com/uFawkes/java-fawkes-path/commit/bcecf8d34b192466c6aab4c4491e045dbf1cfd16))
* **release:** standardize on release-please ([97e79ac](https://github.com/uFawkes/java-fawkes-path/commit/97e79ac343239c2f146df397c450c670cc290431))
* remove the Dockerfile and the Actions image jobs (paruff/fawkes[#3220](https://github.com/uFawkes/java-fawkes-path/issues/3220)) ([27352d9](https://github.com/uFawkes/java-fawkes-path/commit/27352d946131ae9ab6a108812ab5dc5e1bc3c919))
* remove the Dockerfile and the Actions image jobs (paruff/fawkes[#3220](https://github.com/uFawkes/java-fawkes-path/issues/3220)) ([e16c505](https://github.com/uFawkes/java-fawkes-path/commit/e16c5052a5df57ad6c5806136a108e80696effc8))
* retrigger build with persistent Maven cache ([d80343b](https://github.com/uFawkes/java-fawkes-path/commit/d80343be63eb641d529680042abf43a473c10981))
* **templates:** add PR template and the standard issue template set ([4d9bce6](https://github.com/uFawkes/java-fawkes-path/commit/4d9bce62ee080c37d938fecba7950c705f97e537))
* trigger first Woodpecker build ([c2128a9](https://github.com/uFawkes/java-fawkes-path/commit/c2128a9f697238714858f652d389e349f051cab3))

## Changelog

All notable changes to java-fawkes-path will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries below this line are generated by
[release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Do not
edit them by hand — merge the standing release PR instead.
