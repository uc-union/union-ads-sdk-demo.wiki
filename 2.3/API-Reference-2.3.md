## UnionAdsSdk

UnionAdsSDK is the initialization control class of ad SDK, which is mainly used for the initialization of SDK. It needs to be used in `Application.onCreate()`. 

Description,

***

```java
public static void start(Context context)
```

**Instruction**:  The initialization entrance method of SDK. It needs to be called in `Application.onCreate()`. 

**Parameter**:

`Context`： Application Context for Android App.


## AdRequest

`AdRequest` identifies an ad request，which can use `AdRequest.Builder` to set the parameter of the `AdRequest` and Build the ad request.

Description,

***

```java
public static Builder pub(String pub)
```

**Instruction**: Set corresponding pub for ad request.  

**Parameter**:

`pub`: corresponding pub for requested ad

**Returned Value**: Return `AdRequest.Builder` object

***

```java
public static Builder testDeviceId(String testDeviceId)
```

**Instruction**: Set `testDeviceId` needed for ad request

**Parameter**:

`testDeviceId`: Corresponding `testDeviceId` for third party ad sdk (Facebook, etc.)  is exported from Logcat by third party ad sdk.

**Returned Value**: Return `AdRequest.Builder` object

***

```java
public static Builder withOption(AdRequestOption option)
```

**Instruction**: Additional parameter needed for setting ad request

`options`： Additional parameter needed for setting ad request. 

**Returned Value**: Return `AdRequest.Builder` object

## UnionAd

To identify an ad, you can load ad content via `AdRequest`. We usually use its sub-category, `BannerAdView`, `InterstitialAd`, `NativeAd`. 

Description,

***

```java
void setAdListener(AdListener adListener)
```

**Instruction**: Set ad event listener to listen in to the ad loading status, whether ads are clicked or showed and so on.

**Parameter**:

`adListener`: Ad loading listener

***

```java
void loadAd(AdRequest adRequest)
```

**Instruction**: Start to load ad

**Parameter**:

`adRequest`：Ad request object, including ad request parameters

### AdListener

Ad event listener, is used to listen in to the loading process and outcome for ads, such as whether ads are successfully loaded or clicked. 

Description, 

***

```java
void onAdLoaded(UnionAd ad)
```

**Instruction**: Ads are successfully loaded  

**Parameter**:

`ad`: Successfully loaded ad object

***

```java
void onAdClosed(UnionAd ad)
```

**Instruction**: Ads are closed

**Parameter**:

`ad`： Closed ads

***

```java
void onAdShowed(UnionAd ad)
```

**Instruction**: Ads are showed 

**Parameter**:

`ad`: Showed ads

***

```java
void onAdClicked(UnionAd ad)
```

**Instruction**: Ads are clicked

**Parameter**:

`ad`: Clicked ads

***

```java
void onAdError(UnionAd ad, AdError error)
```

**Instruction**: Ad loading error

**Parameter**:

`ad`: Ads showing error when loading 
`error`: Ad error object

## AdError

Ad error message, including error code and detailed error message. 

Error codes, 

|Error code|Corresponding Value|Meaning|
|---|:---:|---|
|ERROR_CODE_NETWORK_ERROR|1000|Network error|
|ERROR_CODE_NO_FILL|1001|No match ads|
|ERROR_CODE_INTERNAL_ERROR|1002|Internal error|
|ERROR_CODE_SERVER_ERROR|1003|Server error|
|ERROR_CODE_REMOTE_CLOSED|1004|Remote server is shut down|

## BannerAdView

Banner ads, please refer to [UnionAd](#unionad) for API details. 

## InterstitialAd

Interstitial ads, please refer to [UnionAd](#unionad) for API details. Note that developers need to invoke `show()` when `onAdLoaded` is called back.

## NativeAd

Native ads, please refer to [UnionAd](#unionad) for API details.
When native ads are loaded, native ad data will be returned in the form of `NativeAdAssets`. Please refer to [NativeAdAssets](#nativeadassets) for more details.


## NativeAdAssets

Returned data of native ads, including Title, Detail description, Ad icon URL and cover picture URL. The picture is returned in the form of `Image` object. Image URL can be obtained through `Image.getURL()`. 

Description:

***

```java
public String getCallToAction()
```

**Instruction**: Get CTA description

**Returned Value**: CTA description  

***

```java
public String getTitle()
```

**Instruction**: Get native ad title

**Returned Value**: Return native ad detailed description

***

```java
public String getDescription()
```

**Instruction**: Get native ad detailed description

**Returned Value**: Return native ad detailed description

***

```java
public Image getIcon()
```

**Instruction**: Get native ad icon

**Returned Value**: Return native ad icon

***

```java
public Double getRating()
```

**Instruction**: Get rating

**Returned Value**: Return native ad rating information, which usually corresponds with app ads. 

***

```java
public String getPrice()
```

**Instruction**: Get price information

**Returned Value**: Return native ad price information

***

```java
public Image getCover()
```

**Instruction**: Get native ad cover image (1)

**Returned Value**: Return native ad cover image

***

```java
public List<Image> getCovers()
```

**Instruction**: Get native ad cover image information (multiple)

**Returned Value**: Return native ad cover image information

>Attention: `getCover()` and `getCovers()` are used to receive cover images. If one cover image is returned, then you can get the same cover image information from these two interfaces. If multiple images are returned, you can get one of the images with `getCover()`, and all images with `getCovers()`. Developers use `getCovers()`, when they hope to show multiple covers or that they can choose the most suitable cover from multiple images.      

## ImageDownloader

Use for download and display image.

Description:

***

```java
public static void downloadImage(NativeAdAssets.Image image, Delegate delegate)
```

**Instruction**： download an image and notify download result with `delegate`.

**Parameter**：

`image`: the image to download。  

`delegate`: notify interface for download result。

***

```java
public static void downloadAndDisplayImage(NativeAdAssets.Image image, final ImageView imageView)
```

**Instruction**：download an image and display it on an specified `ImageView`.

**Parameter**：

`image`: the image to download.  

`imageView`: `ImageView` to display the downloaed image.

***

```java
public static void downloadAndDisplayImage(NativeAdAssets.Image image,
                                             final ImageView imageView,
                                             final Drawable fallback)
```

**Instruction**：download an image,if download succeed,display it on an specified `ImageView`, or display `fallback` on the specified ImageView` if download failed.

**Parameter**：

`image`: image to download。  

`imageView`: `ImageView` to display the downloaded image。

`fallback`: image to display on the `ImageView` if download failed .

## ImageFilter

filter an image set by specified size.

Description:

***

```java
public static NativeAdAssets.Image filter(List<NativeAdAssets.Image> images,
                                            int widthInDip,
                                            int heightInDip)
```

**Instruction**：filter image set by a specified size(width and height) , the width and height parameters should be in the unit of dip. if no image match the specified size, return null; else , return the most matched image.

**Parameter**：

`images`: image set to filter.  

`widthInDip`: expect image width , in the unit of dip.

`heightInDip`: expect image height, in the unit of dip.
