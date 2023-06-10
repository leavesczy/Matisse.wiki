# 一、Matisse

一个用 Jetpack Compose 实现的 Android 图片选择框架

特点 & 优势：

- 适配到 Android 13
- 解决了多个系统兼容性问题
- 按需索取权限，极简的权限声明
- 完全用 Kotlin & Jetpack Compose 实现
- 支持自定义主题，默认提供了日夜间两套主题
- 支持多种拍照策略，可以自由选择是否要申请权限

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

- v0.0.9 ~ v0.0.14 版本的接入指南请看：[接入指南](https://github.com/leavesCZY/Matisse/wiki/v0.0.14-%E6%8E%A5%E5%85%A5%E6%8C%87%E5%8D%97)