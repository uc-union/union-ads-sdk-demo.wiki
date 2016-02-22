# Union广告SDK开发者接入文档 V2.1.0 


修订记录

|归档日期|版本|说明|作者|
|-------|----|----|----|
|2015-12-7|1.0.1|新建文档|广告SDK|
|2016-1-22|2.0.1|更新接口,删除Banner和NativeAd的show/hide接口|广告SDK|
|2016-2-2|2.1.0|增加部分广告网络接入说明|广告SDK|

#1.术语定义

|术语 / 定义|英文对应词|含义|
|--|--|--|
|开发者|App Developer	|应用开发者|
|广告提供商|AD Provider|广告提供商|
|渠道标识|Pub id|对应不同广告类型的标识.如使用banner、插屏广告，在设置渠道标识时就要设置对应类型的Pub id|

#2.功能简介
广告SDK 旨在帮助应用开发者简单，快捷的接入广告功能，应用开发者只需简单几步操作即可完成不同类型的广告接入。
目前广告SDK支持条幅广告（Banner)， 插屏广告(Interstitial Ad)以及原生广告(Native Ad)。

 - 条幅广告是以Android View的形式提供给应用开发者，开发者可以自定义其位置，大小。
 - 插屏广告是以插入型UI（半屏对话框或者全屏UI）的形式展现，用户需要完成该UI的交互之后才能回到应用界面。
 - 原生广告则是将广告素材（文字，图片等）提供给应用开发者，由开发者自定义其展现形式的广告。

#3.总体接入流程
如下为广告SDK接入开发流程，请严格按照流程接入。

```flow
pub_apply=>start: pub申请
setup_env=>operation: 开发环境搭建（加入工程，清单及权限）
access_api=>operation: 接入API
debug=>operation: 联调，测试
release=>operation: 产品发布上线

pub_apply->setup_env->access_api->debug->release
```
#4.环境配置
注意：AdSdk Library要求Android 11 及以上SDK。
目前Union广告SDK支持Facebook, Google和Union三个广告网络，开发者可以选择性的接入其中的一个或多个。
##4.1设置依赖工程及依赖库
接入不同广告网络需要执行的操作如下：
**Google:**
将Demo中的goole_play_service_lib工程导入Eclipse，并设置应用程序工程依赖此工程
**Facebook:**
拷贝Demo工程libs目录下的audiencenetwork-x.x.x.jar及
android-support-v4.jar
**Union:**
拷贝Demo工程libs目录下的unionads-x.x.x.jar
**注意：广告SDK本次发布支持的是FaceBook广告SDK的4.8.2版本，请不要下载其他版本替换。**
##4.2配置AndroidManifest.xml文件

 1. 加入相关权限设置 
```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```
 2. 在application节点中加入google ad和facebook
    ad相关的meta-data和Activity信息。
接入不同广告网络需要执行的操作如下：
**Google:**
在<Application>标签中加入以下子标签：
```
<meta-data
  android:name="com.google.android.gms.version"
  android:value="@integer/google_play_services_version" />
<activity
  android:name="com.google.android.gms.ads.AdActivity"
  android:configChanges="keyboard|keyboardHidden|orientation|
screenLayout|uiMode|screenSize|smallestScreenSize"
  android:theme="@android:style/Theme.Translucent" />
```
**Facebook:**
在<application>标签中加入以下子标签：
```
<activity
  android:name="com.facebook.ads.InterstitialAdActivity"
  android:configChanges="keyboardHidden|orientation|screenSize" />
```
**Union:**
无
##4.3配置代码混淆规则
接入不同广告网络需要在混淆配置文件中加入的内容如下：
**Google:**
```
# For Google Play Services
-keep public class com.google.android.gms.ads.**{
   public *;
}
# For ads classes
-keep public class com.google.ads.**{
   public *;
}
```
**Facebook:**
在<application>标签中加入以下子标签：
```
#For Facebook classes
-keep public class com.facebook.ads.**{
   public *;
}
```
**Union:**
```
-keep public class au.gp.** { *; }
-dontwarn com.ucweb.union.**
-keep class com.ucweb.union.** { *; }
```
#5. API接口说明

##5.1 API使用说明

**注意：必须在应用程序Application的onCreate中调用UnionAdsSdk.start以启动和初始化广告SDK，如果没有Application,请创建一个。**

###5.1.1 条幅广告(Banner)
**注意： 目前条幅广告仅支持源码调用方式的API, 不支持直接在xml文件中配置的使用方式。**
广告SDK以AndroidView的形式提供条幅广告，以方便应用开发者可以灵活的设置广告的位置和大小。
条幅广告的使用代码示例如下：
```
final BannerAdView adView = new BannerAdView (MainActivity.this);
adView.setAdListener(new AdListener() {
    @Override
    public void onAdOpened(UnionAd arg0) {}
    @Override
    public void onAdLoaded(UnionAd arg0) {}
    @Override
    public void onAdError(UnionAd arg0,AdError arg1) {}
    @Override
    public void onAdClosed(UnionAd arg0) {}
    @Override
    public void onAdClicked(UnionAd arg0) {}
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub("ssr@magicdimMediationBanner")
        .build();
adView.loadAd(adRequest);
```
###5.1.2 插屏广告(Interstitial)
广告SDK以弹出对话框获或全屏UI的形式提供插屏广告。
插屏广告的使用代码示例如下：
**注意：在onAdLoaded的时候要调用广告InterstitialAd的show方法，否则广告不会展示。**
```
final InterstitialAd interstitial = new InterstitialAd(MainActivity.this);  
interstitial.setAdListener(new AdListener() {
    @Override
    public void onAdOpened(UnionAd arg0) {}
    @Override
    public void onAdLoaded(UnionAd arg0) {
        interstitial.show();
    }
    @Override
    public void onAdError(UnionAd arg0,AdError arg1) {}
    @Override
    public void onAdClosed(UnionAd arg0) {}
    @Override
    public void onAdClicked(UnionAd arg0) {}
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub("ssr@magicdimMediationInt")
        .build();
interstitial.loadAd(adRequest);
```
###5.1.3 原生广告(Native Ad)
原生广告是广告SDK提供的可定制性最强的广告，广告SDK只将广告相关的资源返回给应用开发者，由应用开发者自定义其位置，大小和排版。需要注意的是，由于广告SDK内部需要处理一些广告相关的事件，需要应用开发者通过**registerViewForInteraction**将最终展现广告的View与原生广告关联起来。
原生广告在发起请求的时候如果使用AdRequestOption.requestCoverImageSize指定广告的大小（广告封面大图的大小），广告SDK会找出与该尺寸最接近的广告返回。
默认情况下，原生广告是会下载好封面大图的图片资源（如果有）的，如果在发起请求的时候指定不需要请求封面大图(使用AdRequestOption.requestExtraResource)，则广告SDK就不会下载该封面大图，用户需要自行下载。

原生广告的使用代码示例如下：
```
final NativeAd nativeAd = new NativeAd(
        MainActivity.this);
nativeAd.setAdListener(new AdListener() {
    @Override
    public void onAdOpened(UnionAd arg0) {}
    @Override
    public void onAdLoaded(UnionAd arg0) {
        demoNativeAdView.refreshData(nativeAd.getNativeAdAssets());    }
    @Override
    public void onAdError(UnionAd arg0, AdError arg1) { }
    @Override
    public void onAdClosed(UnionAd arg0) {}
    @Override
    public void onAdClicked(UnionAd arg0) {}
});
AdRequest adRequest = AdRequest.newBuilder()
        .pub("ssr@magicdimMediationNative")
        .testDeviceId("AA530D8B0E733C16F937E17EBF757DF6")
        .withOption(AdRequestOption.newNativeBuilder()
                          .requestCoverImageSize(300, 50)
                          .requestExtraResource(true)
                          .build())
        .build();
nativeAd.loadAd(adRequest);
```
DemoNativeAdView实现如下，具体可参考Demo:
**注意：红色字体部分，包括设置将广告与展示广告的View相关联的逻辑。**
```
public class DemoNativeAdView extends FrameLayout {
	private LinearLayout mContainer;

	private TextView mTvTitle;
	private TextView mTvDescription;
	private ImageView mIvIcon;
	private ImageView mIvCover;
	private NativeAd mNativeAd;

	public DemoNativeAdView(Context context) {
		super(context);
		initView(context);
	}

	public void attach(NativeAd nativeAd) {
		mNativeAd = nativeAd;
	}

	private void initView(Context context) {
		mTvTitle = new TextView(context);
		mTvDescription = new TextView(context);
		mIvIcon = new ImageView(context);
		mIvCover = new ImageView(context);
		mContainer = new LinearLayout(context);
		{
			mContainer.setOrientation(LinearLayout.VERTICAL);
			LinearLayout.LayoutParams wwll = new LinearLayout.LayoutParams(
					LinearLayout.LayoutParams.WRAP_CONTENT,
					LinearLayout.LayoutParams.WRAP_CONTENT);
			mContainer.addView(mTvTitle, wwll);
			mContainer.addView(mTvDescription, wwll);
			mContainer
					.addView(mIvIcon, new LinearLayout.LayoutParams(100, 100));
			mContainer
					.addView(mIvCover, new LinearLayout.LayoutParams(300, 50));
		}

		addView(mContainer);
	}

	public void refreshData(NativeAdAssets info) {
		if (mNativeAd != null) {
			mNativeAd.registerViewForInteraction(this, mTvTitle,
					mTvDescription, mIvIcon, mIvCover);
		}
		if (info != null) {
			mTvTitle.setText("Title:" + info.getTitle());
			mTvDescription.setText("Description:" + info.getDescription());

			UIUtils.setBackgroundDrawable(mIvIcon,
					info.getIcon() == null ? null : info.getIcon()
							.getDrawable());
			UIUtils.setBackgroundDrawable(mIvCover,
					info.getCover() == null ? null : info.getCover()
							.getDrawable());
		}
	}
}
```
##5.2 API相关接口类及参数说明
###5.2.1 UnionAdsSdk
UnionAdsSdk是广告SDK的初始化控制类，主要用于对SDK的初始化， 必须在程序Application的onCreate中调用。

主要接口及参数说明：
接口：
使用：
参数：
返回值

###5.2.2 AdRequest

###5.2.3 UnionAd

###5.2.4 AdListener

###5.2.5 AdError

###5.2.6 BannerAdView

###5.2.7 InterstitialAd

###5.2.8 NativeAd

###5.2.9 NativeAdAssets

###5.2.10 NativeAdRequestOptionBuilder

#6.打包发布

##6.1 打包前检查

##6.2 测试

###6.2.1测试注意事项	

###6.2.2测试方法

#7.常见问题

##7.1 环境配置问题

###7.1.1 广告SDK使用哪种字符编码

###7.1.2 广告SDK兼容Android系统SDK的哪些版本

###7.1.3 渠道ID错误使用

###7.1.4 全新安装首次启动崩溃

##7.2 联系我们


