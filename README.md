# CameraXApp

基于Android CameraX的相机应用示例，实现了拍照、录像和实时图像分析功能。

## 功能特性

- **相机预览** - 实时显示相机取景画面
- **拍照功能** - 一键拍摄照片，保存至系统相册
- **视频录制** - 支持录制视频，保存至系统相册
- **图像分析** - 实时分析图像亮度（Luminosity）

## 技术栈

- **CameraX 1.3.2** - Android官方相机库
- **Kotlin** - 开发语言
- **ViewBinding** - 视图绑定
- **AppCompat** - UI组件兼容库

## 项目结构

```
app/
├── src/main/
│   ├── java/com/example/androidcamerax/
│   │   └── MainActivity.kt          # 主界面及CameraX核心逻辑
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml    # 布局文件
│   │   ├── values/
│   │   │   ├── strings.xml          # 字符串资源
│   │   │   ├── colors.xml           # 颜色资源
│   │   │   └── themes.xml           # 主题配置
│   │   └── ...
│   └── AndroidManifest.xml          # 应用清单文件
└── build.gradle.kts                 # 模块构建配置
```

## 权限说明

应用需要以下权限：

| 权限 | 用途 |
|------|------|
| `CAMERA` | 访问相机设备 |
| `RECORD_AUDIO` | 录制视频时的音频采集 |
| `WRITE_EXTERNAL_STORAGE` | 保存媒体文件（Android 9及以下） |

## 构建要求

- **Android Studio** Arctic Fox 或更高版本
- **最低SDK版本** API 24 (Android 7.0)
- **目标SDK版本** API 36 (Android 16)
- **JDK** 17 或更高版本

## 快速开始

1. 克隆项目并在 Android Studio 中打开
2. 等待 Gradle 同步完成
3. 连接 Android 设备或启动模拟器
4. 点击运行按钮构建并安装应用

## 构建命令

```bash
# Debug构建
./gradlew assembleDebug

# Release构建
./gradlew assembleRelease
```

## 使用说明

1. **首次启动** - 应用会请求相机和麦克风权限，请授权
2. **拍照** - 点击左侧 "Take Photo" 按钮拍摄照片
   ![tu](https://github.com/dyw525/sy2-3/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-05-19%20010012.png?raw=true)
4. **录像** - 点击右侧 "Start Capture" 按钮开始录制，再次点击 "Stop Capture" 停止录制
   ![tu](https://github.com/dyw525/sy2-3/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-05-19%20010020.png?raw=true)
6. **预览** - 照片和视频会自动保存至系统相册
   ![tu](https://github.com/dyw525/sy2-3/blob/main/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202026-05-19%20011215.png?raw=true)

## CameraX核心组件

- **Preview** - 相机取景预览
- **ImageCapture** - 照片拍摄
- **VideoCapture** - 视频录制
- **ImageAnalysis** - 图像帧分析

## 兼容性

- 支持 Android 7.0 (API 24) 及以上版本
- 支持 16KB 页面大小（Android 15+）
- 兼容 Google Play 16KB 设备要求

## 参考资料

- [Android CameraX 官方文档](https://developer.android.com/camera)
- [CameraX Codelab](https://developer.android.com/codelabs/camerax-getting-started)
