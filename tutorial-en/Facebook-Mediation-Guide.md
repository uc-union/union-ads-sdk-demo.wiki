## Introduction

For more details please go to [Facebook website](https://developers.facebook.com/docs/audience-network)

## Integration Guide

### Android Studio / Gradle (Highly recommended)

Add the following `repositories` info to project section of `build.gradle` file, more details in **[build.gradle][global-gradle] line 26**.

```gradle
repositories {
    mavenCentral()
}
```

Add `dependencies` dependency (usually defined in `app/build.gradle`), more details in **[app/build.gradle][app-gradle] line 47**

```gradle
dependencies {
    'com.facebook.android:audience-network-sdk:4.+'
}
```

Add the following contents to `AndroidManifest.xml`, more details in **[AndroidManifest.xml][app-android-manifest-xml] line 20**.

```xml
<application android:label="@string/app_name">
    ...
    <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
</application>
```

### Eclipse

> Note： If you use Android Studio，you can skip this section.

Download the corresponding SDK from official Facebook site [Download Page](https://developers.facebook.com/docs/android/downloads#direct-downloads)

> Note：New Facebook SDK uses aar format

Decompress `AudienceNetwork.aar` locally, you will get the following directory structure.

```
AudienceNetwork.aar
    |--(Directories)
    |--AndroidManifest.xml
    |--proguard.txt
    |--classes.jar
```

Follow the steps below:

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

## Next Steps

- See [[AdMob Mediation Guide]] to know about integration of AdMob.

- Follow our guide on [[Initialize SDK]] to start sdk integration.


[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle#L26
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle#L47
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml#L20
