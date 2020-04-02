## Initialization and request window ad 
```objective-c
#import <AtmosplayAds/AtmosplayWindowAd.h>
@interface AtmosplayWindowAdViewController () <AtmosplayWindowAdDelegate>
@property (nonatomic) AtmosplayWindowAd *windowAd;
@end

// Initialization and request window ad
// AppID: your app id
// AdUnitID： your ad unit id
self.windowAd = [[AtmosplayWindowAd alloc] initAndLoadAdWithAppID:@"Your_App_ID" 
                                                         adUnitID:@"Your_AdUnit_ID"];
self.windowAd.delegate = self;
```

### Show window ad 
```objective-c
// show window ad
// Before showing, please set the position coordinates and the width of the window
// point：position of the window ad
// width：width of the window ad
// transformAngle： transform angle of the window ad
// rootViewController：the vc will show the window ad
float x = 20.0;
float y = 100.0;
float angel = 5;
float width = 150;
    
if (self.windowAd.isReady) {
  [self.windowAd showWindowAdWith:CGPointMake(x, y)
                            width:width
                   transformAngle:angel
               rootViewController:self];
}
```

### Update window ad position 
```objective-c
// Update window ad position 
// point：position of the window ad
// width：width of the window ad
// transformAngle： transform angle of the window ad
// rootViewController：the vc will show the window ad
float x = 20.0;
float y = 100.0;
float angel = 5;
float width = 150;
[self.windowAd resetWindowAdFrameWith:CGPointMake(x, y) width:width transfromAngle:angel rootViewController:self];
```

### Other method
```objective

- (void)pauseVideo;

- (void)resumeVideo;

- (void)hiddenWindowAd;

- (void)showAgainAfterHiding;

- (void)destroyWindowAd;

```

### Implementing window ad events
```objective-c
#pragma mark - Float Ad Delegate
/// Tells the delegate that an ad has been successfully loaded.
- (void)atmosplayFloatAdDidLoad:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidLoad"];
}
/// Tells the delegate that a request failed.
- (void)atmosplayFloatAd:(AtmosplayFloatAd *)floatAd DidFailWithError:(NSError *)error {
    NSString *errorString = [[NSString alloc] initWithFormat:@"DidFailWithError %@",error.description];
    [self addLog:errorString];
}
/// Tells the delegate that the user should be rewarded.
- (void)atmosplayFloatAdDidRewardUser:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidRewardUser"];
}
/// Tells the delegate that user starts playing the ad.
- (void)atmosplayFloatAdDidStartPlaying:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidStartPlaying"];
}
/// Tells the delegate that the ad is being fully played.
- (void)atmosplayFloatAdDidEndPlaying:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidEndPlaying"];
}
/// Tells the delegate that the landing page did present on the screen.
- (void)atmosplayFloatAdDidPresentLandingPage:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidPresentLandingPage"];
}
/// Tells the delegate that the ad did animate off the screen.
- (void)atmosplayFloatAdDidDismissScreen:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidDismissScreen"];
}
/// Tells the delegate that the ad is clicked
- (void)atmosplayFloatAdDidClick:(AtmosplayFloatAd *)floatAd {
    [self addLog:@"atmosplayFloatAdDidClick"];
}
```