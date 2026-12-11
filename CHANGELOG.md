# Changelog

## [1.7.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.6.1...v1.7.0) (2026-12-11)


### Features

* read the points of the API ([#57](https://github.com/wattnet/wattnet-dashboard/issues/57)) ([6e84d75](https://github.com/wattnet/wattnet-dashboard/commit/6e84d75158240d46feab126d3dadb7196bca6adf))
* request the API token with client_credentials ([36b30b0](https://github.com/wattnet/wattnet-dashboard/commit/36b30b007a5eda6e774db32176bfc3d2e1d4b258))
* show the commit in the badge of the version of a snapshot, and give the header the sizes of the developer portal ([#55](https://github.com/wattnet/wattnet-dashboard/issues/55)) ([071db55](https://github.com/wattnet/wattnet-dashboard/commit/071db55210e95f83cebabf06059dc2a28778112f))


### Bug Fixes

* copy the worker of maplibre-gl in dev and build, which Yarn does not run as hooks ([#51](https://github.com/wattnet/wattnet-dashboard/issues/51)) ([bb9109f](https://github.com/wattnet/wattnet-dashboard/commit/bb9109fbd1e3c09689be59101600a571841606d3))
* improve the contrast and keyboard focus of the interface ([#63](https://github.com/wattnet/wattnet-dashboard/issues/63)) ([f7fda1f](https://github.com/wattnet/wattnet-dashboard/commit/f7fda1f23170d3b29fe588700028c9963f5265b4))
* load the worker of maplibre-gl 6, show the error of the page and write the name as wattnet | dashboard ([#50](https://github.com/wattnet/wattnet-dashboard/issues/50)) ([faa8f5a](https://github.com/wattnet/wattnet-dashboard/commit/faa8f5ae48ae969a0603334d06eab0d020847ed7))
* make the dashboard work with the API of the cluster ([#31](https://github.com/wattnet/wattnet-dashboard/issues/31)) ([21b6ea0](https://github.com/wattnet/wattnet-dashboard/commit/21b6ea0d48be9fc9194ceedd5da6bfde64961afa))
* make the tokens of the routes of the dashboard live five seconds again ([#48](https://github.com/wattnet/wattnet-dashboard/issues/48)) ([9721f89](https://github.com/wattnet/wattnet-dashboard/commit/9721f89281812cd5682a4e3770b90c3f4616877c))
* repair the map for maplibre-gl 6 and fix the vulnerable dependencies ([#33](https://github.com/wattnet/wattnet-dashboard/issues/33)) ([bcd5724](https://github.com/wattnet/wattnet-dashboard/commit/bcd5724ff41514e4a08797940ef8d9de9dc1170a))
* zone panel timeline bug ([bda14e1](https://github.com/wattnet/wattnet-dashboard/commit/bda14e1a6f590109502852b1aac2b850d13fdc58))


### Documentation

* rewrite the README for the dashboard ([bab4f61](https://github.com/wattnet/wattnet-dashboard/commit/bab4f61bd7aab052a4bcce66470714d2f1bf3c59))
* update the README and its badges to the scheme of the other repositories ([#49](https://github.com/wattnet/wattnet-dashboard/issues/49)) ([1290dba](https://github.com/wattnet/wattnet-dashboard/commit/1290dba96dac54cce05ff0677d81fd40cb87008d))


### Build System

* **deps:** bump @plausible-analytics/tracker from 0.4.5 to 0.4.7 ([#39](https://github.com/wattnet/wattnet-dashboard/issues/39)) ([b264586](https://github.com/wattnet/wattnet-dashboard/commit/b264586559d132ff5dd43e189310cb1f8490213d))
* **deps:** bump brace-expansion from 1.1.15 to 1.1.16 in the npm_and_yarn group across 1 directory ([39e1bcd](https://github.com/wattnet/wattnet-dashboard/commit/39e1bcdf7a9049205335d90d8b9449fead31e0d5))
* **deps:** bump eslint ([#58](https://github.com/wattnet/wattnet-dashboard/issues/58)) ([10088b9](https://github.com/wattnet/wattnet-dashboard/commit/10088b9b19f3acddeba26a9502e76440f486cbd8))
* **deps:** bump eslint from 9.39.4 to 10.14.0 ([#47](https://github.com/wattnet/wattnet-dashboard/issues/47)) ([f7e81ee](https://github.com/wattnet/wattnet-dashboard/commit/f7e81ee8ba727dcd6a1b3a4822e9591e912a5172))
* **deps:** bump eslint-config-next ([#43](https://github.com/wattnet/wattnet-dashboard/issues/43)) ([7a635af](https://github.com/wattnet/wattnet-dashboard/commit/7a635afc3cecfe8ab0b777188f1af70559177a01))
* **deps:** bump i18next from 25.10.10 to 27.1.1 ([#37](https://github.com/wattnet/wattnet-dashboard/issues/37)) ([d0ee19f](https://github.com/wattnet/wattnet-dashboard/commit/d0ee19f519c41fcd800528faeb82f5b903e3215c))
* **deps:** bump maplibre-gl from 6.18.0 to 6.21.0 ([#60](https://github.com/wattnet/wattnet-dashboard/issues/60)) ([09bc0f0](https://github.com/wattnet/wattnet-dashboard/commit/09bc0f0fa074aa234a103054c3d85e9b2cb38e06))
* **deps:** bump maplibre-gl from 6.4.1 to 6.18.0 ([#40](https://github.com/wattnet/wattnet-dashboard/issues/40)) ([60dac4b](https://github.com/wattnet/wattnet-dashboard/commit/60dac4b8eb9ace8114434eaa1eb7da08e7c556ea))
* **deps:** bump next from 15.5.28 to 15.5.29 ([#61](https://github.com/wattnet/wattnet-dashboard/issues/61)) ([5dfd6dc](https://github.com/wattnet/wattnet-dashboard/commit/5dfd6dc57feb9f3bd88beee50dbf591b1b0e14b4))
* **deps:** bump react-i18next from 16.6.6 to 18.0.1 ([#45](https://github.com/wattnet/wattnet-dashboard/issues/45)) ([1fff7f2](https://github.com/wattnet/wattnet-dashboard/commit/1fff7f2da08520917806e7e5aa42abdd2b942d0f))
* **deps:** bump swr from 2.4.1 to 2.5.1 ([#53](https://github.com/wattnet/wattnet-dashboard/issues/53)) ([632c464](https://github.com/wattnet/wattnet-dashboard/commit/632c464a32c0ee8237594f03d4fcab21f16732df))
* **deps:** bump the npm_and_yarn group across 1 directory with 9 updates ([#30](https://github.com/wattnet/wattnet-dashboard/issues/30)) ([e8ebbef](https://github.com/wattnet/wattnet-dashboard/commit/e8ebbef3a81798c9fe320be8ff2dfdb31b90efca))
* run the dashboard from a standalone image on Node 24, as a fixed user and with no secrets ([#41](https://github.com/wattnet/wattnet-dashboard/issues/41)) ([dd84b57](https://github.com/wattnet/wattnet-dashboard/commit/dd84b57c9e9e907289af93d90f8366e218dad59d))

## [1.6.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.5.2...v1.6.0) (2026-07-16)


### Features

* adjust SidebarHeader styling for improved layout and visual consistency ([6925795](https://github.com/wattnet/wattnet-dashboard/commit/69257955bab38db008226aff51e99b0900096c7b))
* enhance mobile flow panel with no-data handling and accessibility improvements ([6920448](https://github.com/wattnet/wattnet-dashboard/commit/69204489c341e7a46bc688a7950fe3993c0ff4cc))
* enhance useDataRefresh to return flat slot index and improve probing logic ([938aff0](https://github.com/wattnet/wattnet-dashboard/commit/938aff0508ae847594ece9d25e779b0a45316f56))
* optimize arrows ([63fe2ac](https://github.com/wattnet/wattnet-dashboard/commit/63fe2ac988f715594983f1d0373c02ffd65a45a0))
* update MobileTopSheet and SidebarContent for logo display and styling ([7bbe176](https://github.com/wattnet/wattnet-dashboard/commit/7bbe176c6136efdd7380284858b3dfc37633a190))
* update zone crossings data with additional geographic pairs and adjust nearby degree threshold ([aaf885c](https://github.com/wattnet/wattnet-dashboard/commit/aaf885cd62c742afc0612ed0d249a2cd7ecefba5))


### Bug Fixes

* ensure map instance is valid before usage in MapContainer ([7bbe176](https://github.com/wattnet/wattnet-dashboard/commit/7bbe176c6136efdd7380284858b3dfc37633a190))
* flow arrows polish and stability improvements ([31ac5cd](https://github.com/wattnet/wattnet-dashboard/commit/31ac5cdfcde91e902eaa1f05119ce5569c9d73ae))
* remove Isle of Man feature from geojson map ([67fa4f3](https://github.com/wattnet/wattnet-dashboard/commit/67fa4f3c35ca3681e6268e7ec44750829487f269))
* send use_global for green-score requests so flow tracing toggle updates data ([7df862e](https://github.com/wattnet/wattnet-dashboard/commit/7df862e5a80442ca762011063c7425c1aca98a56))

## [1.5.2](https://github.com/wattnet/wattnet-dashboard/compare/v1.5.1...v1.5.2) (2026-06-22)


### Bug Fixes

* docker repository name ([27f2ace](https://github.com/wattnet/wattnet-dashboard/commit/27f2ace7cea39907ff5f24b0334ddf8690f1dc59))

## [1.5.1](https://github.com/wattnet/wattnet-dashboard/compare/v1.5.0...v1.5.1) (2026-06-22)


### Bug Fixes

* wrap useSearchParams in a suspense ([2a2b937](https://github.com/wattnet/wattnet-dashboard/commit/2a2b9374abb64ab7e2807c1b01e7395f9f455a1e))

## [1.5.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.4.1...v1.5.0) (2026-06-22)


### Features

* add license and funding information to README and create LICENSE file ([f104c21](https://github.com/wattnet/wattnet-dashboard/commit/f104c21cf03712c4fc5031bc6f085be119964a37))
* add scripts for computing and ensuring zone crossings ([abc2c2b](https://github.com/wattnet/wattnet-dashboard/commit/abc2c2b807a9814ecd7e0d6a5beda9033c77f151))
* add zone crossings data, imports data fetching hook, and zone centroids computation ([eeec824](https://github.com/wattnet/wattnet-dashboard/commit/eeec8240d4964d092afa28281848212154ed6e07))
* dynamic time selector ([69fa659](https://github.com/wattnet/wattnet-dashboard/commit/69fa65963950241b3049eda0668431f9cefe316c))
* enhance map and date selector functionality ([65732eb](https://github.com/wattnet/wattnet-dashboard/commit/65732eb68312cdf6b989e943af2d6f5e77d608d5))
* enhance tooltip positioning and size handling in FlowArrows component ([9a05c10](https://github.com/wattnet/wattnet-dashboard/commit/9a05c10e84e6b275ba76df9418ee6168582fd439))
* implement slotToTimestampMs and isSameUTCDay functions for date management ([1e14c22](https://github.com/wattnet/wattnet-dashboard/commit/1e14c2250edc2e8b97cc378b9c8d4aff082513a4))
* update funding information and add Swiss flag to FundingBody component ([7883c65](https://github.com/wattnet/wattnet-dashboard/commit/7883c659c8ef5897a91d0336d9d4db6d1a290177))


### Bug Fixes

* mobile layout with flowarrows info ([dcdac1a](https://github.com/wattnet/wattnet-dashboard/commit/dcdac1adb5908ab3bff76658ac4958bbefa11cc5))
* round tooltipArrow.mw value for improved display ([0f4b18b](https://github.com/wattnet/wattnet-dashboard/commit/0f4b18bd089afc4fd301a925be8ded0b888f00a6))

## [1.4.1](https://github.com/wattnet/wattnet-dashboard/compare/v1.4.0...v1.4.1) (2026-06-12)


### Bug Fixes

* greenscore tooltip ([40f6916](https://github.com/wattnet/wattnet-dashboard/commit/40f69163495841a3363b8253deb3710970b1e009))

## [1.4.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.3.1...v1.4.0) (2026-05-29)


### Features

* add wattnet loader ([d850167](https://github.com/wattnet/wattnet-dashboard/commit/d850167cd9ecf473444cbf702b66dda9e9a560d9))
* apply themes ([ab7641c](https://github.com/wattnet/wattnet-dashboard/commit/ab7641c36e6852805f1d84091af367345bb19757))
* improve repo structure ([20dcc61](https://github.com/wattnet/wattnet-dashboard/commit/20dcc61013f050e3f39f656a7814c0b5ac6ad401))
* update time slider automatically to see live data ([a8c9353](https://github.com/wattnet/wattnet-dashboard/commit/a8c9353a5f63cd15dbb5e0bb5977528e5dfb48b6))
* use react zustand ([7bded0c](https://github.com/wattnet/wattnet-dashboard/commit/7bded0c95ed4b474b8402dee781d99b157578f3e))


### Bug Fixes

* code quality ([f23e330](https://github.com/wattnet/wattnet-dashboard/commit/f23e330adc5bfa4a23a63c1ac004c7991c4957e8))
* code quality ([661b221](https://github.com/wattnet/wattnet-dashboard/commit/661b2215ad7573477f20f02e7adc1d27d933e533))
* code quality ([8d60ee9](https://github.com/wattnet/wattnet-dashboard/commit/8d60ee9f4a1b6998e25bd988be1f9c386edac8b9))
* green score bug ([a5daec6](https://github.com/wattnet/wattnet-dashboard/commit/a5daec68f5732c472665ae475aebb36acb5358aa))
* set scope to operational when metric is green score ([c031f12](https://github.com/wattnet/wattnet-dashboard/commit/c031f128e5748f261ad88e544018113c96df7507))
* solve blinking page issue ([e93d259](https://github.com/wattnet/wattnet-dashboard/commit/e93d2596b0034f844f866b68f1af18872b40a2fa))

## [1.3.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.2.1...v1.3.0) (2026-04-16)


### Features

* add tooltips and improve colours ([e1704e4](https://github.com/wattnet/wattnet-dashboard/commit/e1704e4139cdf8488b9a8f212342030b8676eb5c))
* create segmented control component and add tooltips ([24ed27e](https://github.com/wattnet/wattnet-dashboard/commit/24ed27ea7b1da6c20f1f50a119f946c8b725f327))

## [1.2.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.1.0...v1.2.0) (2026-04-08)


### Features

* include footprint, impact and green score metrics ([40a9aff](https://github.com/wattnet/wattnet-dashboard/commit/40a9affabed6a12831cde83a8ec117dc85510afa))

## [1.1.0](https://github.com/wattnet/wattnet-dashboard/compare/v1.0.0...v1.1.0) (2026-03-30)


### Features

* show version number inside sidebar ([f4e2a64](https://github.com/wattnet/wattnet-dashboard/commit/f4e2a64d60006ee22d9a741eb6c943ef1ed38df0))

## 1.0.0 (2026-03-30)


### Features

* adapt legend to values accordingly ([4128f3c](https://github.com/wattnet/wattnet-dashboard/commit/4128f3c2abd00041f6bbddce8f4acb235765f0c5))
* add appprovider and dashboardlayout ([91a1212](https://github.com/wattnet/wattnet-dashboard/commit/91a1212dac5ee3585a196c6546da110e5a7fb071))
* add calendar ([b276eea](https://github.com/wattnet/wattnet-dashboard/commit/b276eeae33764e9f9cfbbb1af7c756b74190ca3c))
* add date selector and cache requests ([4a3461a](https://github.com/wattnet/wattnet-dashboard/commit/4a3461aa90ac7fc31231f2bc6bca2efd112ae048))
* add drawer ([1e632bb](https://github.com/wattnet/wattnet-dashboard/commit/1e632bbcfc5340ddd2838670fceba27954fd3a2b))
* add ephemeral token to prevent api calls  outside the dashboard ([bf190f9](https://github.com/wattnet/wattnet-dashboard/commit/bf190f922850cf5e597b4a068fbbca2228efcc32))
* add flow tracing parameter ([17f8602](https://github.com/wattnet/wattnet-dashboard/commit/17f8602b4a09526f0b16cc4da7520dd3303c2481))
* add footprint type selector ([0645879](https://github.com/wattnet/wattnet-dashboard/commit/0645879adebcfed60326c1b944424ca6d8435c4a))
* add Iceland to geojson map data ([fd8c749](https://github.com/wattnet/wattnet-dashboard/commit/fd8c7498321e9973e1844fa2bc69260b556734c1))
* add legend ([179e05b](https://github.com/wattnet/wattnet-dashboard/commit/179e05b4ab934a00fcb3e53da6b1683e3bf5bc31))
* add loader and use button to open calendar ([38c2904](https://github.com/wattnet/wattnet-dashboard/commit/38c2904073d81bd1e74f52961fd5b19930eca337))
* add logo and update README structure ([8bbb926](https://github.com/wattnet/wattnet-dashboard/commit/8bbb926922a9b10ca011b41f60dfbf8be1832eb3))
* add popup on zone hover ([a314d09](https://github.com/wattnet/wattnet-dashboard/commit/a314d093aab7e81f36c380b994a43c81f9c34f67))
* add scope selector ([1f28232](https://github.com/wattnet/wattnet-dashboard/commit/1f28232db1b672edcb32d8e4c1bc4009651ed3ed))
* add SidebarContent component with funding and options sections ([a88dff1](https://github.com/wattnet/wattnet-dashboard/commit/a88dff1413dd59e09053a554c00bb04a50e6aae9))
* add static carbon map ([14b634f](https://github.com/wattnet/wattnet-dashboard/commit/14b634f783f39d36f52a33309acc03f06f6b1f68))
* add translation service ([e940e2b](https://github.com/wattnet/wattnet-dashboard/commit/e940e2b6701426575f7cbca4debcbd1b85fbe3e0))
* add water carbon selector ([18b99c8](https://github.com/wattnet/wattnet-dashboard/commit/18b99c816d3677bfe42e11e34671258abe625e75))
* enhance map functionality and sidebar controls ([a6bb481](https://github.com/wattnet/wattnet-dashboard/commit/a6bb48197b10e4b571a524679174c79cdcdd4376))
* enhance mobile sidebar and map styles; refactor components for improved functionality ([4118a8d](https://github.com/wattnet/wattnet-dashboard/commit/4118a8dafedcf58319c18daf51da49a5eebf4ebf))
* fix ci/cd and add versioning ([f5e340d](https://github.com/wattnet/wattnet-dashboard/commit/f5e340db534c9d032b3b919a03ffa3cce979dc5e))
* initialize Angular web application with basic structure and configuration ([3d64a85](https://github.com/wattnet/wattnet-dashboard/commit/3d64a853035e8dbfe50a0ddc91c19397183455f6))
* manage token automatically from frontend ([4ca497f](https://github.com/wattnet/wattnet-dashboard/commit/4ca497f1c9254be51a4f604b439dcf99784d27d8))
* normalize dates to UTC ([10b74f2](https://github.com/wattnet/wattnet-dashboard/commit/10b74f2517d44373be6debb2bf138f75433ebb1b))
* refactor MapContainer for improved readability and functionality ([48e319d](https://github.com/wattnet/wattnet-dashboard/commit/48e319d301dd9c56b66c891c82070d475c660bfe))
* remove angular project ([9239bed](https://github.com/wattnet/wattnet-dashboard/commit/9239bed163ca90acd9c809413cf05b91948817aa))
* restructure sidebar and map components for improved UI consistency ([a7500cb](https://github.com/wattnet/wattnet-dashboard/commit/a7500cbfc020271660a9786c1cfb7bf538c57f28))
* update map ([e54c70d](https://github.com/wattnet/wattnet-dashboard/commit/e54c70d8cda00131abbc0c08ff020e1b328ecfb8))
* update map with new selectors ([9212487](https://github.com/wattnet/wattnet-dashboard/commit/9212487b40c82be93b70ab99fb074565605c9b08))
* update zone names and fix water colours and legend ([ccf025b](https://github.com/wattnet/wattnet-dashboard/commit/ccf025ba139f1a8adaa4fb6a72da018d60d579b7))
* use current date as default and limit zoom ([3024105](https://github.com/wattnet/wattnet-dashboard/commit/3024105721c7dfea9f4e3165b2adaaf1db7a7c19))
* use mui components ([3c9e700](https://github.com/wattnet/wattnet-dashboard/commit/3c9e700f4c10c21db3e7fc1a2732e585d166fded))


### Bug Fixes

* adjust carbon legend labels ([ce66417](https://github.com/wattnet/wattnet-dashboard/commit/ce66417503281fcca636bf6fbf55f465a8224d18))
* adjust water legend labels ([61dabd3](https://github.com/wattnet/wattnet-dashboard/commit/61dabd3530aec5d7736db140e094638a71e4d990))
* correct panel background color in Legend component ([cd49cef](https://github.com/wattnet/wattnet-dashboard/commit/cd49ceff02e3b54f1fae125d2ed0f69c8737f418))
* fill intervals that have an empty value and add global tag ([9e460ba](https://github.com/wattnet/wattnet-dashboard/commit/9e460ba902b5ce9c0af2d5fed4d2b2357da8a588))
* footprint timestamps ([358ed2e](https://github.com/wattnet/wattnet-dashboard/commit/358ed2ef14a317df444544d57cc42067174b3c53))
* global tag ([ea9ad1f](https://github.com/wattnet/wattnet-dashboard/commit/ea9ad1f536e16aa2c35a9c5dc78e8601649a3c96))
* map colours not rendering bug ([99864d0](https://github.com/wattnet/wattnet-dashboard/commit/99864d0cddaec0b2eb4b4fb06cf938d14d8db9d9))
* redo legend ([ac620f7](https://github.com/wattnet/wattnet-dashboard/commit/ac620f720c77c6ffaca89336a5eb007e900b8acd))
* update acknowledgements ([2c61652](https://github.com/wattnet/wattnet-dashboard/commit/2c6165284d1d961ee6c919ecbf783be74d7512a3))
* update global status tag ([01cb1c0](https://github.com/wattnet/wattnet-dashboard/commit/01cb1c011742addc0614416067b4a33d357bc8f0))
