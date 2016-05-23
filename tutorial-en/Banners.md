## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Banner ad is provided to dvelopers in the form of Android `View`. Developers can set its placement and size with great flexibility.

Example codes are listed below, for a complete example please refer to **[BannerFragment.java][banner-java]**

```java
final BannerAdView adView = new BannerAdView(MainActivity.this);
adView.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(UnionAd ad) {
    }
    @Override
    public void onAdClosed(UnionAd ad) {
    }
    @Override
    public void onAdShowed(UnionAd ad) {
    }
    @Override
    public void onAdClicked(UnionAd ad) {
    }
    @Override
    public void onAdError(UnionAd ad, AdError adError) {
    }
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub("ssr@debugbanner")
        .build();
adView.loadAd(adRequest);
```

> NOTE:

> 1. Banner ads only support using API via source-code. **Banner ads do not support using API through direct configuration in xml file**.

> 2. **ssr@debugbanner** is a test id, **be sure that use the one which developer applied for in product code**.

## DEMO

Once you run the [demo project][demo-project-link] and show the banner ad, you should see something like this:

![banner-example](https://github.com/uc-union/union-ads-sdk-demo/wiki/banner-example.png)

## Next Steps

- Follow our guide on [[Interstitial]] to add interstitial ads in your app.

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in Union Ad SDK.


[banner-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/BannerFragment.java
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-demo
