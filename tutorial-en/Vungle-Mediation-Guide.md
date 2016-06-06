## Environment Setup

> Require Android SDK level **14 or above**.
> For there are still some bugs in the latest Vungle SDK (version 3.3.5),we have to integrate the version 3.3.4 instead.

### Eclipse

See [Vungle SDK integration guide](https://support.vungle.com/hc/zh-cn/sections/200764434-Android).

###  AndroidStudio 

1. Add the following `repositories` info to project section in `build.gradle` file, more details in **[build.gradle][global-gradle] line 22-24**

```gradle
repositories {
    maven {
        url 'https://raw.githubusercontent.com/uc-union/union-ads-maven-repository/master'
    }
}
```

2. Add `dependencies` dependency (usually defined in `app/build.gradle`), more details in **[app/build.gradle][app-gradle] line 47**

```gradle
dependencies {
    compile 'com.vungle:vungle:3.3.4'
}
```

3. Add the following contents to `AndroidManifest.xml`, more details in **[AndroidManifest.xml][app-android-manifest-xml] line 20**.

```xml
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission
        android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="18"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

    <application>
        <activity
            android:name="com.vungle.publisher.FullScreenAdActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

    </application>
```
4. Add the following content to `proguard.pro`.

```
    -keep class com.vungle.** { public *; }
    -keep class javax.inject.*
    -keepattributes *Annotation*
    -keepattributes Signature
    -keep class dagger.*

```

[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle#L22
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle#L44
