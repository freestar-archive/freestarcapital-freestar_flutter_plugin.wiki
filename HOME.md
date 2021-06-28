Welcome to the freestar_flutter_plugin wiki!

Add Freestar Ads Mediation to your Flutter app.  Supported on Android.  iOS coming soon.

# Getting Started

Follow these steps to integrate Freestar Flutter plugin (`freestar_flutter_plugin`) package into your Flutter app.  The first step will be Dart setup.  The Android and iOS sub-sections will follow. 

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

### Interstitial Ads (Fullscreen ads)

Make sure to implement the `InterstitialAdListener` interface. E.g.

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
_interstitialAd.interstitialAdListener = myInterstitialAdListener; //if not already set
_interstitialAd.placement = 'optional-placement';  //optional placement or simply omit if not needed

//optional targeting parameters
Map targetingParams = Map();
targetingParams["my-targeting-param1"] = "example value 1";
targetingParams["my-targeting-param2"] = "example value 2";
_interstitialAd.targetingParams = targetingParams; //optional targeting params or simply omit if not needed

_interstitialAd.loadAd();  //fetches highest-paying mediation partner ad-fill
</pre>

When you receive the `onInterstitialLoaded` callback, the interstitial ad is ready to be shown:
<pre>
_interstitialAd.showAd();  //Display fullscreen interstitial ad
</pre>