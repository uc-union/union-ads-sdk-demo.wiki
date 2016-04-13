### API Reference - 2.2

***

# ARelevant Interfaces and Parameters for API

## UnionAdsSdk

UnionAdsSDK is the initialization control class of ad SDK, which is mainly used for the initialization of SDK. It needs to be used in Application. onCreate. 

Main interface and parameter, 

***

```java
public static void start(Context context)
```

**Instruction**：MediationSDK is the initialization control class of ad SDK. It needs to be called in Application. onCreate. 
**Parameter**：
`Context`： Application Context for Android App.


## AdRequest

AdRequest identifies an ad request，which can use AdReques::Builder to set the parameter of the AdRequest and Build the ad request.
Main interface and parameter description for AdRequest::Builder,

***

```java
public static Builder pub(String pub)
```

**Instruction**：Set corresponding pub for ad request.  
**Parameter**：

`pub`： corresponding pub ID for requested ad

**Returned Value**：Return AdRequest::Builder object

***

```java
public static Builder testDeviceId(String testDeviceId)
```

**Instruction**：Set testDeviceId needed for ad request
**Parameter**：

`testDeviceId`： Corresponding testDeviceId for requested ad is exported from Logcat of regular SDK.

**Returned Value**：Return AdRequest::Builder object

***

```java
public static Builder withOption(AdRequestOption option)
```

**Instruction**：additional parameter needed for setting ad request

`options`： Additional parameter needed for setting ad request. 
Currently only Native ads need to set additional parameters, use AdRequestOption::newNativeBuilder() to build NativeAdRequestOptionBuilder, and further build parameter options. 

**Returned Value**：Return AdRequest::Builder object

## UnionAd

To identify an ad, you can load ad content via AdRequest. We usually use its sub-category, AdView(Banner), InterstitialAdial, NativeAd. 
Main interface and parameter description:


***

```java
void setAdListener(AdListener adListener)
```

**Instruction**：Set ad event listener to listen in to the ad loading status, whether ads are clicked or opened. 
**Parameter**：

`adListener`： Ad loading listener

***

```java
void loadAd(AdRequest adRequest)
```

**Instruction**：Start to load ad
**Parameter**：

`adRequest`：Ad request object, including ad request parameters

### 5.2.4. AdListener

Ad event listener, is used to listen in to the loading process and outcome for ads, such as whether ads are successfully loaded or clicked. 

Main interface and parameters, 


***

```java
void onAdLoaded(UnionAd ad)
```

**Instruction**：Ads are successfully loaded  
**Parameter**：

`ad`： Successfully loaded ad object

***

```java
void onAdClosed(UnionAd ad)
```

**Instruction**：Ads are closed
**Parameter**：

`ad`： Closed ads
***

```java
void onAdShowed(UnionAd ad)
```

**Instruction**：Ads are opened 
**Parameter**：

`ad`：Opened ads

***

```java
void onAdClicked(UnionAd ad)
```

**Instruction**：Ads are clicked
**Parameter**：

`ad`： Clicked ads

***

```java
void onAdError(UnionAd ad, AdError error)
```

**Instruction**：Ad loading error
**Parameter**：

`ad`： Ads showing error when loading 
`error`： Ad error message
## AdError

Ad error message, including error code and detailed error message. 
Main error codes, 


|Error code|Corresponding Value|Meaning|
|---|:---:|---|
|ERROR_CODE_NETWORK_ERROR|1000|Network error|
|ERROR_CODE_NO_FILL|1001|No match ads|
|ERROR_CODE_INTERNAL_ERROR|1002|Internal error|
|ERROR_CODE_SERVER_ERROR|1003|Server error|
|ERROR_CODE_REMOTE_CLOSED|1004|Remote server is shut down. |

## BannerAdView

Banner ads, please refer to UnionAd for interface details. 

## InterstitialAd

Interstitial ads, please refer to UnionAd for interface details. Note that developers need to use show when it is onAdLoaded.

## NativeAd

Native ads, please refer to UnionAd for interface details. Note that developers need to use show when it is onAdLoaded.
When native ads are loaded, native data will be returned in the form of NativeAdAssets. Please refer to NativeAdAssets for relevant interface of NativeAdAssets. 


## NativeAdAssets

Returned data of native ads, including Title, Detail description, Ad icon URL and cover picture URL. The picture is returned in the form of an image object. Ad SDK will automatically download corresponding image, and return in the form of drawable, if requestExtraResource is set up when requesting the ad. Drawable will be void if requestExtraResource is not set. Picture URL can be obtained through Image::getURL at this time. 

Main interface and parameter description:

***

```java
public String getCallToAction()
```

**Instruction**：Get CTA description
**Returned Value**：CTA description  

***

```java
public String getTitle()
```

**Instruction**：Get native ad title
**Returned Value**：Return native ad detailed description

***

```java
public String getDescription()
```

**Instruction**：Get native ad detailed description
**Returned Value**：Return native ad detailed description

***

```java
public Image getIcon()
```

**Instruction**：Get native ad icon
**Returned Value**：Return native ad icon
***

```java
public Double getRating()
```

**Instruction**：Get rating
**Returned Value**：Return native ad rating information, which usually corresponds with app ads. 
***

```java
public String getPrice()
```

**Instruction**：Get price information
**Returned Value**：Return native ad price information

***

```java
public Image getCover()
```

**Instruction**：Get native ad cover image (1)
**Returned Value**：Return native ad cover image

***

```java
public List<Image> getCovers()
```

**Instruction**：Get native ad cover image information (multiple)
**Returned Value**：Return native ad cover image information

>Attention：getCover and getCovers are used to retrieve cover images. If one cover image is returned, then you can get the same cover image information from these two interfaces. If multiple images are returned, you can get one of the images with getCover, and all images with getCovers. Developers use getCovers, when they hope to show multiple covers or that they can choose the most suitable cover from multiple images.      

## NativeAdRequestOptionBuilder

Native ads request parameter Builder is used to assemble all Native ads parameters, except commom parameters (pub, testDeviceId).

Main interface and parameter description for AdRequest.Builder

***

```java
public NativeAdRequestParamBuilder requestCoverImageSize(int width, int height)
```

**Instruction**：Only use for the best size of the cover picture.
**Parameter**：

`width`:Width, Pixels 
`height`:Height, Pixels
