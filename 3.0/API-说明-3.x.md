## UnionAdsSdk

UnionAdsSdk是广告SDK的初始化控制类，主要用于对SDK的初始化， 必须在程序`Application`的`onCreate()`中调用。

主要接口及参数说明:

***

```java
public static void start(Context context, String appKey)
```

**使用**: 广告SDK的初始化函数， 在Android应用程序`Application`的`onCreate`里调用

**参数**:

`context`: Android应用的Application Context

`appKey`: 应用的唯一标识

***

## AdRequest & AdRequest.Builder

`AdRequest`标识一个广告请求，用户可以通过`AdReques.Builder`设置广告请求的参数并生成。

`AdRequest.Builder`主要接口及参数说明:

***

```java
public Builder pub(String pub)
```

**使用**: 设置广告请求对应的pub

**参数**:

`pub`: 要请求的广告对应的pub标识

**返回值**: `AdRequest.Builder`实例对象

***

```java
public Builder testDeviceId(String testDeviceId)
```

**使用**: 设置广告请求需要的testDeviceId

**参数**:

`testDeviceId`: 通常是第三方广告SDK（Facebook等）的测试请求参数，一般第三方SDK会从Logcat输出相关`testDeviceId`的提示信息。

**返回值**: `AdRequest.Builder`实例对象

***

```java
public AdRequest build()
```

**使用**: 构建`AdRequest`

**返回值**: `AdRequest`实例对象

***

## Ad

标识一个广告，可以通过一个`AdRequest`加载广告内容。在使用中我们使用的是它的子类`BannerAdView`(Banner), `InterstitialAd`(插屏广告）, `NativeAd`（原生广告）。

主要接口及参数说明:

***

```java
void setAdListener(AdListener adListener)
```

**使用**: 设置广告事件监听器，用来监听广告加载的状态，广告是否被点击或展示等

**参数**:

`adListener`: 广告加载监听器

***

```java
void loadAd(AdRequest adRequest)
```

**使用**: 开始加载广告

**参数**:

`adRequest`: 广告请求对象，包含着广告请求的参数

***

### AdListener

广告事件监听器，监听广告加载的过程和结果，比如广告加载是否成功，广告是否被点击等。

主要接口及参数说明:

***

```java
void onAdLoaded(Ad ad)
```

**使用**: 广告被成功加载

**参数**:

`ad`: 被成功加载的广告对象

***

```java
void onAdClosed(Ad ad)
```

**使用**: 广告被关闭

**参数**:

`ad`: 被关闭的广告

***

```java
void onAdShowed(Ad ad)
```

**使用**: 广告被展示

**参数**:

`ad`: 被展示的广告

***

```java
void onAdClicked(Ad ad)
```

**使用**: 广告被点击

**参数**:

`ad`: 被点击的广告

***

```java
void onAdError(Ad ad, AdError error)
```

**使用**: 广告加载出错

**参数**:

`ad`: 广告加载出错的广告

`error`: 广告出错信息对象

***

## AdError

广告出错的错误信息。包括错误码和详细的错误信息。

主要错误码如下:

|错误码|对应值|含义|
|---|:---:|---|
|ERROR_CODE_NETWORK_ERROR|1000|网络错误|
|ERROR_CODE_NO_FILL|1001|没有匹配的广告|
|ERROR_CODE_INTERNAL_ERROR|1002|内部错误|
|ERROR_CODE_SERVER_ERROR|1003|服务器错误|
|ERROR_CODE_REMOTE_CLOSED|1004|远端被关闭|

## BannerAdView

条幅广告，接口描述见 [Ad](#ad)。

## InterstitialAd

插屏广告，接口描述见 [Ad](#ad)，需要注意的是在`onAdLoaded`的时候调用其`show()`方法。

## NativeAd

原生广告，接口描述见 [Ad](#ad)。  

原生广告在被加载之后，会以`NativeAdAssets`的形式将原生数据返回，相关的接口说明见 [NativeAdAssets](#nativeadassets)。

## NativeTemplateAd

原生广告模板，接口描述见 [Ad](#ad)。

原生广告模板的配色方案是可以自定义的，相关的接口说明见[NativeTemplateAdRequestOptionBuilder](#nativetemplateadrequestoptionbuilder)。


## NativeAdAssets

原生广告返回的数据，包括广告的标题、详细描述、图标和封面图等。

主要接口及参数说明:

***

```java
public String getCallToAction()
```

**使用**: 获取CTA描述

**返回值**: CTA描述

***

```java
public String getTitle()
```

**使用**: 获取原生广告的标题

**返回值**: 原生广告的标题

***

```java
public String getDescription()
```

**使用**: 获取原生广告的广告详细描述信息

**返回值**: 原生广告的广告详细描述信息

***

```java
public Image getIcon()
```

**使用**: 获取原生广告图标

**返回值**: 原生广告的图标`Image`对象

***

```java
public Double getRating()
```

**使用**: 获取评分

**返回值**: 原生广告的评分信息，一般对应应用型广告

***

```java
public String getPrice()
```

**使用**: 获取价格信息

**返回值**: 原生广告的价格信息

***

```java
public Image getCover()
```

**使用**: 获取原生广告的第一个封面大图

**返回值**: 原生广告的封面大图`Image`对象

***

```java
public List<Image> getCovers()
```

**使用**: 获取原生广告的全部封面大图

**返回值**: 原生广告的全部封面大图`Image`对象列表。

> 注意: `getCover()`与`getCovers()`都是用来获取封面图片，如果返回的只有一张封面图片，则从这两个接口可以获取同样的封面图片信息，如果返回的有多张封面图片，则`getCover()`获取多张中的其中一张，`getCovers()`则可以获取所有封面图片。`getCovers()`的使用场景通常为开发者希望展示多张封面或者自己从多张封面中决策出最符合自己展示条件的。     

***

```java
public View getAdMarkView()
```

**使用**: 获取U盟广告标识View。

**返回值**: U盟广告标识View

> 注意：　U盟广告标识是用来标识该广告是来自U盟的重要依据，开发者必须将该标识添加到原生广告中（建议放在某个角落，便于清晰标识).不添加该角标是无法通过审核的。

***

## NativeAdAssets.Image

图片素材的数据，包括图片地址，图片长宽等信息。

主要接口及参数说明:

***

```java
public String getUrl()
```

**使用**: 获取图片下载地址

**返回值**: 图片下载地址

***

```java
public int getWidth()
```

**使用**: 获取图片宽度

**返回值**: 图片宽度(像素)

***

```java
public int getHeight()
```

**使用**: 获取图片高度

**返回值**: 图片高度(像素)

***

## ImageFilter

按照指定尺寸过滤图片。

主要接口及参数说明:

***

```java
public static NativeAdAssets.Image filter(List<NativeAdAssets.Image> images,
                                          int widthInDip,
                                          int heightInDip)
```

**使用**: 根据指定尺寸过滤图片集,指定的宽度,高度参数单位为dip. 如果没有匹配的图片,则返回null; 否则,返回匹配度最高的图片

**参数**:

`images`: 待过滤的图片集

`widthInDip`: 期望的图片宽度,以dip为单位

`heightInDip`: 期望的图片高度,以dip为单位

***

## ImageDownloader

用于下载以及展示图片.

主要接口及参数说明:

***

```java
public static void downloadImage(NativeAdAssets.Image image, 
                                 Delegate delegate)
```

**使用**: 下载一个图片,并通过`Delegate`回调通知下载成功与否

**参数**:

`image`: 要下载的图片信息(主要是其中的图片url信息)

`delegate`: 图片下载回调接口

***

```java
public static void downloadAndDisplayImage(NativeAdAssets.Image image, 
                                           final ImageView imageView)
```

**使用**: 下载一个图片,如果下载成功,将其展示在指定的`ImageView`上

**参数**:

`image`: 要下载的图片信息(主要是其中的图片url信息)

`imageView`: 用于展示图片的`ImageView`

***

```java
public static void downloadAndDisplayImage(NativeAdAssets.Image image,
                                           final ImageView imageView,
                                           final Drawable fallback)
```

**使用**: 下载一个图片,如果下载成功,将其展示在指定的`ImageView`上,否则,将`fallback`展示在指定的`ImageView`上

**参数**:

`image`: 要下载的图片信息(主要是其中的图片url信息)

`imageView`: 用于展示图片的`ImageView`

`fallback`: 下载失败的时候展示在`ImageView`上的图片资源

***

##NativeTemplateAdRequestOptionBuilder

原生广告模板属性自定义设置接口。

主要接口及参数说明:

***

```java
public NativeTemplateAdRequestOptionBuilder smallSize()
```
**使用**: 设置要请求的原生广告模板为小尺寸广告(360X80).

***

```java
public NativeTemplateAdRequestOptionBuilder mediumSize()
```
**使用**: 设置要请求的原生广告模板为中尺寸广告(360X146).

***

```java
public NativeTemplateAdRequestOptionBuilder largeSize()
```
**使用**: 设置要请求的原生广告模板为大尺寸广告(360X324).

***

```java
public NativeTemplateAdRequestOptionBuilder typeFace(Typeface typeface)
```
**使用**: 设置字体，该字体会应用到广告中的所有文字.

***

```java
public NativeTemplateAdRequestOptionBuilder backgroundColor(int color)
```
**使用**: 设置广告背景色.

***

```java
public NativeTemplateAdRequestOptionBuilder titleTextColor(int color)
```
**使用**: 设置标题文字颜色.

***

```java
public NativeTemplateAdRequestOptionBuilder descriptionTextColor(int color)
```
**使用**: 设置描述文字颜色.

***

```java
public NativeTemplateAdRequestOptionBuilder btnBackgroundColor(int color)
```
**使用**: 设置按钮背景颜色.

***

```java
public NativeTemplateAdRequestOptionBuilder btnTextColor(int color)
```
**使用**: 设置按钮文字颜色


