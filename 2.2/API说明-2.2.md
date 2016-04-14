### API说明 - 2.2

***

## UnionAdsSdk

UnionAdsSdk是广告SDK的初始化控制类，主要用于对SDK的初始化， 必须在程序`Application`的`onCreate()`中调用。

主要接口及参数说明：

***

```java
public static void start(Context context)
```

**使用**：广告SDK的初始化函数， 在Android应用程序`Application`的`onCreate`里调用。  

**参数**：

`Context`： Android应用的Application Context


## AdRequest

`AdRequest`标识一个广告请求，用户可以通过`AdReques.Builder`设置广告请求的参数并生成。

`AdRequest.Builder`主要接口及参数说明：

***

```java
public static Builder pub(String pub)
```

**使用**：设置广告请求对应的pub。  

**参数**：

`pub`： 要请求的广告对应的pub标识

**返回值**： `AdRequest.Builder`实例对象。

***

```java
public static Builder testDeviceId(String testDeviceId)
```

**使用**：设置广告请求需要的testDeviceId  

**参数**：

`testDeviceId`： 通常是第三方广告SDK（Facebook等）的测试请求参数，一般第三方SDK会从Logcat输出相关`testDeviceId`的提示信息。

**返回值**： `AdRequest.Builder`实例对象。

***

```java
public static Builder withOption(AdRequestOption option)
```

**使用**：设置广告请求需要的附加参数  

**参数**：

`options`： 要请求的广告所需的附加参数。目前只有Native广告需要设置附加参数，使用`AdRequestOption.newNativeBuilder()`构建[NativeAdRequestOptionBuilder](#nativeadrequestoptionbuilder),并进一步构建参数选项。

**返回值**：`AdRequest.Builder`实例对象。

## UnionAd

标识一个广告，可以通过一个`AdRequest`加载广告内容。在使用中我们使用的是它的子类`BannerAdView`(Banner), `InterstitialAd`(插屏广告）, `NativeAd`（原生广告）。、

主要接口及参数说明：

***

```java
void setAdListener(AdListener adListener)
```

**使用**：设置广告事件监听器，用来监听广告加载的状态，广告是否被点击或展示等。  

**参数**：

`adListener`： 广告加载监听器。

***

```java
void loadAd(AdRequest adRequest)
```

**使用**：开始加载广告。  

**参数**：

`adRequest`： 广告请求对象，包含着广告请求的参数

### AdListener

广告事件监听器，监听广告加载的过程和结果，比如广告加载是否成功，广告是否被点击等。

主要接口及参数说明：

***

```java
void onAdLoaded(UnionAd ad)
```

**使用**：广告被成功加载。  

**参数**：

`ad`： 被成功加载的广告对象。

***

```java
void onAdClosed(UnionAd ad)
```

**使用**：广告被关闭。  

**参数**：

`ad`： 被关闭的广告。

***

```java
void onAdShowed(UnionAd ad)
```

**使用**：广告被展示。  

**参数**：

`ad`： 被展示的广告。

***

```java
void onAdClicked(UnionAd ad)
```

**使用**：广告被点击。  

**参数**：

`ad`： 被点击的广告。

***

```java
void onAdError(UnionAd ad, AdError error)
```

**使用**：广告加载出错。  

**参数**：

`ad`： 广告加载出错的广告  
`error`： 广告出错信息对象

## AdError

广告出错的错误信息。包括错误码和详细的错误信息。
主要错误码如下：

|错误码|对应值|含义|
|---|:---:|---|
|ERROR_CODE_NETWORK_ERROR|1000|网络错误|
|ERROR_CODE_NO_FILL|1001|没有匹配的广告|
|ERROR_CODE_INTERNAL_ERROR|1002|内部错误|
|ERROR_CODE_SERVER_ERROR|1003|服务器错误|
|ERROR_CODE_REMOTE_CLOSED|1004|远端被关闭|

## BannerAdView

条幅广告，接口描述见 [UnionAd](#unionad)。

## InterstitialAd

插屏广告，接口描述见 [UnionAd](#unionad)，需要注意的是在`onAdLoaded`的时候调用其`show()`方法。

## NativeAd

原生广告，接口描述见 [UnionAd](#unionad)。  
原生广告在被加载之后，会以`NativeAdAssets`的形式将原生数据返回，相关的接口说明见 [NativeAdAssets](#NativeAdAssets)。

## NativeAdAssets

原生广告返回的数据，包括广告的标题，详细描述，一个图标和一张封面图。图片以`Image`对象的形式返回，可以通过`Image.getUrl()`获取图片地址。

主要接口及参数说明：

***

```java
public String getCallToAction()
```

**使用**：获取CTA描述。  

**返回值**：CTA描述。

***

```java
public String getTitle()
```

**使用**：获取原生广告的标题。  

**返回值**：原生广告的标题。

***

```java
public String getDescription()
```

**使用**：获取原生广告的广告详细描述信息。  

**返回值**：原生广告的广告详细描述信息。

***

```java
public Image getIcon()
```

**使用**：获取原生广告图标。  

**返回值**：原生广告的图标。

***

```java
public Double getRating()
```

**使用**：获取评分。  

**返回值**：原生广告的评分信息，一般对应应用型广告。

***

```java
public String getPrice()
```

**使用**：获取价格信息。  

**返回值**：原生广告的价格信息

***

```java
public Image getCover()
```

**使用**：获取原生广告的封面大图。(一个）  

**返回值**：原生广告的封面大图。

***

```java
public List<Image> getCovers()
```

**使用**：获取原生广告的封面大图信息。（多个）  

**返回值**：原生广告的封面大图信息。

>注意：`getCover()`与`getCovers()`都是用来获取封面图片，如果返回的只有一张封面图片，则从这两个接口可以获取同样的封面图片信息，如果返回的有多张封面图片，则`getCover()`获取多张中的其中一张，`getCovers()`则可以获取所有封面图片。`getCovers()`的使用场景通常为开发者希望展示多张封面或者自己从多张封面中决策出最符合自己展示条件的。     

## NativeAdRequestOptionBuilder

原生广告请求参数的构建类，用来方便的构建原生广告请求中除了通用广告请求参数(`pub`, `testDeviceId`)之外的其他参数。  

主要接口及参数说明：

***

```java
public NativeAdRequestParamBuilder requestCoverImageSize(int width, int height)
```

**使用**：只用设置请求封面大图的最佳尺寸。  

**参数**：

`width`: 宽度(像素)。  

`height`: 高度(像素)。

