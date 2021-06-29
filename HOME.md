Welcome to the freestar_flutter_plugin wiki!

Add Freestar Ads Mediation to your Flutter app.  Supported on Android.  iOS coming soon.

# Run our sample

A great way to become familiar with Freestar mediation is to run our sample app.

1) First step: install the Flutter development environment by Google!

2) Connect an Android device to your computer.

3) Open command-shell or terminal window and:

`git clone https://github.com/freestarcapital/freestar_flutter_plugin`

`cd freestar_flutter_plugin/example`

`flutter run `   

**Note**: Criteo test ads are showing blanks right now, so be sure to de-select `Criteo` from the partner chooser dialog.

# Getting Started

Follow these steps to integrate Freestar Flutter plugin (`freestar_flutter_plugin`) package into your Flutter app.  The first step will be Dart setup.  The Android and (iOS coming soon) sub-sections will follow. 

## Dart Setup

The following are essentially excerpts from our [example main.dart](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/lib/main.dart)
Please take a look to see how easy it is to integrate Freestar mediation.

### Initialize Freestar

<pre>
import 'package:freestar_flutter_plugin/freestar_flutter_plugin.dart';
</pre>

In your `initState` method, setup Freestar with the following test keys:

<pre>
FreestarFlutterPlugin.enableLogging(true);        //set false for production
FreestarFlutterPlugin.enableTestMode(true);       //set false for production
FreestarFlutterPlugin.enablePartnerChooser(true); //set false for production

if (defaultTargetPlatform == TargetPlatform.android) {
  FreestarFlutterPlugin.init("XqjhRR"); //Android Test Key
} else if (defaultTargetPlatform == TargetPlatform.iOS) {
  FreestarFlutterPlugin.init("P8RIA3");  //iOS Test Key
}
</pre>

### Interstitial Ad (Fullscreen ad)

Make sure to implement the `InterstitialAdListener` interface.  For example:

<pre>
class _MyAppState extends State<MyApp>
    implements InterstitialAdListener
</pre>

Declare/Instantiate `InterstitialAd`

<pre>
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
</pre>

When you receive the `onInterstitialAdLoaded` callback, the interstitial ad is ready to be shown:
<pre>
_interstitialAd.showAd();  //Display fullscreen interstitial ad
</pre>

### Rewarded Ad (Fullscreen ad)

Make sure to implement the `RewardedAdListener` interface.  For example:

<pre>
class _MyAppState extends State<MyApp>
    implements RewardedAdListener
</pre>

Declare/Instantiate `RewardedAd`

<pre>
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
</pre>

When you receive the `onRewardedAdLoaded` callback, the Rewarded ad is ready to be shown:

<pre>

//secret - the secret string you want to secure your reward with
//userId - your user id string.  can use empty string ""
//rewardType - can be "Gold" or "Coins" or whatever your virtual currency may be!
//rewardAmount - whatever string amount your user will be rewarded with

_rewardedAd.showAd("my-secret-12345", "myUserId-12345", "V-Bucks", "100");  //Display fullscreen Rewarded ad
</pre>

When `onRewardedAdCompleted` is called, this indicates the user has completed viewing the fullscreen rewarded to the end.

### Banner Ad

The following banner ad sizes are supported:

<pre>
BannerAd.AD_SIZE_BANNER_320x50
BannerAd.AD_SIZE_MREC_300x250
BannerAd.AD_SIZE_LEADERBOARD_728x90   (for tablet devices)
</pre>

Make sure to implement the `BannerAdListener` interface.  For example:

<pre>
class _MyAppState extends State<MyApp>
    implements BannerAdListener
</pre>

Declare/Instantiate `BannerAd`

<pre>
BannerAd _bannerAd = new BannerAd(); 

// Another way:
BannerAd _bannerAd = BannerAd.from('optional-placement', BannerAd.AD_SIZE_BANNER_320x50, myRewardedAdListener, false);

//The last parameter is `doAutoloadWhenCreated` (see below for reference)
</pre>

### Add BannerAd to your UI

Add the BannerAd to your Scaffold or UI hierarchy:

<pre>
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
</pre>

Banner ad also supports optional targeting parameters:
<pre>
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_bannerAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_bannerAd.loadAd();  //fetches highest-paying mediation partner ad-fill
</pre>

When the a fill is received, the BannerAd will automatically display in the position where it was added to the UI and `onBannerAdLoaded` will be called.

### Native Ad

Native Ads are supported.  Out of the box, native ads support two general sizes:
<pre>
NativeAd.NATIVE_TEMPLATE_SMALL    AND
NativeAd.NATIVE_TEMPLATE_MEDIUM
</pre>

Make sure to implement the `NativeAdListener` interface.  For example:

<pre>
class _MyAppState extends State<MyApp>
    implements NativeAdListener
</pre>

Declare/Instantiate `NativeAd`

<pre>
NativeAd _nativeAd = new NativeAd(); 

// Another way:
NativeAd _nativeAd = NativeAd.from('optional-placement', NativeAd.NATIVE_TEMPLATE_SMALL, myNativeAdListener, false);

//The last parameter is `doAutoloadWhenCreated` (see below for reference)
</pre>

### Add NativeAd to your UI

Add the NativeAd to your Scaffold or UI hierarchy:

<pre>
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
</pre>

Native ad also supports optional targeting parameters:
<pre>
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_nativeAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_nativeAd.loadAd();  //fetches highest-paying mediation partner ad-fill
</pre>

When the a fill is received, the NativeAd will automatically display in the position where it was added to the UI and `onNativeAdLoaded` will be called.


## Android Setup

Add this [section](https://github.com/freestarcapital/SDK_documentation_Android/wiki/Freestar-Ads-Mediation---Android#androidmanifestxml) to your app AndroidManifest.xml.  More specifically, just the `meta-data` tags.  Using our example, this would be the path of the file to edit: `freestar_flutter_plugin/example/android/app/src/main/AndroidManifest.xml`

When done, you may run your Flutter app on a connected Android device!

# Summary 

Integrating Freestar Flutter plugin to display ads in your Flutter app is easy.  As mentioned, please see our [example main.dart](https://github.com/freestarcapital/freestar_flutter_plugin/blob/main/example/lib/main.dart)