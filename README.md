# PostedSDK iOS

`PostedSDK` reports app installs to Posted. Posted attributes each install to your ad campaign and reports the conversion to the ad network.

The SDK has two functions. Call them on every app launch; each one sends its report once per install.

- `reportInstall(config:)` reports the install.
- `setPurchasesUserId(_:config:)` is optional. It links the install to a RevenueCat or Superwall user, so purchases can be credited to your campaigns. The purchases themselves come from a webhook (see [Purchases](#purchases)).

The SDK does not report signups or other in-app events.

- [Requirements](#requirements)
- [Get your app ID and API key](#get-your-app-id-and-api-key)
- [1. Install](#1-install)
- [2. Report the install](#2-report-the-install)
- [3. Verify the integration](#3-verify-the-integration)
- [Purchases](#purchases)
- [Configuration](#configuration)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Requirements

- iOS 13.0+
- Swift 5.5+
- An app ID and API key from the Posted dashboard. See [Get your app ID and API key](#get-your-app-id-and-api-key).

## Get your app ID and API key

Both come from your campaign in the [Posted dashboard](https://app.postedapp.com).

1. Open the campaign that promotes your app and click **Set up conversion tracking**. The campaign has to be active or paused, and link to the App Store.
2. Click **Start tracking**, then **Copy instructions**. The copied text contains your **app ID** (`app_…`) and an **API key**.

Pass these as `appID` and `apiKey` in `PostedConfig`. One API key works for all apps in your account.

To see your keys again, or to create or delete one, open [Settings](https://app.postedapp.com/dashboard/settings) and choose **Conversion tracking API keys**. Only the brand admin can create and delete keys. Deleting a key stops every app that uses it, so release your app with a new key before you delete the old one.

## 1. Install

### Swift Package Manager

In Xcode, go to `File > Add Package Dependencies...`, enter the repository URL, and add `PostedSDK` to your app target.

Or in `Package.swift`:

```swift
.package(url: "https://github.com/thepostedapp/posted-sdk-ios", from: "1.1.1")
```

### CocoaPods

In your `Podfile`:

```ruby
platform :ios, '13.0'

target 'YourAppTarget' do
  use_frameworks!
  pod 'PostedSDK', '~> 1.1.1'
end
```

Then run `pod install`.

## 2. Report the install

Call `reportInstall(config:)` once per launch, as early as possible: in `application(_:didFinishLaunchingWithOptions:)`, or in your `App` initializer with SwiftUI.

```swift
import PostedSDK

let config = PostedConfig(
    apiKey: "<YOUR_API_KEY>",
    appID: "<YOUR_APP_ID>"
)

Task {
    await Posted.shared.reportInstall(config: config)
}
```

You don't need to wait for it. It never throws, and it doesn't block app startup.

## 3. Verify the integration

1. Use a **real device** and a build installed from the App Store or TestFlight. Simulators are not a reliable test.
2. Run the app with a **fresh install**. Deleting the app clears the SDK's storage, so a reinstall reports again.
3. Watch the Console logs for the `com.postedapp.posted` subsystem. Turn on **Action > Include Debug Messages** in Console first, or the success line stays hidden. On success you'll see `Install reported`. On failure, a line starting with `[Posted:INSTALL_ERROR]` (see [Troubleshooting](#troubleshooting)).

`Install reported` means Posted received the install. It doesn't mean the install was matched to an ad.

**Before release:** a TestFlight or Xcode build proves that your app ID and API key work, but it doesn't switch the campaign to counting installs. That happens after the first install from the App Store.

**To test attribution**, once the campaign counts installs: open the campaign's own link on the test device, install the app from there, and open it within a few minutes on the same network. Installs from people who didn't use a campaign link are reported but not attributed.

## Purchases

If your app sells through RevenueCat or Superwall, Posted can credit purchases to your campaigns. This needs `PostedSDK` 1.1.1 or newer, and two steps. Without both, no purchases are counted.

### 1. Pass the user ID

Pass the RevenueCat or Superwall user ID to Posted after the purchases SDK is configured.

```swift
Purchases.configure(withAPIKey: "<REVENUECAT_API_KEY>")

Task {
    await Posted.shared.setPurchasesUserId(Purchases.shared.appUserID, config: config)
}
```

With Superwall, pass `Superwall.shared.userId` instead.

Call it on every launch. The ID is sent once per install, and it never throws.

### 2. Add the webhook

Add a Posted webhook in the RevenueCat or Superwall dashboard. Keep any webhook you already have. The exact URL and header are in the setup instructions you copy from a campaign that counts **Purchases**. If the dashboard doesn't offer Purchases, ask your Posted contact to turn it on.

Posted counts a person's first purchase, or their free trial if the campaign counts trials. Sandbox purchases, and purchases from installs that weren't matched to a campaign click, are not counted.

## Configuration

```swift
Posted.shared.reportInstall(config: PostedConfig) async
```

| Field    | Type     | Required | Description                                      |
| -------- | -------- | -------- | ------------------------------------------------ |
| `apiKey` | `String` | Yes      | API key from your campaign's setup instructions. |
| `appID`  | `String` | Yes      | App ID from your campaign's setup instructions.  |

The SDK stores three keys in `UserDefaults`, all prefixed with `Posted_`: the "install reported" flag, the "Purchases user reported" flag and a device ID. If the app is deleted and reinstalled, the install is reported again.

## Privacy

The SDK does not use the IDFA, does not read the pasteboard, and requires no App Tracking Transparency prompt. It ships a privacy manifest (`PrivacyInfo.xcprivacy`).

## Troubleshooting

All SDK logs use the `com.postedapp.posted` subsystem in Console.

| Log line                                                        | Meaning                                                                                                                                   |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `Install reported`                                              | Success. Nothing more is sent for this install.                                                                                           |
| `[Posted:INSTALL_ERROR] Failed to report install: 401`          | Wrong `apiKey` or `appID`. Compare both with your campaign's setup instructions.                                                          |
| `[Posted:INSTALL_ERROR] Failed to report install: 4xx/5xx`      | The backend rejected the report. The SDK retries on the next launch.                                                                      |
| `[Posted:INSTALL_ERROR] Error reporting install: …`             | No network. The SDK retries on the next launch.                                                                                           |
| `[Posted:PURCHASES_ERROR] Failed to report purchases user: 404` | Posted has no record of this install. Test with a fresh install.                                                                          |
| `[Posted:PURCHASES_ERROR] …` (anything else)                    | The purchases user was not sent. Check the API key and app ID. The SDK retries on the next launch.                                        |
| Nothing logged                                                  | The install was already reported on an earlier launch, or Console is hiding debug messages. Delete the app and reinstall to report again. |

## Example app

See [ExampleUsage](ExampleUsage/README.md) for a minimal Xcode project that calls `reportInstall` on launch.

## Support

Found a bug or have a question? [Open an issue](https://github.com/thepostedapp/posted-sdk-ios/issues).
