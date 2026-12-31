# Changelog

## [0.3.4](https://github.com/cloetzi/weather-canada-mcp/compare/v0.3.3...v0.3.4) (2026-12-31)


### Bug Fixes

* **deps:** update Ruby and runtime dependencies ([#70](https://github.com/cloetzi/weather-canada-mcp/issues/70)) ([8ed297a](https://github.com/cloetzi/weather-canada-mcp/commit/8ed297aa8c5739048ae841fb93e139ae1ddea47a))

## [0.3.3](https://github.com/cloetzi/weather-canada-mcp/compare/v0.3.2...v0.3.3) (2026-12-25)


### Bug Fixes

* **deps:** lock file maintenance ([#52](https://github.com/cloetzi/weather-canada-mcp/issues/52)) ([e8fe2dd](https://github.com/cloetzi/weather-canada-mcp/commit/e8fe2dd4544a92b48435fee3caa5ec86f76f99a7))
* handle Zip::EntrySizeError from rubyzip &gt;= 3.8 ([#55](https://github.com/cloetzi/weather-canada-mcp/issues/55)) ([9ca0b85](https://github.com/cloetzi/weather-canada-mcp/commit/9ca0b8593ffbf2081f7104758a8befa7040398cf))

## [0.3.2](https://github.com/cloetzi/weather-canada-mcp/compare/v0.3.1...v0.3.2) (2026-12-07)


### Bug Fixes

* **deps:** lock file maintenance ([#46](https://github.com/cloetzi/weather-canada-mcp/issues/46)) ([a8c3ef1](https://github.com/cloetzi/weather-canada-mcp/commit/a8c3ef1472f4843c6ad487671269832bdb71b210))
* **deps:** update ruby:4.0.10-alpine3.24 docker digest to 9d34167 ([#43](https://github.com/cloetzi/weather-canada-mcp/issues/43)) ([6f5b3d8](https://github.com/cloetzi/weather-canada-mcp/commit/6f5b3d8dfccf04893caa23cf0ee1aa441ec71ce0))

## [0.3.1](https://github.com/cloetzi/weather-canada-mcp/compare/v0.3.0...v0.3.1) (2026-11-21)


### Bug Fixes

* **deps:** lock file maintenance ([#31](https://github.com/cloetzi/weather-canada-mcp/issues/31)) ([8f563c1](https://github.com/cloetzi/weather-canada-mcp/commit/8f563c110cc4fbafb08767cd38a33764a814baba))
* **deps:** update dependency ruby to v4.0.10 ([#38](https://github.com/cloetzi/weather-canada-mcp/issues/38)) ([0a69c88](https://github.com/cloetzi/weather-canada-mcp/commit/0a69c88f79036335b6de5c9f91c322413182f22a))

## [0.3.0](https://github.com/cloetzi/weather-canada-mcp/compare/v0.2.1...v0.3.0) (2026-11-16)


### Features

* add the model ground elevation and an elevation_m input to get_snow_outlook ([#34](https://github.com/cloetzi/weather-canada-mcp/issues/34)) ([9f673fb](https://github.com/cloetzi/weather-canada-mcp/commit/9f673fb8997a045c887c89942044ac295d1f1aa3))
* limit get_river_conditions to gauges on a river named as the location ([#33](https://github.com/cloetzi/weather-canada-mcp/issues/33)) ([7e8f11b](https://github.com/cloetzi/weather-canada-mcp/commit/7e8f11bc7067a64a7c3b9df681f0320652165224))
* link each marine area to its own weather.gc.ca page and give warnings a category ([#35](https://github.com/cloetzi/weather-canada-mcp/issues/35)) ([68b8469](https://github.com/cloetzi/weather-canada-mcp/commit/68b84696d12d9423a317df974c480b2da572cfa2))
* note the age of a stale forecast report and that river and AQHI data are preliminary ([#36](https://github.com/cloetzi/weather-canada-mcp/issues/36)) ([9e31584](https://github.com/cloetzi/weather-canada-mcp/commit/9e31584f0e612b2c3ca94ccb3112f5a0f353baeb))


### Bug Fixes

* include forecast-only AQHI locations in get_air_quality ([#32](https://github.com/cloetzi/weather-canada-mcp/issues/32)) ([9370efa](https://github.com/cloetzi/weather-canada-mcp/commit/9370efa32282f3ec1f674c55901f483f5c8d9fcf))
* rank a settlement before the province of the same name and add Quebec City aliases ([#28](https://github.com/cloetzi/weather-canada-mcp/issues/28)) ([e06637e](https://github.com/cloetzi/weather-canada-mcp/commit/e06637e7ce88e8e85ac5749e0c82149fa03e5ba7))
* use the new UTC offsets of BC, Alberta, western NWT and Manitoba ([#27](https://github.com/cloetzi/weather-canada-mcp/issues/27)) ([8b8a224](https://github.com/cloetzi/weather-canada-mcp/commit/8b8a224a98ee4abcdf64ac2bc58afd69b1cd35c2))

## [0.2.1](https://github.com/cloetzi/weather-canada-mcp/compare/v0.2.0...v0.2.1) (2026-11-15)


### Bug Fixes

* build the image after a release bumps the version ([#24](https://github.com/cloetzi/weather-canada-mcp/issues/24)) ([863a659](https://github.com/cloetzi/weather-canada-mcp/commit/863a659ee5d7fde93162e7218c9afc0747d11fcd))

## [0.2.0](https://github.com/cloetzi/weather-canada-mcp/compare/v0.1.0...v0.2.0) (2026-11-15)


### ⚠ BREAKING CHANGES

* settle the public contract (vocabulary, local times, lang, include_image) ([#16](https://github.com/cloetzi/weather-canada-mcp/issues/16))
* rename module to WeatherCanadaMCP, shorten Avalanche env vars, drop datamart upstream ([#12](https://github.com/cloetzi/weather-canada-mcp/issues/12))

### Features

* add get_current_observations, get_river_conditions and get_air_quality (M2) ([#3](https://github.com/cloetzi/weather-canada-mcp/issues/3)) ([b7e7de5](https://github.com/cloetzi/weather-canada-mcp/commit/b7e7de52170a1e19707de5e18d6cb5507540d447))
* add snow outlook, marine forecast, climate context and radar map tools (M3) ([#6](https://github.com/cloetzi/weather-canada-mcp/issues/6)) ([409091f](https://github.com/cloetzi/weather-canada-mcp/commit/409091f8b7b5aa36f337dd8dda378b600f5aee3d))
* M1 skeleton with find_location, get_forecast and get_alerts ([#1](https://github.com/cloetzi/weather-canada-mcp/issues/1)) ([35802a2](https://github.com/cloetzi/weather-canada-mcp/commit/35802a2e4ca40afdf864f83b3f778f493a90c799))
* opt-in Avalanche Canada forecasts, mountain weather stations and field reports ([#5](https://github.com/cloetzi/weather-canada-mcp/issues/5)) ([e1ca524](https://github.com/cloetzi/weather-canada-mcp/commit/e1ca52488a2e3726c4280abe8c745c94ae253af6))
* per-provider rate limits, call deadline, bounded caches ([#17](https://github.com/cloetzi/weather-canada-mcp/issues/17)) ([67a6b6d](https://github.com/cloetzi/weather-canada-mcp/commit/67a6b6d02fb3078528b921c0406e5407b4103934))
* settle the public contract (vocabulary, local times, lang, include_image) ([#16](https://github.com/cloetzi/weather-canada-mcp/issues/16)) ([04e5173](https://github.com/cloetzi/weather-canada-mcp/commit/04e517351c2d29af201a62ced81507776719b637))
* shorter tool descriptions, snow estimate in cm and output schemas ([#21](https://github.com/cloetzi/weather-canada-mcp/issues/21)) ([133ad91](https://github.com/cloetzi/weather-canada-mcp/commit/133ad91a59e43895742c7085b765149f5b134694))
* stale-if-error, stdio warm-up and upstream debug logging ([#20](https://github.com/cloetzi/weather-canada-mcp/issues/20)) ([0cff27f](https://github.com/cloetzi/weather-canada-mcp/commit/0cff27facde977b1a5efbdd12776468d7e2c94ea))


### Bug Fixes

* check count arguments the same way in every tool ([#8](https://github.com/cloetzi/weather-canada-mcp/issues/8)) ([b211907](https://github.com/cloetzi/weather-canada-mcp/commit/b211907922e92ccdf110d4c3650269ffb4d1d50c))
* let a request wait for its rate slot until its call's deadline ([#22](https://github.com/cloetzi/weather-canada-mcp/issues/22)) ([8ec2fbf](https://github.com/cloetzi/weather-canada-mcp/commit/8ec2fbf5eae82b026c5ce879ceefaf717ffee3d2))


### Code Refactoring

* rename module to WeatherCanadaMCP, shorten Avalanche env vars, drop datamart upstream ([#12](https://github.com/cloetzi/weather-canada-mcp/issues/12)) ([d63a81e](https://github.com/cloetzi/weather-canada-mcp/commit/d63a81ef2121abd24261f8aa8614cec5bf34f14b))
