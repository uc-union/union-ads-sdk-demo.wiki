## 初始化

Union广告SDK在使用任何广告功能前**必须初始化**，否则在广告请求是会返回**错误**。

SDK初始化一般在应用程序`Application`的`onCreate()`中，通过调用`UnionAdsSdk.start()`以启动和初始化广告SDK。

代码片段如下，还可以参考完整代码例子 **[UnionAdsSdkSampleApp.java][app-java]**

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        ...
        UnionAdsSdk.start(this, <AppKey>);
    }
}
```

> 注意:

> 1. 如果应用没有定义`Application`，需要自己派生一个并在`AndroidManifest.xml`中定义，可以参考 **[AndroidManifest.xml][app-android-manifest-xml]**

> 2. `<AppKey>` 是U盟系统为每个接入广告的应用分配的唯一标识，具体可以在U盟前台获取 [地址][uc-union-manage-console-link]

> [示例截图]:

> ![appkey-example](https://github.com/uc-union/union-ads-sdk-demo/wiki/appkey-from-union-console.png)

## 后续步骤

- 查看 [[横幅广告]] 以了解横幅广告的接入

- 查看 [[插屏广告]] 以了解插屏广告的接入

- 查看 [[原生广告]] 以了解原生广告的接入

- 查看 [[常见问题]] 以了解接入过程中常见问题的解决方法

- 查看 [[API说明]] 以了解详细的API说明


[app-java]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/java/com/ucweb/union/ads/sample/UnionAdsSdkSampleApp.java
[app-android-manifest-xml]: https://github.com/uc-union/union-ads-sdk-demo/blob/master/app/src/main/AndroidManifest.xml#L10-L16
[uc-union-manage-console-link]: http://www.uc-union.com/
