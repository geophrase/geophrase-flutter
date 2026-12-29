## 1.9.0

* Added optional `orderType` (`'DELIVERY'`, `'PICKUP'` for reverse pickups or `'VISIT'` for service visits; client mode only) and returned `orderType` on `GeophraseAddress`.
* Location that is switched off or can't be found is no longer reported as a refused permission, so customers can try **Current location** again.
* An approximate location is no longer used for the pin, because it can be kilometres off. On Android, tapping **Current location** again offers to change to the precise one.
* The widget now opens only Geophrase's own address and blocks other links, such as `tel:` or `intent://`.

## 1.8.0

* Added optional `hubCode` (delivery hub code, required in client mode when your business has multiple active delivery hubs) and returned `hub` (`GeophraseHub`) on `GeophraseAddress` when applicable.

## 1.7.0

* Added optional `noteForAgent`: a note shown to your delivery agent, never to the customer. Client mode only; notes over 300 characters are cut.

## 1.6.1

* README: added a link to how GPS address capture works.

## 1.6.0

* Added required `apiKeyId` (your public Key ID), now passed to the widget on every capture.

## 1.5.0

* more fields in address object now

## 1.4.1

* minor metadata update

## 1.4.0

* Bumped dependencies to latest stable: `geolocator ^14.0.0`, `package_info_plus ^10.0.0`, `web ^1.1.0`, `webview_flutter ^4.13.0`.
* Migrated `Geolocator.getCurrentPosition` call to the `LocationSettings`-based API required by geolocator 12+.
* Expanded dartdoc coverage on the public API (`GeophraseAddress`, `GeophraseToken`, `GeophraseError`, `GeophraseEndpoints`).

## 1.3.3

* Minor bug fix

## 1.3.2

* Minor bug fix

## 1.3.1

* Auto publish from Github action

## 1.3.0

* Example Application Added

## 1.2.2

* Minor fix

## 1.2.1

* Android Status Bar color fix

## 1.2.0

* Aligned behavior with the React Native SDK for consistency across platforms.
* `GeophraseAddress` now exposes all API fields as typed getters (`addressLineOne`, `city`, `postalCode`, `latitude`, `digiPin`, `qrCode`, etc.). `rawData` is retained as an escape hatch.
* Mobile: progressive location strategy — a fast low-accuracy fix is sent first, then refined with a high-accuracy stream. `LOCATION_DENIED` is only signalled when no fix is produced.
* Mobile and Web: soft validation (`debugPrint`) instead of throwing, so a misconfigured prop can no longer crash the host app.
* Theme is now resolved against the OS brightness for the native background, preventing a white flash in dark mode when `theme: 'system'`.
* Web: fixed malformed widget URL when `orderId`, `phone`, or `theme` were passed.
* Added internal `endpoints` override for staging/QA.
* Merchant callbacks are wrapped so a thrown exception in merchant code is logged instead of crashing the SDK.

## 1.1.1

* Location bug fix on mobile.

## 1.1.0

* Added official Web support using an HTML iframe implementation.
* Removed custom origin headers on web to optimize CORS preflight requests.
* Refactored architecture to strictly separate `dart:io` and `dart:html` compilation.

## 1.0.0

* Initial release of the Geophrase Connect Flutter SDK.
