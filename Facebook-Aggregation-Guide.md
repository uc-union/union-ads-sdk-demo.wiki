### Facebook Aggregation Guide

***

## Introduction

For more details please go to [Facebook website](https://developers.facebook.com/docs/audience-network)

## Integration Guide

### Android Studio (Highly recommended)

Add `repositories` info to `build.gradle` 

```gradle
repositories {
    mavenCentral()
}
```

> Note：Developers in China can use domestic mirror resources, such as  [OsChina Maven] (http://maven.oschina.net/help.html) if the official Maven site is too slow to connect.

Add `dependencies` Dependency

```gradle
dependencies {
    'com.facebook.android:audience-network-sdk:4.+'
}
```

**For more details: [build.gradle][global-gradle] & [app/build.gradle][app-gradle]**

Add the following contents to `AndroidManifest.xml`

```xml
<application android:label="@string/app_name">
    ...
    <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
</application>
```

**For more details: [AndroidManifest.xml][app-android-manifest-xml]**

### Eclipse

> Note： If you use Android Studio，you can skip this section.

Download the corresponding SDK from official Facebook site [Download Page](https://developers.facebook.com/docs/android/downloads#direct-downloads)

> Note：New Facebook SDK uses aar format

Decompress `AudienceNetwork.aar` locally，you'll get the following directory structure.

```
AudienceNetwork.aar
    |--(Directories)
    |--AndroidManifest.xml
    |--proguard.txt
    |--classes.jar
```

Follow the steps below,

1. Rename `classes.jar` and put it in the `libs` directory

2. Merge the content of `proguard.txt` into `proguard.pro` of the developer's project.

3. Add the following content to `AndroidManifest.xml`

    ```xml
    <!-- Include required permissions -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    
    <application android:label="@string/app_name">
        ...
        <activity android:name="com.facebook.ads.InterstitialAdActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
    </application>
    ```


[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml
