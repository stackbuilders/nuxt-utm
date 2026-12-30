# Changelog

## v0.6.0

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.5.1...v0.6.0)

### ⚠️ Type changes

- `utm:before-track` hooks now receive the module's own route and query types instead of the ones from `vue-router`, so they stay typed in Nuxt 5 apps that don't install `vue-router`. `context.route` no longer declares `matched` or `redirectedFrom`; a TypeScript hook that reads either one needs a cast. What the hook receives at runtime is unchanged ([#291](https://github.com/stackbuilders/nuxt-utm/pull/291))

### 🚀 Enhancements

- **types:** Export `TrackedRoute`, `TrackedQuery` and `TrackedQueryValue` ([#291](https://github.com/stackbuilders/nuxt-utm/pull/291))

### 🩹 Fixes

- **types:** Declare route types so apps without vue-router keep typed hooks ([#291](https://github.com/stackbuilders/nuxt-utm/pull/291))
- **deps:** Update vulnerable vite, domutils, semver and postcss-selector-parser ([#292](https://github.com/stackbuilders/nuxt-utm/pull/292))
- **deps:** Update node-forge to 1.5.0 ([#295](https://github.com/stackbuilders/nuxt-utm/pull/295))
- **deps:** Update minimatch and tar to patched releases ([#296](https://github.com/stackbuilders/nuxt-utm/pull/296))

### ✅ Tests

- **compatibility:** Install vue-router and nitro for Nuxt 5 ([#290](https://github.com/stackbuilders/nuxt-utm/pull/290))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.5.1

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.5.0...v0.5.1)

### 🩹 Fixes

- **deps:** Update vulnerable transitive dev dependencies ([#287](https://github.com/stackbuilders/nuxt-utm/pull/287))
- **deps:** Override tar and css-what to patched majors ([#288](https://github.com/stackbuilders/nuxt-utm/pull/288))

### 🏡 Chore

- **deps-dev:** Bump nuxt from 4.6.3 to 4.6.4 ([#270](https://github.com/stackbuilders/nuxt-utm/pull/270))
- **deps-dev:** Bump @nuxt/schema from 4.6.3 to 4.6.4 ([#274](https://github.com/stackbuilders/nuxt-utm/pull/274))
- **deps-dev:** Bump vue from 3.5.44 to 3.5.45 ([#273](https://github.com/stackbuilders/nuxt-utm/pull/273))
- **deps-dev:** Bump eslint from 10.13.0 to 10.14.0 ([#275](https://github.com/stackbuilders/nuxt-utm/pull/275))
- **deps-dev:** Bump prettier from 3.9.10 to 3.10.1 ([#280](https://github.com/stackbuilders/nuxt-utm/pull/280))
- **deps-dev:** Bump vue-router from 5.4.0 to 5.5.0 ([#279](https://github.com/stackbuilders/nuxt-utm/pull/279))
- **deps-dev:** Bump @nuxt/module-builder from 1.0.3 to 1.0.4 ([#278](https://github.com/stackbuilders/nuxt-utm/pull/278))
- **deps-dev:** Bump the vitest group across 1 directory with 2 updates ([#277](https://github.com/stackbuilders/nuxt-utm/pull/277))
- **deps-dev:** Bump the playwright group across 1 directory with 2 updates ([#276](https://github.com/stackbuilders/nuxt-utm/pull/276))
- **deps-dev:** Bump the playwright group across 1 directory with 2 updates ([#281](https://github.com/stackbuilders/nuxt-utm/pull/281))
- **deps-dev:** Bump vue-router from 5.5.0 to 5.5.3 ([#283](https://github.com/stackbuilders/nuxt-utm/pull/283))
- **deps-dev:** Bump @types/node from 26.6.6 to 26.6.11 ([#285](https://github.com/stackbuilders/nuxt-utm/pull/285))
- **deps-dev:** Bump the vitest group across 1 directory with 2 updates ([#282](https://github.com/stackbuilders/nuxt-utm/pull/282))
- **deps-dev:** Bump eslint-config-prettier from 10.1.8 to 10.1.9 ([#284](https://github.com/stackbuilders/nuxt-utm/pull/284))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.5.0

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.4.0...v0.5.0)

### ⚠️ Behavior changes

- When an app starts with tracking disabled, `enableTracking()` now also records the page the visitor landed on in the current page load, timestamped when they arrived, before the current page. Hooks run for it when tracking is enabled, so a `utm:before-track` consent check still decides whether it is saved. Set `captureLandingOnEnable: false` to record only the current page. Apps that keep tracking enabled are unaffected ([#237](https://github.com/stackbuilders/nuxt-utm/pull/237))
- A query parameter repeated in the URL now stores its first nonempty value instead of all values joined by commas: `?utm_source=google&utm_source=google` saves `google`, not `google,google`. A parameter whose repeats are all empty no longer counts as a campaign. Entries saved earlier keep their values ([#230](https://github.com/stackbuilders/nuxt-utm/pull/230))
- When a client middleware redirects during the first page load, the entry records the URL the visitor opened, with its campaign parameters, instead of the redirect target ([#228](https://github.com/stackbuilders/nuxt-utm/pull/228))
- Apps without a `pages/` directory that enable `trackOnRouteChange` now record client-side navigations, so their history can hold more entries than before ([#235](https://github.com/stackbuilders/nuxt-utm/pull/235))

### 🚀 Enhancements

- Record the landing campaign when tracking is enabled after navigation ([#237](https://github.com/stackbuilders/nuxt-utm/pull/237))
- Add persistTrackingPreference to let a consent tool own the tracking choice ([#239](https://github.com/stackbuilders/nuxt-utm/pull/239))

### 🔥 Performance

- Import Nuxt helpers from #imports and keep history in a shallow ref ([#229](https://github.com/stackbuilders/nuxt-utm/pull/229))

### 🩹 Fixes

- Record the visited landing URL while prerendered pages hydrate ([#228](https://github.com/stackbuilders/nuxt-utm/pull/228))
- Save the first nonempty value of a repeated query parameter ([#230](https://github.com/stackbuilders/nuxt-utm/pull/230))
- **playground:** Render stored tracking state only in the browser ([#234](https://github.com/stackbuilders/nuxt-utm/pull/234))
- Record client navigations in apps without pages ([#235](https://github.com/stackbuilders/nuxt-utm/pull/235))
- **deps:** Resolve glob 14 and minimatch 11 for the consumers that support them ([#268](https://github.com/stackbuilders/nuxt-utm/pull/268))

### 📖 Documentation

- Describe stored data, consent, and storage limits ([#231](https://github.com/stackbuilders/nuxt-utm/pull/231))
- Add recipes for Google click IDs and form field services ([#232](https://github.com/stackbuilders/nuxt-utm/pull/232))
- State the supported Node.js versions and tested Nuxt releases ([#236](https://github.com/stackbuilders/nuxt-utm/pull/236))
- Add a security policy for private vulnerability reports ([#249](https://github.com/stackbuilders/nuxt-utm/pull/249))

### 🏡 Chore

- Add a test coverage report ([#233](https://github.com/stackbuilders/nuxt-utm/pull/233))
- **deps-dev:** Bump the playwright group across 1 directory with 2 updates ([#240](https://github.com/stackbuilders/nuxt-utm/pull/240))
- **deps-dev:** Bump eslint from 10.11.0 to 10.12.0 ([#243](https://github.com/stackbuilders/nuxt-utm/pull/243))
- **deps-dev:** Bump @types/node from 26.6.4 to 26.6.5 ([#242](https://github.com/stackbuilders/nuxt-utm/pull/242))
- **deps-dev:** Bump vue from 3.5.43 to 3.5.44 ([#244](https://github.com/stackbuilders/nuxt-utm/pull/244))
- **deps-dev:** Bump the vitest group across 1 directory with 2 updates ([#241](https://github.com/stackbuilders/nuxt-utm/pull/241))
- Remove the unapplied repository settings file ([#257](https://github.com/stackbuilders/nuxt-utm/pull/257))
- **deps-dev:** Bump the playwright group across 1 directory with 2 updates ([#252](https://github.com/stackbuilders/nuxt-utm/pull/252))
- **deps-dev:** Bump @nuxt/schema from 4.5.2 to 4.6.1 ([#254](https://github.com/stackbuilders/nuxt-utm/pull/254))
- **deps-dev:** Bump vue-tsc from 3.3.12 to 3.3.13 ([#253](https://github.com/stackbuilders/nuxt-utm/pull/253))
- **deps-dev:** Bump @nuxt/test-utils from 4.3.3 to 4.3.4 ([#255](https://github.com/stackbuilders/nuxt-utm/pull/255))
- **deps-dev:** Bump eslint from 10.12.0 to 10.13.0 ([#261](https://github.com/stackbuilders/nuxt-utm/pull/261))
- **deps-dev:** Bump vue-router from 5.3.1 to 5.4.0 ([#260](https://github.com/stackbuilders/nuxt-utm/pull/260))
- **deps-dev:** Bump @nuxt/schema from 4.6.1 to 4.6.2 ([#262](https://github.com/stackbuilders/nuxt-utm/pull/262))
- **deps-dev:** Bump prettier from 3.9.9 to 3.9.10 ([#263](https://github.com/stackbuilders/nuxt-utm/pull/263))
- **deps-dev:** Bump vue-tsc from 3.3.13 to 3.3.14 ([#265](https://github.com/stackbuilders/nuxt-utm/pull/265))
- **deps-dev:** Bump @types/node from 26.6.5 to 26.6.6 ([#266](https://github.com/stackbuilders/nuxt-utm/pull/266))
- **deps-dev:** Bump @nuxt/schema from 4.6.2 to 4.6.3 ([#264](https://github.com/stackbuilders/nuxt-utm/pull/264))

### 🤖 CI

- Check the published types with TypeScript 6 and 7 ([#238](https://github.com/stackbuilders/nuxt-utm/pull/238))
- Re-run Dependabot CI once lockfile packages pass the release age ([#248](https://github.com/stackbuilders/nuxt-utm/pull/248))
- Lock workflow action dependencies and track them with Dependabot ([#250](https://github.com/stackbuilders/nuxt-utm/pull/250))
- Run Dependabot auto-merge on pull_request events ([#258](https://github.com/stackbuilders/nuxt-utm/pull/258))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.4.0

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.3.1...v0.4.0)

### ⚠️ Behavior changes

- A visit tagged only with `utm_id`, `utm_source_platform`, `utm_creative_format`, `utm_marketing_tactic`, `gad_campaignid`, `gbraid`, `wbraid`, or `dclid` now counts as a campaign visit. It is saved even with `captureWithoutCampaign: false` and can become first or last touch. Entries store these values in `utmParams` and `gclidParams`, so an API that rejects unknown keys in `getAttribution()` payloads needs to accept them ([#223](https://github.com/stackbuilders/nuxt-utm/pull/223))
- New session IDs are 32 hexadecimal characters instead of up to 13 base-36 characters. A tab that already has a session ID keeps it, so history can hold both formats ([#222](https://github.com/stackbuilders/nuxt-utm/pull/222))

### 🚀 Enhancements

- Capture GA4 campaign parameters and Google click IDs used on iOS and Display & Video 360 ([#223](https://github.com/stackbuilders/nuxt-utm/pull/223))
- Capture click IDs from other ad platforms with the clickParams option ([#224](https://github.com/stackbuilders/nuxt-utm/pull/224))
- Suggest known ad platform click IDs and warn about miscased names ([#226](https://github.com/stackbuilders/nuxt-utm/pull/226))

### 🩹 Fixes

- **deps:** Refresh transitive dependencies to patched releases ([#215](https://github.com/stackbuilders/nuxt-utm/pull/215))
- Generate session IDs from 128 cryptographically random bits ([#222](https://github.com/stackbuilders/nuxt-utm/pull/222))
- Capture the router's current route when pages call capture during navigation ([#221](https://github.com/stackbuilders/nuxt-utm/pull/221))

### 📖 Documentation

- Describe release notes for behavior changes and the tokenless publish workflow ([#225](https://github.com/stackbuilders/nuxt-utm/pull/225))

### 🏡 Chore

- **deps-dev:** Bump vitest from 5.0.0 to 5.0.3 ([#217](https://github.com/stackbuilders/nuxt-utm/pull/217))
- Remove package manager settings the toolchain ignores ([#219](https://github.com/stackbuilders/nuxt-utm/pull/219))

### ✅ Tests

- Consolidate utm helper tests into one suite ([#218](https://github.com/stackbuilders/nuxt-utm/pull/218))

### 🤖 CI

- Update playwright packages together in dependabot ([#214](https://github.com/stackbuilders/nuxt-utm/pull/214))
- Publish to npm through trusted publishing ([#216](https://github.com/stackbuilders/nuxt-utm/pull/216))
- Make Prettier the only formatter and check formatting in CI ([#220](https://github.com/stackbuilders/nuxt-utm/pull/220))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.3.1

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.3.0...v0.3.1)

### 🚀 Enhancements

- Enable the module on Nuxt 5 and later instead of disabling it as incompatible ([#211](https://github.com/stackbuilders/nuxt-utm/pull/211))

### 🏡 Chore

- **deps-dev:** Bump @types/node from 26.2.0 to 26.4.0 ([#191](https://github.com/stackbuilders/nuxt-utm/pull/191))
- **deps-dev:** Bump @nuxt/test-utils from 4.1.0 to 4.2.0 ([#192](https://github.com/stackbuilders/nuxt-utm/pull/192))
- **deps-dev:** Bump vue from 3.5.41 to 3.5.42 ([#195](https://github.com/stackbuilders/nuxt-utm/pull/195))
- **deps-dev:** Bump vue-tsc from 3.3.8 to 3.3.11 ([#193](https://github.com/stackbuilders/nuxt-utm/pull/193))
- **deps-dev:** Bump vue-router from 5.3.0 to 5.3.1 ([#194](https://github.com/stackbuilders/nuxt-utm/pull/194))
- **deps-dev:** Bump @types/node from 26.4.0 to 26.4.1 ([#196](https://github.com/stackbuilders/nuxt-utm/pull/196))
- **deps-dev:** Bump eslint from 10.9.1 to 10.10.0 ([#197](https://github.com/stackbuilders/nuxt-utm/pull/197))
- **deps-dev:** Bump @nuxt/test-utils from 4.2.0 to 4.3.2 ([#198](https://github.com/stackbuilders/nuxt-utm/pull/198))
- **deps-dev:** Bump vue from 3.5.42 to 3.5.43 ([#200](https://github.com/stackbuilders/nuxt-utm/pull/200))
- **deps-dev:** Bump playwright from 1.62.1 to 1.63.0 ([#201](https://github.com/stackbuilders/nuxt-utm/pull/201))
- **deps-dev:** Bump @types/node from 26.4.1 to 26.5.1 ([#199](https://github.com/stackbuilders/nuxt-utm/pull/199))
- **deps-dev:** Bump hookable from 6.1.1 to 6.1.2 ([#202](https://github.com/stackbuilders/nuxt-utm/pull/202))
- **deps-dev:** Bump playwright-core from 1.62.1 to 1.63.0 ([#205](https://github.com/stackbuilders/nuxt-utm/pull/205))
- **deps-dev:** Bump @types/node from 26.5.1 to 26.6.1 ([#203](https://github.com/stackbuilders/nuxt-utm/pull/203))
- **deps-dev:** Bump prettier from 3.9.6 to 3.9.9 ([#204](https://github.com/stackbuilders/nuxt-utm/pull/204))
- **deps-dev:** Bump eslint from 10.10.0 to 10.11.0 ([#207](https://github.com/stackbuilders/nuxt-utm/pull/207))
- **deps-dev:** Bump vue-tsc from 3.3.11 to 3.3.12 ([#208](https://github.com/stackbuilders/nuxt-utm/pull/208))
- **deps-dev:** Bump vitest from 4.1.11 to 5.0.0 ([#209](https://github.com/stackbuilders/nuxt-utm/pull/209))
- **deps-dev:** Bump @types/node from 26.6.1 to 26.6.4 ([#210](https://github.com/stackbuilders/nuxt-utm/pull/210))
- **deps-dev:** Bump @nuxt/test-utils from 4.3.2 to 4.3.3 ([#206](https://github.com/stackbuilders/nuxt-utm/pull/206))
- Describe the package by its lead attribution use case ([#212](https://github.com/stackbuilders/nuxt-utm/pull/212))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.3.0

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.15...v0.3.0)

### 🚀 Enhancements

- Add `capture()` and `getAttribution()` to prepare first-touch, last-touch, and retained visit history for form submissions ([#182](https://github.com/stackbuilders/nuxt-utm/pull/182))
- Add `maxAge` and `maxEntries` retention controls, optional route-change tracking, and campaign-only capture ([#182](https://github.com/stackbuilders/nuxt-utm/pull/182))

### 🩹 Fixes

- **deps:** Resolve dependency security alerts ([#179](https://github.com/stackbuilders/nuxt-utm/pull/179))
- Publish complete module types ([ea5af74](https://github.com/stackbuilders/nuxt-utm/commit/ea5af74))
- Preserve tracking controls across pending hooks ([f2dfcc4](https://github.com/stackbuilders/nuxt-utm/commit/f2dfcc4))

### 📦 Build

- Use pnpm for the module and playground ([98e489a](https://github.com/stackbuilders/nuxt-utm/commit/98e489a))

### 🏡 Chore

- **deps-dev:** Bump nuxt from 4.4.6 to 4.4.7 ([#132](https://github.com/stackbuilders/nuxt-utm/pull/132))
- **deps-dev:** Bump nuxt from 4.4.6 to 4.4.7 in /playground ([#129](https://github.com/stackbuilders/nuxt-utm/pull/129))
- **deps-dev:** Bump @nuxt/devtools from 3.2.4 to 3.3.1 ([#145](https://github.com/stackbuilders/nuxt-utm/pull/145))
- **deps-dev:** Bump nuxt from 4.4.7 to 4.5.1 in /playground ([#146](https://github.com/stackbuilders/nuxt-utm/pull/146))
- Automate safe Dependabot updates ([#148](https://github.com/stackbuilders/nuxt-utm/pull/148))
- **deps-dev:** Bump playwright from 1.57.0 to 1.62.0 ([#151](https://github.com/stackbuilders/nuxt-utm/pull/151))
- **deps-dev:** Bump @nuxt/eslint-config from 1.15.2 to 1.16.0 ([#152](https://github.com/stackbuilders/nuxt-utm/pull/152))
- **deps-dev:** Bump @nuxt/eslint from 1.15.2 to 1.16.0 ([#154](https://github.com/stackbuilders/nuxt-utm/pull/154))
- Test maintained Node.js releases ([#149](https://github.com/stackbuilders/nuxt-utm/pull/149))
- Harden Dependabot auto-merge ([#155](https://github.com/stackbuilders/nuxt-utm/pull/155))
- Auto-merge Dependabot updates after CI ([#156](https://github.com/stackbuilders/nuxt-utm/pull/156))
- **deps-dev:** Bump eslint from 9.39.4 to 10.7.0 ([#150](https://github.com/stackbuilders/nuxt-utm/pull/150))
- Simplify Dependabot auto-merge ([#157](https://github.com/stackbuilders/nuxt-utm/pull/157))
- **deps-dev:** Bump nuxt from 4.4.7 to 4.5.1 ([#144](https://github.com/stackbuilders/nuxt-utm/pull/144))
- **deps-dev:** Bump @nuxt/schema from 4.4.7 to 4.5.1 ([#158](https://github.com/stackbuilders/nuxt-utm/pull/158))
- **deps-dev:** Bump prettier from 3.8.3 to 3.9.6 ([#159](https://github.com/stackbuilders/nuxt-utm/pull/159))
- **deps-dev:** Bump vitest from 4.1.5 to 4.1.10 ([#160](https://github.com/stackbuilders/nuxt-utm/pull/160))
- **deps-dev:** Bump playwright from 1.62.0 to 1.62.1 ([#161](https://github.com/stackbuilders/nuxt-utm/pull/161))
- **deps-dev:** Bump eslint-plugin-prettier from 5.5.5 to 5.5.6 ([#163](https://github.com/stackbuilders/nuxt-utm/pull/163))
- **deps-dev:** Bump eslint from 10.7.0 to 10.8.0 ([#166](https://github.com/stackbuilders/nuxt-utm/pull/166))
- **deps-dev:** Bump @nuxt/devtools from 3.3.1 to 3.4.1 ([#164](https://github.com/stackbuilders/nuxt-utm/pull/164))
- **deps-dev:** Bump @nuxt/eslint-config from 1.16.0 to 1.17.0 ([#165](https://github.com/stackbuilders/nuxt-utm/pull/165))
- **deps-dev:** Bump vue-tsc from 2.2.12 to 3.3.8 ([#167](https://github.com/stackbuilders/nuxt-utm/pull/167))
- **deps-dev:** Bump eslint from 10.8.0 to 10.8.1 ([#170](https://github.com/stackbuilders/nuxt-utm/pull/170))
- **deps-dev:** Bump @nuxt/eslint from 1.16.0 to 1.17.0 ([#169](https://github.com/stackbuilders/nuxt-utm/pull/169))
- **deps-dev:** Bump vitest from 4.1.10 to 4.1.11 ([#168](https://github.com/stackbuilders/nuxt-utm/pull/168))
- **deps-dev:** Bump @nuxt/test-utils from 4.0.3 to 4.1.0 ([#171](https://github.com/stackbuilders/nuxt-utm/pull/171))
- **deps-dev:** Bump eslint from 10.8.1 to 10.9.0 ([#173](https://github.com/stackbuilders/nuxt-utm/pull/173))
- **deps-dev:** Bump @nuxt/devtools from 3.4.1 to 3.4.2 ([#174](https://github.com/stackbuilders/nuxt-utm/pull/174))
- **deps-dev:** Bump typescript from 5.8.3 to 5.9.3 ([#172](https://github.com/stackbuilders/nuxt-utm/pull/172))
- **deps-dev:** Bump playwright-core from 1.57.0 to 1.62.1 ([#162](https://github.com/stackbuilders/nuxt-utm/pull/162))
- **deps-dev:** Bump @nuxt/module-builder from 1.0.2 to 1.0.3 ([#186](https://github.com/stackbuilders/nuxt-utm/pull/186))
- **deps-dev:** Bump vue-router from 5.2.0 to 5.3.0 ([5fff2dd](https://github.com/stackbuilders/nuxt-utm/commit/5fff2dd))
- **deps-dev:** Bump nuxt from 4.5.1 to 4.5.2 ([06faa9a](https://github.com/stackbuilders/nuxt-utm/commit/06faa9a))
- **deps-dev:** Bump @types/node from 25.9.6 to 26.2.0 ([c351fb5](https://github.com/stackbuilders/nuxt-utm/commit/c351fb5))
- **deps-dev:** Bump eslint from 10.9.0 to 10.9.1 ([0ea6332](https://github.com/stackbuilders/nuxt-utm/commit/0ea6332))

### ✅ Tests

- Verify packed module on Nuxt static sites ([f584dd7](https://github.com/stackbuilders/nuxt-utm/commit/f584dd7))

### 🤖 CI

- Install matching Playwright browser ([#178](https://github.com/stackbuilders/nuxt-utm/pull/178))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.2.15

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.14...v0.2.15)

### 🏡 Chore

- **deps-dev:** Bump nuxt from 4.4.4 to 4.4.6 ([#124](https://github.com/stackbuilders/nuxt-utm/pull/124))
- **deps-dev:** Bump nuxt from 4.4.4 to 4.4.6 in /playground ([#125](https://github.com/stackbuilders/nuxt-utm/pull/125))

## v0.2.14

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.13...v0.2.14)

## v0.2.13

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.12...v0.2.13)

### 🩹 Fixes

- Add npm publish to release-on-merge workflow ([#93](https://github.com/stackbuilders/nuxt-utm/pull/93))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.2.12

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.10...v0.2.12)

### 🚀 Enhancements

- Add Nuxt 4 compatibility ([#52](https://github.com/stackbuilders/nuxt-utm/pull/52))
- Add runtime tracking control with privacy features ([#54](https://github.com/stackbuilders/nuxt-utm/pull/54))
- Add release-on-merge workflow for protected branches ([#91](https://github.com/stackbuilders/nuxt-utm/pull/91))

### 🩹 Fixes

- Npm pre-pack build by removing the clj requiredment ([#51](https://github.com/stackbuilders/nuxt-utm/pull/51))
- **deps:** Address open security vulnerabilities ([#71](https://github.com/stackbuilders/nuxt-utm/pull/71))

### 🏡 Chore

- **deps-dev:** Bump nuxt from 4.0.3 to 4.1.0 ([#65](https://github.com/stackbuilders/nuxt-utm/pull/65))
- **deps-dev:** Bump nuxt from 4.0.3 to 4.1.0 in /playground ([#57](https://github.com/stackbuilders/nuxt-utm/pull/57))
- **deps-dev:** Bump playwright from 1.52.0 to 1.57.0 ([#58](https://github.com/stackbuilders/nuxt-utm/pull/58))
- **release:** V0.2.11 ([#90](https://github.com/stackbuilders/nuxt-utm/pull/90))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.2.11

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.10...v0.2.11)

### 🚀 Enhancements

- Add Nuxt 4 compatibility ([#52](https://github.com/stackbuilders/nuxt-utm/pull/52))
- Add runtime tracking control with privacy features ([#54](https://github.com/stackbuilders/nuxt-utm/pull/54))

### 🩹 Fixes

- Npm pre-pack build by removing the clj requiredment ([#51](https://github.com/stackbuilders/nuxt-utm/pull/51))
- **deps:** Address open security vulnerabilities ([#71](https://github.com/stackbuilders/nuxt-utm/pull/71))

### 🏡 Chore

- **deps-dev:** Bump nuxt from 4.0.3 to 4.1.0 ([#65](https://github.com/stackbuilders/nuxt-utm/pull/65))
- **deps-dev:** Bump nuxt from 4.0.3 to 4.1.0 in /playground ([#57](https://github.com/stackbuilders/nuxt-utm/pull/57))
- **deps-dev:** Bump playwright from 1.52.0 to 1.57.0 ([#58](https://github.com/stackbuilders/nuxt-utm/pull/58))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))

## v0.2.10

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.7...v0.2.10)

### 🩹 Fixes

- Address security vulnerabilities and upgrade Nuxt to v3.17.2 ([#49](https://github.com/stackbuilders/nuxt-utm/pull/49))
- Npm pre-pack build by removing the clj requiredment ([954122b](https://github.com/stackbuilders/nuxt-utm/commit/954122b))

### 🏡 Chore

- **release:** V0.2.8 ([0d0e1e3](https://github.com/stackbuilders/nuxt-utm/commit/0d0e1e3))
- **release:** V0.2.9 ([2e827c2](https://github.com/stackbuilders/nuxt-utm/commit/2e827c2))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))
- Luis David Barrera Díaz <hakenprog@gmail.com>

## v0.2.9

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.7...v0.2.9)

### 🩹 Fixes

- Address security vulnerabilities and upgrade Nuxt to v3.17.2 ([#49](https://github.com/stackbuilders/nuxt-utm/pull/49))
- Npm pre-pack build by removing the clj requiredment ([954122b](https://github.com/stackbuilders/nuxt-utm/commit/954122b))

### 🏡 Chore

- **release:** V0.2.8 ([0d0e1e3](https://github.com/stackbuilders/nuxt-utm/commit/0d0e1e3))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))
- Luis David Barrera Díaz <hakenprog@gmail.com>

## v0.2.8

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.7...v0.2.8)

### 🩹 Fixes

- Address security vulnerabilities and upgrade Nuxt to v3.17.2 ([#49](https://github.com/stackbuilders/nuxt-utm/pull/49))
- Npm pre-pack build by removing the clj requiredment ([954122b](https://github.com/stackbuilders/nuxt-utm/commit/954122b))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](https://github.com/sadjow))
- Luis David Barrera Díaz <hakenprog@gmail.com>

## v0.2.7

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.6...v0.2.7)

### 🚀 Enhancements

- Track visits even when UTM parameters are absent ([#47](https://github.com/stackbuilders/nuxt-utm/pull/47))

### 🏡 Chore

- **release:** V0.2.6 ([80fcf1b](https://github.com/stackbuilders/nuxt-utm/commit/80fcf1b))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](http://github.com/sadjow))

## v0.2.6

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.5...v0.2.6)

## v0.2.5

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.3...v0.2.5)

### 🏡 Chore

- **CI:** Create workflow to release to NPM ([#40](https://github.com/stackbuilders/nuxt-utm/pull/40))
- **CI:** Remove yarn publish and use npm publish instead ([5b33b32](https://github.com/stackbuilders/nuxt-utm/commit/5b33b32))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](http://github.com/sadjow))

## v0.2.4

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.2.3...v0.2.4)

## v0.2.2

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.1.5...v0.2.2)

### 🚀 Enhancements

- **ci:** Add yarn lint as a step in the CI ([5d988dc](https://github.com/stackbuilders/nuxt-utm/commit/5d988dc))
- **ci:** Return error if lint warns ([41aa042](https://github.com/stackbuilders/nuxt-utm/commit/41aa042))
- Store The URL of the page the user landed on ([8fef662](https://github.com/stackbuilders/nuxt-utm/commit/8fef662))
- **devenv:** Setup devenv project development environment. ([#25](https://github.com/stackbuilders/nuxt-utm/pull/25))
- Add playwright as a dev dependency ([#33](https://github.com/stackbuilders/nuxt-utm/pull/33))

### 🩹 Fixes

- Data Object empty ([dba7998](https://github.com/stackbuilders/nuxt-utm/commit/dba7998))
- Changelog ([da24253](https://github.com/stackbuilders/nuxt-utm/commit/da24253))
- Usage snippet in the readme ([c0852b0](https://github.com/stackbuilders/nuxt-utm/commit/c0852b0))
- Remove not used vars (yarn lint works) ([7554ef0](https://github.com/stackbuilders/nuxt-utm/commit/7554ef0))
- **doc:** Use yarn in Development section ([b2e24bc](https://github.com/stackbuilders/nuxt-utm/commit/b2e24bc))

### 💅 Refactors

- Break the code into small functions and create a module for the types ([3717aad](https://github.com/stackbuilders/nuxt-utm/commit/3717aad))
- Rename integration tests and remove unused code ([9c65178](https://github.com/stackbuilders/nuxt-utm/commit/9c65178))
- Move functions to utm.ts file ([53cabdd](https://github.com/stackbuilders/nuxt-utm/commit/53cabdd))
- Rename function generateAdditionalInfo ([40d11e3](https://github.com/stackbuilders/nuxt-utm/commit/40d11e3))
- UtmData to utm ([8ddabe6](https://github.com/stackbuilders/nuxt-utm/commit/8ddabe6))

### 🏡 Chore

- Add unit tests ([e95c66d](https://github.com/stackbuilders/nuxt-utm/commit/e95c66d))
- Update description ([7ba8ba9](https://github.com/stackbuilders/nuxt-utm/commit/7ba8ba9))
- Remove playground from pipeline ([b4279ea](https://github.com/stackbuilders/nuxt-utm/commit/b4279ea))
- Update github repository description ([8feca93](https://github.com/stackbuilders/nuxt-utm/commit/8feca93))
- Update npm module name on package.json file ([ad25ba2](https://github.com/stackbuilders/nuxt-utm/commit/ad25ba2))
- Update module version ([b0bf42b](https://github.com/stackbuilders/nuxt-utm/commit/b0bf42b))
- Add module description ([f73d57e](https://github.com/stackbuilders/nuxt-utm/commit/f73d57e))
- **release:** V0.1.1 ([e53a0b9](https://github.com/stackbuilders/nuxt-utm/commit/e53a0b9))
- Fix github actions ([f2e8b9a](https://github.com/stackbuilders/nuxt-utm/commit/f2e8b9a))
- Update github actions and add missing integration tests ([30e8e9e](https://github.com/stackbuilders/nuxt-utm/commit/30e8e9e))
- Typo in integration tests ([10eab4e](https://github.com/stackbuilders/nuxt-utm/commit/10eab4e))
- Add @playwright/test and see if we don't need to install it in CI ([e8f0655](https://github.com/stackbuilders/nuxt-utm/commit/e8f0655))
- Add @playwright/test and see if we don't need to install it in CI" ([e3cfa90](https://github.com/stackbuilders/nuxt-utm/commit/e3cfa90))
- **release:** V0.1.2 ([11de53f](https://github.com/stackbuilders/nuxt-utm/commit/11de53f))
- **release:** V0.1.3 ([5d7cfed](https://github.com/stackbuilders/nuxt-utm/commit/5d7cfed))
- Add repository to package json ([3a469e3](https://github.com/stackbuilders/nuxt-utm/commit/3a469e3))
- **release:** V0.1.4 ([61169cc](https://github.com/stackbuilders/nuxt-utm/commit/61169cc))
- Fix repository name ([f79dc36](https://github.com/stackbuilders/nuxt-utm/commit/f79dc36))
- **release:** V0.1.2 ([899792e](https://github.com/stackbuilders/nuxt-utm/commit/899792e))
- Replace your-org/my-module with stackbuilders/nuxt-utm ([20fcd4e](https://github.com/stackbuilders/nuxt-utm/commit/20fcd4e))
- Remove unused vars ([763f928](https://github.com/stackbuilders/nuxt-utm/commit/763f928))
- Update the README ([936832e](https://github.com/stackbuilders/nuxt-utm/commit/936832e))
- **release:** V0.1.5 ([88312e8](https://github.com/stackbuilders/nuxt-utm/commit/88312e8))
- **release:** V0.1.6 ([efcfa13](https://github.com/stackbuilders/nuxt-utm/commit/efcfa13))
- **release:** V0.1.7 ([03ec2d6](https://github.com/stackbuilders/nuxt-utm/commit/03ec2d6))
- Add keywords to package.json ([8e84abc](https://github.com/stackbuilders/nuxt-utm/commit/8e84abc))
- **release:** V0.1.8 ([6fbe62f](https://github.com/stackbuilders/nuxt-utm/commit/6fbe62f))
- **release:** V0.1.9 ([c73f5e1](https://github.com/stackbuilders/nuxt-utm/commit/c73f5e1))
- Test with playwright container ([5b3c216](https://github.com/stackbuilders/nuxt-utm/commit/5b3c216))
- Add status badge to the README ([e929e93](https://github.com/stackbuilders/nuxt-utm/commit/e929e93))
- **release:** V0.1.10 ([ca84ffc](https://github.com/stackbuilders/nuxt-utm/commit/ca84ffc))
- Update Readme ([#16](https://github.com/stackbuilders/nuxt-utm/pull/16))
- **ci:** Add nodejs 20 and remove support for 16 ([#26](https://github.com/stackbuilders/nuxt-utm/pull/26))

### ❤️ Contributors

- Luis David Barrera Díaz ([@hakenprog](http://github.com/hakenprog))
- Sadjow Leão ([@sadjow](http://github.com/sadjow))
- Luis David Barrera ([@hakenprog](http://github.com/hakenprog))

## v0.1.10

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.1.4...v0.1.10)

### 🚀 Enhancements

- **ci:** Return error if lint warns ([41aa042](https://github.com/stackbuilders/nuxt-utm/commit/41aa042))
- Store The URL of the page the user landed on ([8fef662](https://github.com/stackbuilders/nuxt-utm/commit/8fef662))

### 🩹 Fixes

- Changelog ([da24253](https://github.com/stackbuilders/nuxt-utm/commit/da24253))
- Usage snippet in the readme ([c0852b0](https://github.com/stackbuilders/nuxt-utm/commit/c0852b0))
- Remove not used vars (yarn lint works) ([7554ef0](https://github.com/stackbuilders/nuxt-utm/commit/7554ef0))

### 💅 Refactors

- UtmData to utm ([8ddabe6](https://github.com/stackbuilders/nuxt-utm/commit/8ddabe6))

### 🏡 Chore

- Fix repository name ([f79dc36](https://github.com/stackbuilders/nuxt-utm/commit/f79dc36))
- **release:** V0.1.2 ([899792e](https://github.com/stackbuilders/nuxt-utm/commit/899792e))
- Replace your-org/my-module with stackbuilders/nuxt-utm ([20fcd4e](https://github.com/stackbuilders/nuxt-utm/commit/20fcd4e))
- Remove unused vars ([763f928](https://github.com/stackbuilders/nuxt-utm/commit/763f928))
- Update the README ([936832e](https://github.com/stackbuilders/nuxt-utm/commit/936832e))
- **release:** V0.1.5 ([88312e8](https://github.com/stackbuilders/nuxt-utm/commit/88312e8))
- **release:** V0.1.6 ([efcfa13](https://github.com/stackbuilders/nuxt-utm/commit/efcfa13))
- **release:** V0.1.7 ([03ec2d6](https://github.com/stackbuilders/nuxt-utm/commit/03ec2d6))
- Add keywords to package.json ([8e84abc](https://github.com/stackbuilders/nuxt-utm/commit/8e84abc))
- **release:** V0.1.8 ([6fbe62f](https://github.com/stackbuilders/nuxt-utm/commit/6fbe62f))
- **release:** V0.1.9 ([c73f5e1](https://github.com/stackbuilders/nuxt-utm/commit/c73f5e1))
- Test with playwright container ([5b3c216](https://github.com/stackbuilders/nuxt-utm/commit/5b3c216))
- Add status badge to the README ([e929e93](https://github.com/stackbuilders/nuxt-utm/commit/e929e93))

### ❤️ Contributors

- Luis David Barrera Díaz <hakenprog@gmail.com>
- Sadjow Leão ([@sadjow](http://github.com/sadjow))
- Luis David Barrera ([@hakenprog](http://github.com/hakenprog))

## v0.1.9

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.1.5...v0.1.9)

### 🚀 Enhancements

- **ci:** Add yarn lint as a step in the CI ([5d988dc](https://github.com/stackbuilders/nuxt-utm/commit/5d988dc))

### 🩹 Fixes

- Data Object empty ([dba7998](https://github.com/stackbuilders/nuxt-utm/commit/dba7998))
- Changelog ([da24253](https://github.com/stackbuilders/nuxt-utm/commit/da24253))
- Usage snippet in the readme ([c0852b0](https://github.com/stackbuilders/nuxt-utm/commit/c0852b0))

### 💅 Refactors

- Break the code into small functions and create a module for the types ([3717aad](https://github.com/stackbuilders/nuxt-utm/commit/3717aad))
- Rename integration tests and remove unused code ([9c65178](https://github.com/stackbuilders/nuxt-utm/commit/9c65178))
- Move functions to utm.ts file ([53cabdd](https://github.com/stackbuilders/nuxt-utm/commit/53cabdd))
- Rename function generateAdditionalInfo ([40d11e3](https://github.com/stackbuilders/nuxt-utm/commit/40d11e3))
- UtmData to utm ([8ddabe6](https://github.com/stackbuilders/nuxt-utm/commit/8ddabe6))

### 🏡 Chore

- Add unit tests ([e95c66d](https://github.com/stackbuilders/nuxt-utm/commit/e95c66d))
- Update description ([7ba8ba9](https://github.com/stackbuilders/nuxt-utm/commit/7ba8ba9))
- Remove playground from pipeline ([b4279ea](https://github.com/stackbuilders/nuxt-utm/commit/b4279ea))
- Update github repository description ([8feca93](https://github.com/stackbuilders/nuxt-utm/commit/8feca93))
- Update npm module name on package.json file ([ad25ba2](https://github.com/stackbuilders/nuxt-utm/commit/ad25ba2))
- Update module version ([b0bf42b](https://github.com/stackbuilders/nuxt-utm/commit/b0bf42b))
- Add module description ([f73d57e](https://github.com/stackbuilders/nuxt-utm/commit/f73d57e))
- **release:** V0.1.1 ([e53a0b9](https://github.com/stackbuilders/nuxt-utm/commit/e53a0b9))
- Fix github actions ([f2e8b9a](https://github.com/stackbuilders/nuxt-utm/commit/f2e8b9a))
- Update github actions and add missing integration tests ([30e8e9e](https://github.com/stackbuilders/nuxt-utm/commit/30e8e9e))
- Typo in integration tests ([10eab4e](https://github.com/stackbuilders/nuxt-utm/commit/10eab4e))
- Add @playwright/test and see if we don't need to install it in CI ([e8f0655](https://github.com/stackbuilders/nuxt-utm/commit/e8f0655))
- Add @playwright/test and see if we don't need to install it in CI" ([e3cfa90](https://github.com/stackbuilders/nuxt-utm/commit/e3cfa90))
- **release:** V0.1.2 ([11de53f](https://github.com/stackbuilders/nuxt-utm/commit/11de53f))
- **release:** V0.1.3 ([5d7cfed](https://github.com/stackbuilders/nuxt-utm/commit/5d7cfed))
- Add repository to package json ([3a469e3](https://github.com/stackbuilders/nuxt-utm/commit/3a469e3))
- **release:** V0.1.4 ([61169cc](https://github.com/stackbuilders/nuxt-utm/commit/61169cc))
- Fix repository name ([f79dc36](https://github.com/stackbuilders/nuxt-utm/commit/f79dc36))
- **release:** V0.1.2 ([899792e](https://github.com/stackbuilders/nuxt-utm/commit/899792e))
- Replace your-org/my-module with stackbuilders/nuxt-utm ([20fcd4e](https://github.com/stackbuilders/nuxt-utm/commit/20fcd4e))
- Remove unused vars ([763f928](https://github.com/stackbuilders/nuxt-utm/commit/763f928))
- Update the README ([936832e](https://github.com/stackbuilders/nuxt-utm/commit/936832e))
- **release:** V0.1.5 ([88312e8](https://github.com/stackbuilders/nuxt-utm/commit/88312e8))
- **release:** V0.1.6 ([efcfa13](https://github.com/stackbuilders/nuxt-utm/commit/efcfa13))
- **release:** V0.1.7 ([03ec2d6](https://github.com/stackbuilders/nuxt-utm/commit/03ec2d6))
- Add keywords to package.json ([8e84abc](https://github.com/stackbuilders/nuxt-utm/commit/8e84abc))
- **release:** V0.1.8 ([6fbe62f](https://github.com/stackbuilders/nuxt-utm/commit/6fbe62f))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](http://github.com/sadjow))
- Luis David Barrera <dbarrera@stackbuilders.com>
- Luis David Barrera Díaz

## v0.1.8

[compare changes](https://github.com/stackbuilders/nuxt-utm/compare/v0.1.5...v0.1.8)

### 🚀 Enhancements

- **ci:** Add yarn lint as a step in the CI ([5d988dc](https://github.com/stackbuilders/nuxt-utm/commit/5d988dc))

### 🩹 Fixes

- Data Object empty ([dba7998](https://github.com/stackbuilders/nuxt-utm/commit/dba7998))
- Changelog ([da24253](https://github.com/stackbuilders/nuxt-utm/commit/da24253))

### 💅 Refactors

- Break the code into small functions and create a module for the types ([3717aad](https://github.com/stackbuilders/nuxt-utm/commit/3717aad))
- Rename integration tests and remove unused code ([9c65178](https://github.com/stackbuilders/nuxt-utm/commit/9c65178))
- Move functions to utm.ts file ([53cabdd](https://github.com/stackbuilders/nuxt-utm/commit/53cabdd))
- Rename function generateAdditionalInfo ([40d11e3](https://github.com/stackbuilders/nuxt-utm/commit/40d11e3))
- UtmData to utm ([8ddabe6](https://github.com/stackbuilders/nuxt-utm/commit/8ddabe6))

### 🏡 Chore

- Add unit tests ([e95c66d](https://github.com/stackbuilders/nuxt-utm/commit/e95c66d))
- Update description ([7ba8ba9](https://github.com/stackbuilders/nuxt-utm/commit/7ba8ba9))
- Remove playground from pipeline ([b4279ea](https://github.com/stackbuilders/nuxt-utm/commit/b4279ea))
- Update github repository description ([8feca93](https://github.com/stackbuilders/nuxt-utm/commit/8feca93))
- Update npm module name on package.json file ([ad25ba2](https://github.com/stackbuilders/nuxt-utm/commit/ad25ba2))
- Update module version ([b0bf42b](https://github.com/stackbuilders/nuxt-utm/commit/b0bf42b))
- Add module description ([f73d57e](https://github.com/stackbuilders/nuxt-utm/commit/f73d57e))
- **release:** V0.1.1 ([e53a0b9](https://github.com/stackbuilders/nuxt-utm/commit/e53a0b9))
- Fix github actions ([f2e8b9a](https://github.com/stackbuilders/nuxt-utm/commit/f2e8b9a))
- Update github actions and add missing integration tests ([30e8e9e](https://github.com/stackbuilders/nuxt-utm/commit/30e8e9e))
- Typo in integration tests ([10eab4e](https://github.com/stackbuilders/nuxt-utm/commit/10eab4e))
- Add @playwright/test and see if we don't need to install it in CI ([e8f0655](https://github.com/stackbuilders/nuxt-utm/commit/e8f0655))
- Add @playwright/test and see if we don't need to install it in CI" ([e3cfa90](https://github.com/stackbuilders/nuxt-utm/commit/e3cfa90))
- **release:** V0.1.2 ([11de53f](https://github.com/stackbuilders/nuxt-utm/commit/11de53f))
- **release:** V0.1.3 ([5d7cfed](https://github.com/stackbuilders/nuxt-utm/commit/5d7cfed))
- Add repository to package json ([3a469e3](https://github.com/stackbuilders/nuxt-utm/commit/3a469e3))
- **release:** V0.1.4 ([61169cc](https://github.com/stackbuilders/nuxt-utm/commit/61169cc))
- Fix repository name ([f79dc36](https://github.com/stackbuilders/nuxt-utm/commit/f79dc36))
- **release:** V0.1.2 ([899792e](https://github.com/stackbuilders/nuxt-utm/commit/899792e))
- Replace your-org/my-module with stackbuilders/nuxt-utm ([20fcd4e](https://github.com/stackbuilders/nuxt-utm/commit/20fcd4e))
- Remove unused vars ([763f928](https://github.com/stackbuilders/nuxt-utm/commit/763f928))
- Update the README ([936832e](https://github.com/stackbuilders/nuxt-utm/commit/936832e))
- **release:** V0.1.5 ([88312e8](https://github.com/stackbuilders/nuxt-utm/commit/88312e8))
- **release:** V0.1.6 ([efcfa13](https://github.com/stackbuilders/nuxt-utm/commit/efcfa13))
- **release:** V0.1.7 ([03ec2d6](https://github.com/stackbuilders/nuxt-utm/commit/03ec2d6))
- Add keywords to package.json ([8e84abc](https://github.com/stackbuilders/nuxt-utm/commit/8e84abc))

### ❤️ Contributors

- Sadjow Leão ([@sadjow](http://github.com/sadjow))
- Luis David Barrera <dbarrera@stackbuilders.com>
