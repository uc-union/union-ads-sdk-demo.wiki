##  Environment Setup 

> Require Android SDK level **14 or above**.

### Eclipse

See [Adcolony SDK integration guide](https://github.com/AdColony/AdColony-Android-SDK/wiki).

###  AndroidStudio (Highly recommended)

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
    compile 'com.jirbo.adcolony:adcolony:2.3.5'
}
```

3. Add the following contents to `AndroidManifest.xml`, more details in **[AndroidManifest.xml][app-android-manifest-xml] line 20**.

```xml

    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /> 
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
    <uses-permission android:name="android.permission.VIBRATE" />

    <application android:hardwareAccelerated="true">
        <activity android:name="com.jirbo.adcolony.AdColonyOverlay"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />

        <activity android:name="com.jirbo.adcolony.AdColonyFullscreen"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

        <activity android:name="com.jirbo.adcolony.AdColonyBrowser"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
    </application>
```
4. Add the following content to `proguard.pro`.

```
    -dontwarn com.immersion.** 
    -dontnote com.immersion.** 

```

[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle#L22
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle#L44
