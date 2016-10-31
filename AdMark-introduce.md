## 背景

相当长的一段时间里，我们的BD都在为一件事苦恼：CP的应用中看到了admob或者facebook的广告，但是不知道该广告到底是来自CP自己接入了admob还是U盟广告SDK.
为了解决这一痛点，增强Ｕ盟广告的可识别性，我们在所有来自Ｕ盟广告SDK的广告中加入了Ｕ盟角标，同时为Ｕ盟广告增加了举报功能，为方便举报那些展示有问题的广告。

## 角标详述

 - 样式
  U盟角标为![角标](https://github.com/uc-union/union-ads-sdk-demo/wiki/admark.png)。

 - 如何举报
  当广告为U盟广告的时候, 2秒内连续点击角标３次即可举报广告，举报之后系统会弹出提示，整个操作流程请看动图：

![角标举报演示](https://github.com/uc-union/union-ads-sdk-demo/wiki/admark-record.png)

## 注意事项

 1. 对于6.0及以上系统，由于系统权限设置更加严格，Admob, Facebook以及视频广告上的U盟角标可能无法展示，需要在系统设置中打开该应用的悬浮窗权限。

