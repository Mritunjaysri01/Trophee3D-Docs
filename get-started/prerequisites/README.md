# 💡 Prerequisites

* Unity 2021 or Higher
* Unity glTFast (Required for Trophee 3D SDK)
* Google Play Services Ads Identifier

Once you have these prerequisites in place, you're ready to proceed with the installation and setup of our SDK.

### SDK Version & Dependencies



* Package: com.trophee.sdk v1.0.0
* Minimum Unity Version: 2021.3 (tested on 2022.3.62f3)
* UPM Dependencies: com.unity.cloud.gltfast, com.unity.ugui, com.unity.textmeshpro
* Optional: Google Mobile Ads Unity SDK (TROPHEE\_GAM\_ENABLED is auto-detected)





### iOS Setup



The post-build script AddTrackingUsageDescription automatically adds NSUserTrackingUsageDescription to Info.plist and links AdSupport.framework and AppTrackingTransparency.framework during Xcode project generation.



### WebGL & macOS



WebGL and macOS builds do not require Google Play Services Ads Identifier or iOS App Tracking Transparency setup. Platform-specific native ad/tracking bridges are conditionally compiled for Android and iOS targets.
