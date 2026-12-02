## 1.5.2 (2026-12-01)
### New feature
- No new features, this is a maintenance and bug fix release.

### Fixes
- Fixed an issue where Visa contactless tap tokenization readers could fail with `"Missing Expiry on Card Data"`.
- Fixed an issue where contactless transactions exceeding the contactless transaction limit surfaced an unhandled UUID error instead of prompting to insert the card.
- Improved payment processing reliability and auto-void handling for network timeouts and early card removals.
- Fixed an issue where transactions could occasionally hang under certain network conditions.
- Miscellaneous bug fixes and stability improvements.

### Platform & Dependency Updates
- Updated minimum iOS deployment target from iOS `14.0` to iOS `15.0` (required by Xcode 27 / Apple's deprecation of iOS 14).

### Note for CocoaPods Integrators (Xcode 27+)
If you build with Xcode 27+ and see deployment target errors for transitive pods (`RxSwift`, `RxCocoa`, `NordicDFU`, `ZIPFoundation`), add the following `post_install` hook to your `Podfile`:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
    end
  end
end
```

## 1.5.0 (2026-08-06)
### New
- Support for new a new revision of the Go 3 Readers coming soon.

### Fixes
- No fixes, this is maintenance release only.

### IMPORTANT
- A new revision of the Go 3 readers coming out before the end of 2026 are form/fit/function compatible with existing Go 3 readers. However, due to an underlying chipset change, this SDK release is REQUIRED to be able to properly initialize the new readers when they do come out.
- This release is designed to be drop in compatible with your existing code integrating version 1.4.1, minimizing any issues you may have incorporating this important release.
- It is important that you update to the 1.5.0 SDK as soon as you are able.
  
## 1.4.4 (2026-02-23)
### New
- No new features, this is a maintenance release only.

### Fixes
- No fixes, this is maintenance release only.

### Dependency Updates
- Updated RxSwift and RxCocoa to 6.8.0.
  
## 1.4.2 (2025-06-13)
### New
- The ability to tokenize a card utilizing the new tokenizeCard() function. The token returned will be usable on the same merchant via the Clover Ecomm API. See https://docs.clover.com/dev/reference/createcharge or contact your Developer Representative for details on using these tokens.

### Fixes
- Minor bug fixes
- Updated iOSDFULibrary to NordicDFU 4.16.0 (name change + version upgrade) in order to address a sub-dependency (ZipFoundation) issue patched in a later version of that library.
  
## 1.3 (2024-10-21)
### New
- The ability to increment a non-final, uncaptured transaction (also known as a pre-authorization). This feature is dependent on merchant configuration and card issuer support. 

### Fixes
- Fixes an issue where we wouldn’t mark a payment with the `.partialPayment` flag if the authorized amount was less than requested.
- Improves the logic that determines how the SDK will report that it is "offline".

## 1.2 (2024-09-13)
- This release adds the ability to cancel a transaction before payment is presented, as opposed to waiting for the reader to timeout. Simply call the new `cancelTransaction()` function after a transaction has begun but before the card is presented. If the reader is successully able to cancel the operation, the `charge()` function will throw a `CloverTransactionError` with a code of `.cancelled`. If a card has already been presented, the payment may be completed— at which time, you may reverse the payment as needed.
- Also includes miscellaneous bug fixes and improvements.

## 1.1.3 (2024-08-27)
- This release adds additional internal tools to assist Clover Developer Relations in debugging. No external or public changes.

## 1.1.2 (2024-07-11)
- This release fixes an issue where the `employeeId` associated with a payment might be invalid, resulting in rejected payments.

## 1.1.1 (2024-06-20)
- Improved the linking of some of our internal dependencies to address an App Store validation issue. No code, API, or functionality changes from 1.1.0.

## 1.0.3 (2024-06-18)
- Improved the linking of some of our internal dependencies to address an App Store validation issue. No code, API, or functionality changes from 1.0.2.

## 1.1.0 (2024-05-20)

- Added support for OAuth V2 Tokens (https://docs.clover.com/docs/oauth-intro)
- Added support for external OAuth flows (NoOAuth)
- Improved retries to inititial sequence of data fetches to improve startup reliability
- Added privacy manifest
- Other minor bug fixes

## 1.0.2 (2024-04-24)

- SDK can now be initialized and logged into using the simulator (payment and bluetooth operations are not possible on the simulator).
- Added support for new Clover staging environment.
- Fixed a crash that can occur during SDK initialization.
- Other minor bug fixes


## 1.0.1 (2024-02-05)

No code changes: updating the CHANGELOG and README links to point at the raw .md files on Github so that the Cocoapods metadata service correctly parses them.

## 1.0.0 (2024-02-02)

Initial non-beta, public release
