## Set up the SDK

> SDK requires Android SDK level **11 or above**.

### Android Studio / Gradle (Highly recommended)

> If you employ Eclipse as the development environment, please go to [Eclipse](#eclipse)

Add the following `repositories` info to project section in `build.gradle` file, more details in **[build.gradle][global-gradle] line 22-24**

```gradle
repositories {
    maven {
        url 'https://raw.githubusercontent.com/uc-union/union-ads-maven-repository/master'
    }
}
```

Add `dependencies` dependency (usually defined in `app/build.gradle`), more details in **[app/build.gradle][app-gradle] line 44**

```gradle
dependencies {
    compile 'com.ucweb.union.ads:unionads:2.2.+'
}
```

### Eclipse

> Note: If you use Android Studio, you can skip this section.

1. Download Union Ad SDK from **[HERE][union-ads-maven-repository-link]**

2. Decompress the aar file and get the following directory layout:

    ```
    unionads_xxx.aar
        |--(Directories)
        |--AndroidManifest.xml
        |--proguard.txt
        |--classes.jar
    ```

3. Rename `classes.jar` to `unionads.jar`, and move it into `libs` directory.

4. Merge `AndroidManifest.xml` into the one of developer's project.

5. Merge `proguard.txt` into `proguard.pro` of the developer's project.

## Next Steps

- See [[Mediation Guide]] to know about how to integrate ad from Facebook and AdMob.

- Follow our guide on [[Initialize SDK]] to start sdk integration.


[union-ads-maven-repository-link]: https://github.com/uc-union/union-ads-maven-repository
[global-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/build.gradle#L22
[app-gradle]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/build.gradle#L44
