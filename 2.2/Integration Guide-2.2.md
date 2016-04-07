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

**注意：SDK采用aar格式, 并且发布在 [GitHub](https://github.com/uc-union/union-ads-maven-repository)**

## 4.1. Android Studio (强烈推荐)

> 如使用Eclipse作为开发环境，请直接阅读 [4.2. Eclipse](#42-eclipse)

在`build.gradle`文件中加入下述`repositories`信息

```gradle
repositories {
    maven {
        url 'https://raw.githubusercontent.com/uc-union/union-ads-maven-repository/master'
    }
}
```

添加`dependencies`依赖

```gradle
dependencies {
    compile 'com.ucweb.union.ads:unionads:2.2.+'
}
```

**详见 [build.gradle][global-gradle] & [app/build.gradle][app-gradle]**

## 4.2. Eclipse

> 注意： 如果开发者是使用Android Studio，可以跳过本节

把aar下载到本地并解压得到如下目录布局

```
unionads_xxx.aar
    |--(目录)
    |--AndroidManifest.xml
    |--proguard.txt
    |--classes.jar
```

并按照下述步骤操作:

1. 将`classes.jar`改名成`unionads.jar`并放到`libs`目录中

2. 将`AndroidManifest.xml`的内容合并到应用开发者自己工程的`AndroidManifest.xml`中

3. 将`proguard.txt`的内容合并到应用开发者自己工程的`proguard.pro`中

## 4.3. 聚合第三方广告网络

Union广告SDK支持聚合Facebook和AdMob的广告,开发者可根据自己的需求选择聚合其中的一个或多个。

- **[[Facebook聚合指南]]**
- **[[AdMob聚合指南]]**

# 5. 广告API接入说明

**详细的API说明详见 [[API说明-2.2]]**

## 5.1. 初始化SDK

必须在应用程序`Application`的`onCreate()`中调用`UnionAdsSdk.start()`以启动和初始化广告SDK

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        ...
        UnionAdsSdk.start(this);
    }
}
```

>注意：如果应用没有定义`Application`，需要自己派生一个并在`AndroidManifest.xml`中定义

**更多例子代码请参考：[UnionAdsSdkSampleApp][app-java] & [AndroidManifest.xml][app-android-manifest-xml]**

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

>注意： 目前条幅广告仅支持源码调用方式的API, 不支持直接在xml文件中配置的使用方式。   

**更多例子代码请参考：[BannerFragment][banner-java]**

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

**更多例子代码请参考：[InterstitialFragment][interstitial-java]**

### 5.4. 原生广告(Native Ad)

原生广告是广告SDK提供的可定制性最强的广告，广告SDK只将广告相关的资源返回给应用开发者，由应用开发者自定义其位置，大小和排版。需要注意的是，由于广告SDK内部需要处理一些广告相关的事件，需要应用开发者通过**registerViewForInteraction**将最终展现广告的View与原生广告关联起来。

原生广告在发起请求的时候如果使用`AdRequestOption.requestCoverImageSize()`指定广告的大小（广告封面大图的大小），广告SDK会找出与该尺寸最接近的广告返回。

>注意：默认情况下，原生广告不会加载图片资源，如有需要，应用开发者可以使用SDK提供的`ImageDownloader`来加载图片资源。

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

**更多例子代码请参考：[NativeFragment][native-java]**

# 6. 常见问题

**详见 [[常见问题]]**


[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml
[app-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/UnionAdsSdkSampleApp.java
[banner-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/BannerFragment.java
[interstitial-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/InterstitialFragment.java
[native-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/NativeFragment.java
