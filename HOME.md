# Welcome to the freestar_flutter_plugin wiki!

The latest version of our plugin can be found <a href="https://pub.dev/packages/freestar_flutter_plugin">here</a>.

Add Freestar Ads Mediation to your Flutter app.  Supported on Android and iOS platforms.

Our Android and iOS setup instructions change frequently, so please read those sections carefully below.

# Run our sample

A great way to become familiar with Freestar mediation is to run our sample app.

1) If not already done so, install the <a href="https://flutter.dev/">Flutter development environment by Google!</a>

2) Connect an Android device to your computer.  (Don't worry, the plugin also supports iOS!)

3) Open command-shell or terminal window and:

```
git clone https://github.com/freestarcapital/freestar_flutter_plugin
```

```
cd freestar_flutter_plugin/example
```

```
flutter run
```

### Note:  If TAM adapter is in your Podfile, and your Podfile is not setup to <i>use_frameworks!<i>, then please follow these additional steps to fix workspace build issue(s) due to static linkage.

1. install [cocoapods-pod-linkage](https://github.com/microsoft/cocoapods-pod-linkage) plugin
2. `gem install "cocoapods-pod-linkage"`
3. Insert this into your Podfile: `plugin 'cocoapods-pod-linkage'`
4. Insert this into your Podfile: `use_frameworks! :linkage => :static`
5. Insert this into your Podfile: `pod "FMDB", :linkage => :dynamic`
6. Insert this into your Podfile: `pod "FSLPromisesObjC", :linkage => :dynamic`
7. Using Xcode, add a new build run script phase into your target
8. Insert this [script](https://gist.github.com/maddapper/09801c57d2a147157b4f8049d7d53a8d#file-cp-fix-pod-resources) into script window 
9. Move build phase above `[CP] Embed Pods Frameworks`

# Getting Started

Follow these steps to integrate Freestar Flutter plugin (`freestar_flutter_plugin`) package into your Flutter app.  The first step will be Dart setup.  The Android and iOS sub-sections will follow. 

## Dart Setup

The following are essentially excerpts from our [example main.dart](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/lib/main.dart)
Please take a look to see how easy it is to integrate Freestar mediation.

### Initialize Freestar

```
import 'package:freestar_flutter_plugin/freestar_flutter_plugin.dart';
```

In your `initState` method, setup Freestar with the following test keys:

```
FreestarFlutterPlugin.enableLogging(true);        //set false for production
FreestarFlutterPlugin.enableTestMode(true);       //set false for production
FreestarFlutterPlugin.enablePartnerChooser(true); //set false for production

if (defaultTargetPlatform == TargetPlatform.android) {
  FreestarFlutterPlugin.init("XqjhRR"); //Android Test Key
} else if (defaultTargetPlatform == TargetPlatform.iOS) {
  FreestarFlutterPlugin.init("XqjhRR");  //iOS Test Key
}
```

### Interstitial Ad (Fullscreen ad)

Make sure to implement the `InterstitialAdListener` interface.  For example:

```
class _MyAppState extends State<MyApp>
    implements InterstitialAdListener
```

Declare/Instantiate `InterstitialAd`

```
InterstitialAd _interstitialAd = new InterstitialAd(); 

// Another way:
InterstitialAd _interstitialAd = InterstitialAd.from('optional-placement', myInterstitialAdListener); 

// Loading
_interstitialAd.interstitialAdListener = myInterstitialAdListener; //if not already set, do so before calling loadAd
_interstitialAd.placement = 'optional-placement';  //optional placement or simply omit if not needed

//optional targeting parameters
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_interstitialAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_interstitialAd.loadAd();  //fetches highest-paying mediation partner ad-fill
```

When you receive the `onInterstitialAdLoaded` callback, the interstitial ad is ready to be shown:
```
_interstitialAd.showAd();  //Display fullscreen interstitial ad
```

### Rewarded Ad (Fullscreen ad)

Make sure to implement the `RewardedAdListener` interface.  For example:

```
class _MyAppState extends State<MyApp>
    implements RewardedAdListener
```

Declare/Instantiate `RewardedAd`

```
RewardedAd _rewardedAd = new RewardedAd(); 

// Another way:
RewardedAd _rewardedAd = RewardedAd.from('optional-placement', myRewardedAdListener); 

// Loading
_rewardedAd.rewardedAdListener = myRewardedAdListener; //if not already set, do so before calling loadAd
_rewardedAd.placement = 'optional-placement';  //optional placement or simply omit if not needed

//optional targeting parameters
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_rewardedAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_rewardedAd.loadAd();  //fetches highest-paying mediation partner ad-fill
```

When you receive the `onRewardedAdLoaded` callback, the Rewarded ad is ready to be shown:

```

//secret - the secret string you want to secure your reward with
//userId - your user id string.  can use empty string ""
//rewardType - can be "Gold" or "Coins" or whatever your virtual currency may be!
//rewardAmount - whatever string amount your user will be rewarded with

_rewardedAd.showAd("my-secret-12345", "myUserId-12345", "V-Bucks", "100");  //Display fullscreen Rewarded ad
```

When 'onRewardedAdCompleted' is called, this indicates the user has completed viewing the fullscreen rewarded to the end.

### Banner Ad

The following banner ad sizes are supported:

```
BannerAd.AD_SIZE_BANNER_320x50
BannerAd.AD_SIZE_MREC_300x250
BannerAd.AD_SIZE_LEADERBOARD_728x90   (for tablet devices)
```

Make sure to implement the `BannerAdListener` interface.  For example:

```
class _MyAppState extends State<MyApp>
    implements BannerAdListener
```

Declare/Instantiate `BannerAd`

```
BannerAd _bannerAd = new BannerAd(); 

// Another way:
BannerAd _bannerAd = BannerAd.from('optional-placement', BannerAd.AD_SIZE_BANNER_320x50, myRewardedAdListener, false);

//The last parameter is `doAutoloadWhenCreated` (see below for reference)
```

### Add BannerAd to your UI

Add the BannerAd to your Scaffold or UI hierarchy:

```
_bannerAd.bannerAdListener = myBannerAdListener;    //set listener, if not already set
_bannerAd.adSize = BannerAd.AD_SIZE_BANNER_320x50;  //set the banner ad size, if not already not
_bannerAd.doAutoloadWhenCreated = true;  //displays the banner ad as soon as UI is initialized and do not need to call bannerAd.loadAd

//Small banner ad example:
Container(width: 320.0,  //explicitly set the physical container size appropriately
          height: 50.0,
          child: _bannerAd)

//MREC banner ad example:
Container(width: 300.0,  //explicitly set the physical container size appropriately
          height: 250.0,
          child: _mrecBannerAd)
```

Banner ad also supports optional targeting parameters:
```
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_bannerAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_bannerAd.loadAd();  //fetches highest-paying mediation partner ad-fill
```

When the a fill is received, the BannerAd will automatically display in the position where it was added to the UI and `onBannerAdLoaded` will be called.

### Native Ad

Native Ads are supported.  Out of the box, native ads support two general sizes:
```
NativeAd.NATIVE_TEMPLATE_SMALL    AND
NativeAd.NATIVE_TEMPLATE_MEDIUM
```

Make sure to implement the `NativeAdListener` interface.  For example:

```
class _MyAppState extends State<MyApp>
    implements NativeAdListener
```

Declare/Instantiate `NativeAd`

```
NativeAd _nativeAd = new NativeAd(); 

// Another way:
NativeAd _nativeAd = NativeAd.from('optional-placement', NativeAd.NATIVE_TEMPLATE_SMALL, myNativeAdListener, false);

//The last parameter is `doAutoloadWhenCreated` (see below for reference)
```

### Add NativeAd to your UI

Add the NativeAd to your Scaffold or UI hierarchy:

```
_nativeAd.nativeAdListener = myNativeAdListener;    //set listener, if not already set
_nativeAd.adSize = NativeAd.NATIVE_TEMPLATE_SMALL;  //set the native ad size, if not already not
_nativeAd.doAutoloadWhenCreated = true;  //displays the native ad as soon as UI is initialized and do not need to call nativeAd.loadAd

//Small template native ad example:
Container(width: window.physicalSize.width,  //fullscreen width
          height: 100.0,  //100.0 is the small native ad height
          child: _smallNativeAd)

//Medium template native ad example:
Container(width: window.physicalSize.width,  //fullscreen width
          height: 350.0,  //350.0 is the medium native ad height
          child: _mediumNativeAd)
```

Native ad also supports optional targeting parameters:
```
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_nativeAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_nativeAd.loadAd();  //fetches highest-paying mediation partner ad-fill
```

When the a fill is received, the NativeAd will automatically display in the position where it was added to the UI and `onNativeAdLoaded` will be called.


## Android Setup

### Modify Your Application's `AndroidManifest.xml`

Using our example, the path would be: `freestar_flutter_plugin/example/android/app/src/main/AndroidManifest.xml`

Add this [section](https://github.com/freestarcapital/SDK_documentation_Android/wiki/Freestar-Ads-Mediation---Android#androidmanifestxml) to your app AndroidManifest.xml.  

* Copy the `meta-data` tags  
* Add `android:networkSecurityConfig="@xml/network_security_config"` to the `application` tag property.
* Add `android:exported="true"` to your `MainActivity` activity tag (Your main launcher activity):

<pre>

        &lt;activity
            android:exported="true"
            android:name=".MainActivity"
            ...
        &lt;/activity&gt;

</pre>

For reference, please see our example [AndroidManifest.xml](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/android/app/src/main/AndroidManifest.xml)


### Modify Your Application's app/build.gradle

Using our example, the path would be: `freestar_flutter_plugin/example/android/app/build.gradle`

Add the following `packagingOptions` to the `android` root section:

<pre>

    android {
  
        ...
 
        packagingOptions {
          exclude("META-INF/*.kotlin_module")
        }

    }

</pre>

For reference, please see our example app [build.gradle](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/android/app/build.gradle)

When done, you may run your Flutter app on a connected Android device!

### Android Proguard

When creating a release version of your Android app, make sure to use our <a href="https://github.com/freestarcapital/SDK_documentation_Android/blob/master/app/proguard-rules.pro">proguard-rules.pro</a>.

### Android plugin dependencies

See our plugin gradle dependencies <a href="https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/android/build.gradle">here</a>

## iOS Setup

The `flutter build ios` command in the terminal will generate an Xcode project from your Flutter app. The generated folder (`example/ios`) in this repo will include:

* An `.xcworkspace` file
* An `.xcproject` file
* A `{YOUR_APP_NAME}` folder containing generated native code
* A `Podfile` file
* A `Podfile.lock` file
* A `Pods` folder

The last three relate to the [CocoaPods](https://cocoapods.org) system, used both by Flutter and by Freestar to manage iOS library dependencies. To complete the setup, you will need to edit the `Podfile` with the following changes:

1. Specify the iOS version: `platform :ios, '13.0'`. This is the minimum supported version. Freestar supports iOS 10.0 and above.
2. In the `target '{YOUR_APP_NAME}'` section, list the advertsing partners from which you would like to see ads:
```
  pod "FSLPromisesObjC", :linkage => :dynamic
  pod "FMDB", :linkage => :dynamic
     
  pod "FreestarAds-AdColony", "~> 4.7.2.1"
  pod "FreestarAds-AppLovin", "~> 11.11.3.3"
  pod "FreestarAds-AppLovinMax", "~> 11.11.3.4"
  pod "FreestarAds-Criteo", "~> 4.3.1.1"
  pod "FreestarAds-Fyber2", "~> 8.2.4.3"
  pod 'FreestarAds-GAM', '~> 10.9.0.7'
  pod 'FreestarAds-GAM/Facebook', '~> 10.9.0.7'
  pod 'FreestarAds-Googleadmob', '~> 10.9.0.7'
  pod 'FreestarAds-Googleadmob/Facebook', '~> 10.9.0.7'
  pod "FreestarAds-Hyprmx", "~> 6.0.3.4"
  pod "FreestarAds-Ogury", "~> 2.1.0.3"
  pod "FreestarAds-Prebid", "~> 2.1.5.13"
  pod "FreestarAds-TAM", "~> 4.7.5.7"
  pod "FreestarAds-Unity", "~> 4.8.0.5"
  pod "FreestarAds-Yahoo", "~> 1.14.2.2"
  pod "FreestarAds-Nimbus", "~> 2.15.0.5"
  pod "FreestarAds-Smaato", "~> 22.1.3.1"
  pod "FreestarAds-Vungle", "~> 7.0.1.3"

```

Once you made the changes, save the `Podfile`, enter the `ios` directory in the terminal, and re-run `pod install`. Then open the `{YOUR_APP_NAME}.xcworkspace` file with Xcode.

The generated project will include an `Info.plist` file. If, when editing your `Podfile` (see above), you included either `FreestarAds-Googleadmob` or `FreestarAds-GAM` in the partner list, you will need to add your Google Application Identifier (received from Google) to the `Info.plist`; the app will not function without this:

```
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
```

There are also two flags that you can add to the plist to aid in development. To see test ads:
```
<key>CHP_TEST_ADS</key>
<string>enable</string>
```

Test ads do not generate revenue, remove this flag before submitting the app to the App Store.

To generate detailed logging from the Freestar SDK:
```
<key>CHP_LOGGING_ENABLE</key>
<string>true</string>
```

<blockquote>
❗⚠Warning: For both performance and security reasons, it is not advisable to have detailed logging in production apps. Remove the flag in the Info.plist before submitting to the App Store.
</blockquote>

When done, you may run your Flutter app on a connected iOS device!

# Summary 

Integrating Freestar Flutter plugin to display ads in your Flutter app is easy.  As mentioned, please see our [example main.dart](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/lib/main.dart)