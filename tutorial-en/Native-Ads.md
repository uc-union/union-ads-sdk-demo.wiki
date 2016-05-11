## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Native ads are the type of ads Ad SDK can offer, where developers enjoy the greatest flexibility. Ad SDK only returns the relevant sources of the ads to the developer, and developer himself would decide the placement, size and layout of the ads. It should be noted that, because the SDK needs to deal with some events related to the ads internally, developers should associate the final View of the ads to the native ads via `registerViewForInteraction`.

When Native ads send out requests to designate the specific size for the ads using `AdRequestCoverImageSize` (the size of the image on the cover), the SDK would find the ads of the most suitable size.

> Note: Native ads will not load images by default，you can use `ImageDownloader` provided by the SDK to load images, if necessary.

Example codes are listed below, for a complete example please refer to **[NativeFragment.java][native-java]**

```java
final NativeAd nativeAd = new NativeAd(
        MainActivity.this);
nativeAd.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(UnionAd ad) {
        NativeAdAssets assets = nativeAd.getNativeAdAssets();
        // filter covers by user specified size
        NativeAdAssets.Image cover = ImageFilter.filter(assets.getCovers(), 480, 320);
        // download cover and display it on an ImageView(mIvCover), if download failed, use the fallback drawable
        Drawable fallback = null;// specify a fallback drawable here if you need to handler download failed case
        ImageDownloader.downloadAndDisplayImage(cover, mIvCover, fallback)
        /* ... */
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
        .pub("ssr@debugnative")
        .build();
nativeAd.loadAd(adRequest);
```

As shown above, after native ad loaded, you can use the helper class `ImageFilter` to filter out the most match cover, and use `ImageDownloader`
to download and display it on an ImageView if you like. 

## DEMO

Once you run the [demo project][demo-project-link] and show the native ad, you should see something like this:

![native-ads-example](https://github.com/uc-union/union-ads-sdk-demo/wiki/native-ads-example.png)

## Next Steps

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in Union Ad SDK.


[native-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/NativeFragment.java
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-demo
