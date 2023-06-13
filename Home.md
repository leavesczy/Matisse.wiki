# 一、Matisse

一个用 Jetpack Compose 实现的 Android 图片/视频 选择框架

特点 & 优势：

- 适配到 Android 13
- 解决了多个系统兼容性问题
- 按需索取权限，极简的权限声明
- 支持自定义主题，提供了日夜间两套默认主题
- 支持多种拍照策略，可以自由选择是否要申请权限

关联的文章：

- [Android 13 媒体权限适配指南](https://juejin.cn/post/7159999910748618766)
- [Jetpack Compose 实现一个图片选择框架](https://juejin.cn/post/7108420791502372895)

# 二、导入依赖 [![](https://jitpack.io/v/leavesCZY/Matisse.svg)](https://jitpack.io/#leavesCZY/Matisse)

```kotlin
allprojects {
    repositories {
        maven { url "https://jitpack.io" }
    }
}

dependencies {
    implementation "com.github.leavesCZY:Matisse:latestVersion"
}
```

# 三、接入说明

- 0.0.9 ~ 0.0.14 版本只支持选择图片
- 1.0.0-beta01 版本开始同时支持图片和视频，并允许外部自定义加载图片的逻辑。此版本进行了大范围重构，如遇到问题请提 issues 反馈

请参照对应版本的接入指南进行接入