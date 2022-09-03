## Getting started
### Pre-requisite
- Xcode 12.0 & above 
- iOS version 9 & above
- Publisher Id, Ad unit & ad size(Please contact account manager for same)

### Integrate SDK
- Download & add LemmaSDK.xcframework to your project
- Just drag-drop the LemmaSDK.xcframework to your project
- Add following frameworks to your project
  - CoreLocation.framework
  - AdSupport.framework
  - CoreTelephony.framework
  - WebKit.framework
- Disable ATS
![image](https://user-images.githubusercontent.com/48747866/134802992-a40edc7d-7c55-4418-af90-9eed3f4b4ae3.png)

### Request App Tracking Transparency (ATT) authorization / Give Access IDFA permission 
To display the App Tracking Transparency authorization request for accessing the IDFA, update your Info.plist to add the 

```
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver relevant ads to you.</string>
```
To present the authorization request, call [requestTrackingAuthorizationWithCompletionHandler:](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/3547037-requesttrackingauthorization). It's recommended to wait for the completion callback prior to loading ads.

```
#import <AppTrackingTransparency/AppTrackingTransparency.h>
...
- (void)requestIDFA {
  [ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
    // Tracking authorization completed. Start loading ads here.
  }];
}
```
> To see test ads on iOS 14 please run the app on actual device & give ATT authorization

### SKAdNetwork settings to track conversions
Lemma SDK supports Apple's SKAdNetwork 2.0, which allows mobile apps to install attribution for demand partners buying in-app inventory from running iOS 14

You must update the SKAdNetworkItems key with additional network ID dictionary entries in your app's Info.plist to enable install attribution.

Include ad network IDs in your [information property](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html) list, as per the below example.

```
<array>
 <dict>
   <key>SKAdNetworkIdentifier</key>
   <string>294l99pt4k.skadnetwork</string>
 </dict>
 <dict>
   <key>SKAdNetworkIdentifier</key>
   <string>74b6s63p6l.skadnetwork</string>
 </dict>
</array>
```
> Please contact an account manager to get the complete list of SKAdnetwork IDs


## Banner Ads
### Showing banner ads
1. Import LemmaSDK
2. Create Lemma ad request & Banner View instance 
3. Set frame to banner view
4. Set the delegate
5. Load Ad

```
    LMAdRequest *request = [LMAdRequest new];
    request.publisherId = @"PUB_ID";
    request.adunitId = @"AD_UNIT_ID";

    LMBannerView *banner = [[LMBannerView alloc] initWithAdRequest:request andAdSize:CGSizeMake(640, 360)];
    
    banner.frame = CGRectMake(30, 100, 320, 50);

    banner.delegate = self;
    
    [self.view addSubview:banner];
    [banner loadAd];

```

### Optional delegate methods
```
/// Indicates ad successfully loaded and rendered.
- (void)bannerViewDidReceiveAd:(LMBannerView *)bannerView;

/// Indicates ad failed to load/render the add, gives error details
- (void)bannerView:(LMBannerView *)bannerView
didFailToReceiveAdWithError:(NSError *_Nullable)error;

/// Indicates ad interactions will results in modal presentation convering the screen
- (void)bannerViewWillPresentModal:(LMBannerView *)bannerView;

/// Indicates ad interactions will results in modal dismissal
- (void)bannerViewDidDismissModal:(LMBannerView *)bannerView;

```

## In Banner Ads
### Showing in-banner ads
1. Import LemmaSDK
2. Create Lemma ad request & InBanner View instance 
3. Set frame to banner view
4. Set the delegate
5. Load Ad

```
    LMAdRequest *request = [LMAdRequest new];
    request.publisherId = @"PUB_ID";
    request.adunitId = @"AD_UNIT_ID";

    LMBannerView *banner = [[LMInBannerVideo alloc] initWithAdRequest:request andAdSize:CGSizeMake(640, 360)];
    
    banner.frame = CGRectMake(30, 100, 320, 50);

    banner.delegate = self;
    
    [self.view addSubview:banner];
    [banner loadAd];

```

### Start playing ad
After ad is loaded call `playAd` in 'bannerViewDidReceiveAd' callback
```objC
-(void)bannerViewDidReceiveAd:(LMInBannerVideo *)bannerView {
    [bannerView playAd];
    NSLog(@"Ad received successfully");
}
```

### Optional delegate methods
```
/// Indicates ad successfully loaded and rendered.
- (void)bannerViewDidReceiveAd:(LMInBannerVideo *)bannerView;

/// Indicates ad failed to load/render the add, gives error details
- (void)bannerView:(LMInBannerVideo *)bannerView
didFailToReceiveAdWithError:(NSError *_Nullable)error;

// Indicatees Playback finished
- (void)bannerViewDidFinishPlayingAd:(LMInBannerVideo *)bannerView; 

/// Indicates ad interactions will results in modal presentation convering the screen
- (void)bannerViewWillPresentModal:(LMInBannerVideo *)bannerView;

/// Indicates ad interactions will results in modal dismissal
- (void)bannerViewDidDismissModal:(LMInBannerVideo *)bannerView;

```

## Interstitial Ad
1. Import LemmaSDK
2. Create Lemma ad request & LMInterstitialAd instance 
3. Set the delegate
4. Load Ad

```
    LMAdRequest *request = [LMAdRequest new];
    request.publisherId = @"PUB_ID";
    request.adunitId = @"AD_UNIT_ID";

    self.instlAd = [[LMInterstitialAd alloc] initWithAdRequest:request];
    

    self.instlAd.delegate = self;
    
    [self.instlAd addSubview:banner];
    [self.instlAd loadAd];

```

### Showing Ad
After receiving success ad callback, show the interstitial ad
```
- (void)interstitialDidReceiveAd:(LMInterstitialAd *)interstitial {
    [interstitial showFromViewController:self];
}
```

### Enable video 
You can use the same interstitial APIs to show full-screen video ads, set switchToVideo API to 'YES'
```objC
     self.instlAd.switchToVideo = YES;
```
> Make sure you use adunit ad related to video demand, after setting the switchToVideo to YES


### Other Delegate methods
```
/// Indicates ad failed to load/render the add, gives error details
- (void)interstitial:(LMInterstitialAd *)interstitial
didFailToReceiveAdWithError:(NSError *_Nullable)error;

/// Indicates ad will be presented on the screen
- (void)interstitialWillPresentAd:(LMInterstitialAd *)interstitial;

/// Indicates ad dismissed from the screen
- (void)interstitialDidDismissAd:(LMInterstitialAd *)interstitial;

/// Indicates ad interactions resulted in app switch
- (void)interstitialWillLeaveApplication:(LMInterstitialAd *)interstitial;

/// Indicates ad click
- (void)interstitialDidClickAd:(LMInterstitialAd *)interstitial;

```

## Enable logging
Use below API to enable full SDK loggin
```objC
[LMLog setLevel:LMLogLevelAll];
```