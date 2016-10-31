## Integration Guide

> Note: Be sure that SDK is **initialzed** correctly, see [[Initialize SDK]].

Native Ad Template is the native template with style that most widely used. It's more simple than native ad. Union Ads SDK supply Native Ad Template in the form of Android `View`. Although the style and size are fixed, the theme can be customized. Developer can set the font , text color ,background color of Native Ad Template.

The sample code for use of Native Ad Template is as follows, refer to **[NativeTemplateFragment.java][native-tm-java]** for more details.

```java
Typeface font = Typeface.create(Typeface.SANS_SERIF, Typeface.BOLD);
AdRequestOption option = AdRequestOption.newNativeTemplateBuilder()
                                        .backgroundColor(Color.BLACK)
                                        .btnBackgroundColor(Color.BLUE)
                                        .btnTextColor(Color.RED)
                                        .descriptionTextColor(Color.GRAY)
                                        .titleTextColor(Color.RED)
                                        .typeFace(font)
                                        .build();
final NativeTemplateAd nativeAd = new NativeTemplateAd( MainActivity.this);
parentView.addView(nativeAd);//add nativeAd to the UI tree.
nativeAd.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(Ad ad) {
    }
    @Override
    public void onAdClosed(Ad ad) {
    }
    @Override
    public void onAdShowed(Ad ad) {
    }
    @Override
    public void onAdClicked(Ad ad) {
    }
    @Override
    public void onAdError(Ad ad, AdError adError) {
    }
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub(<Pub>)
        .withOption(option)
        .build();
nativeAd.loadAd(adRequest);
```

> Note:

> 1. NativeTemplateAd is a normal Android `View`, don't forget to add it into UI tree.

> 2. `<Pub>` is a unique id for the ad placement, please get it from uc union manager console or your BD

## DEMO

Once you run the [demo project][demo-project-link] and show the native ad template, you should see something like this:

![Native Ad Template(SmallSize)示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/native-template-small-example.png)
![Native Ad Template(MediumSize)示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/native-template-medium-example.png)
![Native Ad Tem(LargeSize)示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/native-template-large-example.png)

## Next Steps

- See [[FAQ]] to know about the frequently asked questions.

- See [[API reference]] to explore all APIs in Union Ad SDK.


[native-tm-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/NativeTemplateFragment.java
[demo-project-link]: https://github.com/uc-union/union-ads-sdk-demo

