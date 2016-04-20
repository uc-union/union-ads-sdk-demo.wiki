### Welcome to Union-ads-sdk wiki

---

## SDK Overview

### 1. 术语与定义 / Terms & Definitions

|术语|Term|含义/Definition|
|:---:|:---:|---|
|开发者|App Developer|应用开发者 / A developer of an app|
|广告提供商|Ad Provider|广告提供商 / The party who provides the ad|
|广告位标识|Pub|对应不同广告位的标识 / Identifiers for various ad placements|

### 2. SDK简介 / SDK Introduction

广告SDK 旨在帮助应用开发者简单，快捷的接入广告功能，应用开发者只需简单几步操作即可完成不同类型的广告接入。

Ad SDK aims at helping developers with simple and fast ad integration. With Ad SDK, developers only need to take a few simple steps to complete integration of various types of ads. 

目前广告SDK支持条幅广告（Banner)， 插屏广告(Interstitial Ad)以及原生广告(Native Ad)。

Currently, Ad SDK supports Banner, Interstitial Ads and Native Ads.

#### 2.1. 条幅广告 / Banner

条幅广告是以Android View的形式提供给应用开发者，开发者可以自定义其位置，大小。

Banner ad is provided to dvelopers in the form of Android View. Developers can set its placement and size with great flexibility. 

#### 2.2. 插屏广告 / Interstitial

插屏广告是以插入型UI（半屏对话框或者全屏UI）的形式展现，用户需要完成该UI的交互之后才能回到应用界面。

Interstitial ad is displayed in the form of an inserted UI (half screen dialog box or full-screen UI). Users need to interact with the UI before they go back to the app interface. 

#### 2.3. 原生广告 / Native

原生广告则是将广告素材（文字，图片等）提供给应用开发者，由开发者自定义其展现形式的广告。

Native ad is a type of ads customized by developers with ad materials (text, images) are provided.

### 3. SDK版本介绍 / SDK Version Introduction

广告SDK提供多种适配版本以应对Android开发上的不同需求，分别提供:

Ad SDK provides various of adapted version to satisfy different demand on Android developing, such as:

#### 3.1. 通用版本 / General version

通用版本是为一般Android程序设计植入使用。

General version for generic Android apps embedding.

#### 3.2. Unity3D适配版本 / Unity3D verion

Unity3D适配版本是为基于Unity3D开发的Android游戏程序设计植入使用，详情请见 [union-ads-sdk-unity-demo][union-ads-sdk-unity-demo-link]

Unity3D verion for Android games which based on Unity3D, more detials for [union-ads-sdk-unity-demo][union-ads-sdk-unity-demo-link]

#### 3.3. Cocos2D适配版本 / Cocos2D verion

Cocos2D适配版本是为基于Cocos2D开发的Android游戏程序设计植入使用，详情请见 [union-ads-sdk-cocos-demo][union-ads-sdk-cocos-demo-link]

Cocos2D verion for Android games which based on Cocos2D, more detials for [union-ads-sdk-cocos-demo][union-ads-sdk-cocos-demo-link]

### 4. 接入文档 / Integration Guide

##### 当前最新版本 / Latest version： <u>2.2</u>

- [[接入文档-2.2]] / [[Integration Guide-2.2]]

- [[API说明-2.2]] / [[API Reference-2.2]]


[union-ads-sdk-unity-demo-link]: https://github.com/uc-union/union-ads-sdk-unity-demo/wiki
[union-ads-sdk-cocos-demo-link]: https://github.com/uc-union/union-ads-sdk-cocos-demo/wiki
