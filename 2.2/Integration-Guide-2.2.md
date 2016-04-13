### Integration Guide - 2.2

***

# 1.术语定义

|术语 / 定义|英文对应词|含义|
|---|:---:|---|
|开发者|App Developer|应用开发者|
|广告提供商|Ad Provider|广告提供商|
|广告位标识|Pub|对应不同广告位的标识|

# 2.功能简介
广告SDK 旨在帮助应用开发者简单，快捷的接入广告功能，应用开发者只需简单几步操作即可完成不同类型的广告接入。
目前广告SDK支持条幅广告（Banner)， 插屏广告(Interstitial Ad)以及原生广告(Native Ad)。

 - 条幅广告是以Android View的形式提供给应用开发者，开发者可以自定义其位置，大小。
 - 插屏广告是以插入型UI（半屏对话框或者全屏UI）的形式展现，用户需要完成该UI的交互之后才能回到应用界面。
 - 原生广告则是将广告素材（文字，图片等）提供给应用开发者，由开发者自定义其展现形式的广告。

# 3.总体接入流程
如下为广告SDK接入开发流程，请严格按照流程接入。

![接入流程图](https://github.com/uc-union/union-ads-sdk-demo/wiki/jieru-sequence.png)

# 4.环境配置

> 最低系统要求为Android 11。    

**Note: SDK is in the aar format, and will be released on [GitHub](https://github.com/uc-union/union-ads-maven-repository)**

## 4.1. Android Studio (Highly recommended)

> If you employ Eclipse as the development environment, please go to [4.2. Eclipse](#42-eclipse)

Add the following `repositories` info to `build.gradle`

```gradle
repositories {
    maven {
        url 'https://raw.githubusercontent.com/uc-union/union-ads-maven-repository/master'
    }
}
```

Add`dependencies` dependency

```gradle
dependencies {
    compile 'com.ucweb.union.ads:unionads:2.2.+'
}
```

**For more details [build.gradle][global-gradle] & [app/build.gradle][app-gradle]**

## 4.2. Eclipse

> Note：If you use Android Studio, you can skip this section.

Download aar to local directory and decompress, you'll get the following directory layout.

```
unionads_xxx.aar
    |--(Directories)
    |--AndroidManifest.xml
    |--proguard.txt
    |--classes.jar
```

Follow the steps below,

1. Rename `classes.jar` to `unionads.jar`, and put it in the `libs` directory

2. Merge `AndroidManifest.xml` into `AndroidManifest.xml` of the developer's project

3. Merge `proguard.txt` into `proguard.pro` of the developer's project.

## 4.3. Aggregate third-party ad network inventory

Union Ad SDK supports the aggregation of inventories of Facebook and AdMob, you can choose to aggregate one or more of them based on your needs.

- **[[Facebook Aggregation Guide]]**
- **[[AdMob Aggregation Guide]]**

# 5. 广告API接入说明

**详细的API说明详见 [[API说明-2.2]]**

## 5.1. Initialize SDK

Use `UnionAdsSdk.start()` in `onCreate()` of `Application` to activate and initialize Ad SDK

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        ...
        UnionAdsSdk.start(this);
    }
}
```

>Note：If `Application` is not defined by the app，you need to derive one and define it in `AndroidManifest.xml`

**For more sample codes, please refer to：[UnionAdsSdkSampleApp][app-java] & [AndroidManifest.xml][app-android-manifest-xml]**

### 5.2. 条幅广告(Banner)

条幅广告是以Android的`View`的形式提供,以方便应用开发者可以灵活的设置广告的位置和大小。

条幅广告的使用代码示例如下：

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

>Note： Currently, banner ads only support using API via source-code. Banner ads do not support using API through direct configuration in xml file. 

**For more sample codes, please refer to：[BannerFragment][banner-java]**

### 5.3. 插屏广告(Interstitial)

广告SDK以弹出对话框获或全屏UI的形式提供插屏广告。

插屏广告的使用代码示例如下：

```java
final InterstitialAd interstitial = new InterstitialAd(MainActivity.this);  
interstitial.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(UnionAd ad) {
        interstitial.show();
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
        .pub("ssr@debuginterstitial")
        .build();
interstitial.loadAd(adRequest);
```

>注意：在`onAdLoaded`的时候要调用广告**InterstitialAd**的`show()`方法，否则广告不会展示。   

**For more sample codes, please refer to：[InterstitialFragment][interstitial-java]**

### 5.4. 原生广告(Native Ad)

原生广告是广告SDK提供的可定制性最强的广告，广告SDK只将广告相关的资源返回给应用开发者，由应用开发者自定义其位置，大小和排版。需要注意的是，由于广告SDK内部需要处理一些广告相关的事件，需要应用开发者通过**registerViewForInteraction**将最终展现广告的View与原生广告关联起来。

原生广告在发起请求的时候如果使用`AdRequestOption.requestCoverImageSize()`指定广告的大小（广告封面大图的大小），广告SDK会找出与该尺寸最接近的广告返回。

>Note：Native ads will not load images by default，you can use `ImageDownloader` provided by the SDK to load images, if necessary.

原生广告的使用代码示例如下：

```java
final NativeAd nativeAd = new NativeAd(
        MainActivity.this);
nativeAd.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded(UnionAd ad) {
        NativeAdAssets assets = nativeAd.getNativeAdAssets();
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

**For more sample codes, please refer to: [NativeFragment][native-java]**

# 6. FAQ

**详见 [[FAQ]]**


[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml
[app-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/UnionAdsSdkSampleApp.java
[banner-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/BannerFragment.java
[interstitial-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/InterstitialFragment.java
[native-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/NativeFragment.java
