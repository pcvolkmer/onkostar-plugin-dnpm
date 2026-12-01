# Changelog

## [2.3.0](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.2.2...v2.3.0) (2026-11-30)


### Features

* add 'Studieneinschluss' to FollowUp form ([#312](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/312)) ([4987ad1](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/4987ad17d28d51f41dd8c359a2f2c01543d8e57f))
* allow manual change of export-success checkboxes ([#309](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/309)) ([df2401e](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/df2401e9ee14da59b3d66296aad0a6ec4243c0d0))
* initial support for data(base) migration infrastructure ([#306](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/306)) ([b50bda4](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/b50bda49e7bbdd581a837e4109a83a83749eaecc))
* make board type required ([#313](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/313)) ([7c9e23e](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/7c9e23e1c19177a1b94ca055fc5dbcc266a015e9))
* only use valid ATC codes from list as AtcCode instances ([#315](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/315)) ([d631774](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/d63177455211681ffda86bd7930b6dc483965f73))


### Bug Fixes

* cleanup some possible NPE ([#308](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/308)) ([75c4142](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/75c4142fbda1e7d949b731660049474e2b50a112))

## [2.2.2](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.2.1...v2.2.2) (2026-11-11)


### Bug Fixes

* remove obsolete plausibility checks ([#303](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/303)) ([c802e2f](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/c802e2f19c58297c6b6dac3bf67be68fbccde47b))
* startup of consent manager ([#302](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/302)) ([eaa7252](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/eaa725259972f277cd4e45364ac6226d0d8ebe61))


### Documentation

* update README.md ([5cd6f82](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/5cd6f823c86d51cbff983877d5bbdc24640f823b))

## [2.2.1](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.2.0...v2.2.1) (2026-09-08)


### ⚠ BREAKING CHANGES

* only add level 4/5 ATC codes ([#295](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/295))

### Features

* only add level 4/5 ATC codes ([#295](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/295)) ([37314fc](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/37314fca05468a3bfa8d4c3d23584586463a97fa))
* update ATC codes and use version 2026 ([#291](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/291)) ([ba8011f](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/ba8011f6a2be5bf5630c1580924137840717dbd8))


### Miscellaneous Chores

* release 2.2.1 ([62e1046](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/62e10461421401afb8db396fe8e6ea278eddca0f))

## [2.2.0](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.1.1...v2.2.0) (2026-06-30)


### ⚠ BREAKING CHANGES

* add export form for mv 64e ([#270](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/270))
* replace therapy state with subform therapy line ([#269](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/269))
* change license to LGPLv3

### Features

* add broad consent date ([#258](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/258)) ([22e3c13](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/22e3c139a05144eec64c5023b2b76ad290f648f5))
* add broad consent information ([#257](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/257)) ([0127eaf](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/0127eafac99f92df3a9df93512b7a8b6dfad1a39))
* add ecog status field to followup form ([#274](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/274)) ([cc04361](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/cc04361487ca8e33c7d59afdd3b4c1ced0db690e))
* add export form for mv 64e ([#270](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/270)) ([664f778](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/664f7789f61c9128d1b7f7e1fd2bd92cb3e54ae1))
* add form field for "Befund" wo/ recommendations ([#265](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/265)) ([7bc3404](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/7bc340436790ddfef816f69fd8878d7db88411ff))
* add mtb type and hide related form fields ([#266](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/266)) ([fc778b4](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/fc778b4f4805b55a84e0c996171bcb12f0029592))
* allow OS.Pathologiebefund as another source for Histologie ([#277](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/277)) ([6e0c7a2](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/6e0c7a2a9c1a77154d107102ea3864f50b96190e))
* change response befund for MV 64e ([#272](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/272)) ([0291501](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/0291501114e8005f50da32de7042f5716af645b5))
* replace therapy state with subform therapy line ([#269](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/269)) ([abc0d97](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/abc0d97eaf43e51143be15d4df602c9a1bc65543))
* show synonyms in substance dialog ([#280](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/280)) ([7e4641b](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/7e4641b95a40b4feebfe69a3c611803612252ae6))
* update notices ([#262](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/262)) ([cff9fda](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/cff9fdaab84b833bce56e605c4af4f5a199e0031))
* use similar substance dialog in DNPM KPA ([#281](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/281)) ([85b8e78](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/85b8e7874b2258a1ebcb3c9dc6a347b4eb0bb80c))
* use single study for study recommendation ([#275](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/275)) ([e56238b](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/e56238b2f59d00a9ba6313e462e85ff0440dc575))
* warning if no mv consent given at all ([#259](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/259)) ([149b33a](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/149b33a18dcdfa7500e7d66b5774b2dca14b6f9c))


### Bug Fixes

* add selection display ([3a49050](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/3a49050635ff2223c610ea21569f6b2edd34d0d5))
* revert subform name ([5648630](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/56486306802abfdc8c01c7294299d01dad560459))
* update consent html snippets ([d1e17fb](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/d1e17fb246dec9e0ffb241a5612c7a898538a9b3))


### Miscellaneous Chores

* change license to LGPLv3 ([e90fb25](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/e90fb2597e85c6a6361407ed97f0a02c9fb80f31))
* release 2.2.0 ([7cd71d0](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/7cd71d06f8225ef28f2237500cdd9ef1e27321df))

## [2.1.1](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.1.0...v2.1.1) (2026-03-16)


### Features

* add methods to collect lastest ATC codes ([#251](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/251)) ([bfeebba](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/bfeebbab67eeda34acf8ceef6bf2cb7c583f1f4a))
* add plausibility rules for consent form ([#253](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/253)) ([ff1bed3](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/ff1bed3ac40e253e7b450fc71793ff9e87e7cb89))


### Miscellaneous Chores

* release 2.1.1 ([9829e71](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/9829e713c8e3c310c40236c8a2421d8679fe8e2a))

## [2.1.0](https://github.com/pcvolkmer/onkostar-plugin-dnpm/compare/v2.0.0...v2.1.0) (2026-02-05)


### Features

* add form field for follow-up last contact date ([#241](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/241)) ([1915c2c](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/1915c2c506a5bc755e11be9709cedc58d2caa4e2))
* add reason for missing broad consent ([#238](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/238)) ([10b8138](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/10b813895a0abb2c0642941b3b14ce3d5554570b))
* hide deprecated and empty form fields ([#236](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/236)) ([eeac512](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/eeac512be5d79a0a789c6b58a9a0e4d0ea95dea7))
* make form field "Umsetzungsart" read-only ([#242](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/242)) ([d60d732](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/d60d7323ad74d148971494dd25c457e9b86d5810))
* show recommendation type and medication ([#237](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/237)) ([5c9e886](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/5c9e886b78c49fb9305754a8ddc29cfc2e411b51))
* summary text from selected MTB ([#232](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/232)) ([4bbc0e1](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/4bbc0e1e61ac451d1153d433358a9cef4831a740))
* systemic therapy recommendations should contain agents ([#233](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/233)) ([220eae6](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/220eae650564d626dcd85b00c141874f7cdb20f1))
* use same edition for T, N and M ([#239](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/239)) ([b9d482e](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/b9d482e4ef3d253a44f17f9fe237fa241573922a))


### Bug Fixes

* remove form field view filter ([#244](https://github.com/pcvolkmer/onkostar-plugin-dnpm/issues/244)) ([383b902](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/383b90201a1e7770770f4109cfce19e38fe57260))


### Documentation

* new default value for 'mehrere_mtb_in_mtbepisode' ([d88873f](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/d88873f77a57633f3b2d988be3a77c477eb05634))


### Miscellaneous Chores

* release 2.1.0 ([4ea880f](https://github.com/pcvolkmer/onkostar-plugin-dnpm/commit/4ea880fb827156c6312455e7e6bca04c5a67fd8e))
