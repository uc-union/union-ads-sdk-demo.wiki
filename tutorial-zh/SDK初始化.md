### SDK初始化

## 初始化方法

Union广告SDK在使用任何广告功能前必须初始化，否则会引发程序**崩溃**等异常情况。

SDK初始化一般在应用程序`Application`的`onCreate()`中，通过调用`UnionAdsSdk.start()`以启动和初始化广告SDK。

代码片段如下，还可以参考完整代码例子 **[UnionAdsSdkSampleApp.java][app-java]**

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        ...
        UnionAdsSdk.start(this);
    }
}
```

> 注意: 如果应用没有定义`Application`，需要自己派生一个并在`AndroidManifest.xml`中定义，可以参考 **[AndroidManifest.xml][app-android-manifest-xml]** 的**第11行**

## 后续步骤

- 查看 [[横幅广告]] 以了解横幅广告的接入

- 查看 [[API说明]] 以了解详细的API说明


[app-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/UnionAdsSdkSampleApp.java
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml#L11
