### FAQ

***

# 1. Package and Release

## 1.1. Test before Package

Check if Ad SDK is implemented according to the steps described in the document, including AndroidManifest.xml configuration, use of initialization interface, use of each ad interface and whether a correct pub ID for corresponding ad type is used. 

## 1.2. Test

### 1.2.1. Things to note

Googel Ad test, install the latest Google-play-service. 
Facebook ad test, install the latest version of Facebook and sign in. 


### 1.2.2. How to test

Open mobile network (WiFi or cellular), and test if your device can get ads normally. 
If you can get ads correctly, you will see the ad content below (native ad display is customized by developer)

- Example banner ads

![条幅广告示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/banner.png)

- Interstitial Example
  
![插屏广告示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/interstitial.png)

- Native Ads Example, 

![原生广告示例](https://github.com/uc-union/union-ads-sdk-demo/wiki/native.png)

# 2.FAQs

## 2.1 Environment Configuration

### 2.1.1. Which character encoding does Ad SDK use?

Ad SDK uses UTF-8 encoding, please use UTF-8 programming environment when implementing ads and importing example program, otherwise unreadable codes will occur. 

### 2.1.2.  Which version of Android SDK is compatible with Ad SDK?
Android SDK is compatible with SDK for Android 2.3.3 and above (API Level >= 10), there might be some compatibility issues for versions below 2.3.3.

### 2.1.3. Use wrong pub ID

If a wrong pub ID is used when displaying ads, error will occur. In the case of error, please check if your pub ID is correct for the display ad. Two different pub ID are needed for banner and interstitial ads to differentiate different types of ads. 

### 2.1.4. Crash at first start-up after clean install

On some Android 6.0 devices, crash might occur when you start up the SDK at the first time with a clean install. This is a bug of the Android system. The bug causes crashes because Application.onCreate is not used, and the core initialization process of Ad SDK is not used. 
We will solve this problem internally in subsequent SDK version. One solution for developers will be to set allowbackup of App
 

[https://code.google.com/p/android-developer-preview/issues/detail?id=2965](https://code.google.com/p/android-developer-preview/issues/detail?id=2965)

## 2.2. Contact Us
If you encounter any problem when using Android SDK, or should you have any opinion or suggestion for SDK, please contact customer service. 
