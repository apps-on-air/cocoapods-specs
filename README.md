# AppsOnAir CocoaPods Specs

CocoaPods spec repository for the AppsOnAir iOS SDKs.

CocoaPods Trunk became read-only on 2 December 2026, so new versions of the AppsOnAir pods are
published here instead. Versions released before that date are still available from Trunk.

## Pods

| Pod | Source |
|---|---|
| `AppsOnAir-Core` | [AppsOnAir-iOS-Core](https://github.com/apps-on-air/AppsOnAir-iOS-Core) |
| `AppsOnAir-AppPush`, `AppsOnAir-AppPush-ServiceExt`, `AppsOnAir-AppPush-ContentExt` | [appsonair-ios-push-notification](https://github.com/apps-on-air/appsonair-ios-push-notification) |
| `AppsOnAir-AppLink` | [AppsOnAir-iOS-AppLink](https://github.com/apps-on-air/AppsOnAir-iOS-AppLink) |
| `AppsOnAir-AppRemark` | [AppsOnAir-iOS-AppRemark](https://github.com/apps-on-air/AppsOnAir-iOS-AppRemark) |
| `AppsOnAir-AppSync` | [AppsOnAir-iOS-AppSync](https://github.com/apps-on-air/AppsOnAir-iOS-AppSync) |
| `LWPhotoEditor` (used by AppRemark) | [LWPhotoEditor](https://github.com/logicwind/LWPhotoEditor) |

## Usage

Add both lines to the top of your `Podfile` (for React Native and Flutter apps: `ios/Podfile`):

```ruby
source 'https://github.com/apps-on-air/cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'
```

Both are required. Once a Podfile declares any `source`, CocoaPods no longer adds the default
CocoaPods source on its own, so without the second line your other pods stop resolving.

Then install:

```bash
pod install --repo-update
```

### Troubleshooting

**`Unable to find a specification for AppsOnAir-...`**: the `source` lines are missing, or your
local copy of this repo is out of date. Add the lines above, then run
`pod repo update` followed by `pod install`.

## Swift Package Manager

All AppsOnAir iOS SDKs can also be installed with Swift Package Manager from their GitHub
repositories. SPM does not use this repo.
