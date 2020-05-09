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
Call this method to place the window ad on the screen.

warning:

1. This method is called for the first time after initialization.
2. If you want to update the position, call the `resetWindowAdFrameWith:width:rootViewController:` please.
3. If you want to show again after hiding, call the `ShowAgainAfterHiding` please.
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

// Make the windowAd's hidden value to Yes.
// Then the user can't see the ad in screen.
- (void)hiddenWindowAd;

// Make the windowAd's hidden value to No.
// Then the user will see the ad again.
- (void)showAgainAfterHiding;

- (void)destroyWindowAd;

```

### Implementing window ad events
```objective-c
#pragma mark - window ad delegate
/// Tells the delegate that an ad has been successfully loaded.
- (void)atmosplayWindowAdDidLoad:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidLoad"];
}
/// Tells the delegate that a request failed.
- (void)atmosplayWindowAd:(AtmosplayWindowAd *)windowAd DidFailWithError:(NSError *)error {
    NSString *errorStr = [[NSString alloc] initWithFormat:@"DidFailWithError,%@",error.description];
    [self addLog:errorStr];
}
/// Tells the delegate that user starts playing the ad.
- (void)atmosplayWindowAdDidStartPlaying:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidStartPlaying"];
}
/// Tells the delegate that the ad is being fully played.
- (void)atmosplayWindowAdDidEndPlaying:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidEndPlaying"];
}
// warning:
// if you receive this delegate, call `destroyWindowAd` first.
// then rebuild the window ad object by `initAndLoadAdWithAppID:adUnitID:`
// and when you receive the `atmosplayWindowAdDidLoad:` delegate, show ad at appropriate time.
- (void)atmosplayWindowAdDidFailToPlay:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidFailToPlay"];
}
/// Tells the delegate that the ad did animate off the screen.
- (void)atmosplayWindowAdDidDismissScreen:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidDismissScreen"];
}
/// Tells the delegate that the ad is clicked
- (void)atmosplayWindowAdDidClick:(AtmosplayWindowAd *)windowAd {
    [self addLog:@"atmosplayWindowAdDidClick"];
}
```