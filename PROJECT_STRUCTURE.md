# 超人水印相机项目结构

## 项目概述
这是一个专为打卡设计的Android相机应用，由超人开发。应用可以自动为照片添加时间、位置、天气等水印信息。

## 目录结构

```
超人水印相机/
├── app/                          # 应用主模块
│   ├── src/main/
│   │   ├── java/com/superman/watermarkCamera/
│   │   │   ├── data/model/       # 数据模型
│   │   │   │   └── WatermarkModels.kt
│   │   │   ├── manager/          # 管理器类
│   │   │   │   ├── CameraManager.kt
│   │   │   │   ├── LocationManager.kt
│   │   │   │   ├── WeatherManager.kt
│   │   │   │   ├── WatermarkManager.kt
│   │   │   │   └── InitManager.kt
│   │   │   ├── network/          # 网络相关
│   │   │   │   ├── WeatherApiService.kt
│   │   │   │   └── NetworkConfig.kt
│   │   │   ├── ui/               # 用户界面
│   │   │   │   ├── main/         # 主界面
│   │   │   │   │   ├── MainActivity.kt
│   │   │   │   │   └── MainViewModel.kt
│   │   │   │   ├── gallery/      # 相册界面
│   │   │   │   │   ├── GalleryActivity.kt
│   │   │   │   │   ├── GalleryViewModel.kt
│   │   │   │   │   └── PhotoAdapter.kt
│   │   │   │   ├── settings/     # 设置界面
│   │   │   │   │   ├── SettingsActivity.kt
│   │   │   │   │   └── SettingsViewModel.kt
│   │   │   │   ├── photo/        # 照片详情
│   │   │   │   │   └── PhotoDetailActivity.kt
│   │   │   │   └── widget/       # 自定义组件
│   │   │   │       └── WatermarkPreviewView.kt
│   │   │   ├── utils/            # 工具类
│   │   │   │   ├── Constants.kt
│   │   │   │   ├── FileUtils.kt
│   │   │   │   ├── PermissionUtils.kt
│   │   │   │   └── PreferenceUtils.kt
│   │   │   └── WatermarkCameraApplication.kt
│   │   ├── res/                  # 资源文件
│   │   │   ├── layout/           # 布局文件
│   │   │   ├── values/           # 值资源
│   │   │   ├── drawable/         # 图标资源
│   │   │   └── xml/              # XML配置
│   │   └── AndroidManifest.xml   # 应用清单
│   ├── build.gradle              # 应用构建配置
│   └── proguard-rules.pro        # 混淆规则
├── gradle/                       # Gradle配置
├── build.gradle                  # 项目构建配置
├── settings.gradle               # 项目设置
├── gradle.properties             # Gradle属性
├── README.md                     # 项目说明
├── AMAP_API_SETUP.md            # 高德API配置说明
├── build.sh                     # Linux/Mac构建脚本
└── build.bat                    # Windows构建脚本
```

## 主要功能模块

### 1. 相机模块 (CameraManager)
- 初始化相机
- 拍照功能
- 前后摄像头切换
- 闪光灯控制

### 2. 水印模块 (WatermarkManager)
- 四种水印样式：简约、商务、多彩、极简
- 自动添加时间、位置、天气信息
- 自定义文字水印

### 3. 定位模块 (LocationManager)
- 集成高德地图定位API
- 获取详细地址信息
- 定位权限管理

### 4. 天气模块 (WeatherManager)
- 集成高德天气API
- 根据位置获取实时天气
- 天气信息展示

### 5. 相册模块
- 照片浏览和管理
- 照片删除和分享
- 网格布局展示

### 6. 设置模块
- 水印样式选择
- 自定义文字设置
- 显示选项配置
- 照片质量设置

## 技术栈

- **开发语言**: Kotlin/Java
- **架构模式**: MVVM
- **UI框架**: Material Design
- **相机**: Camera2 API/CameraX
- **图片处理**: Canvas绘制
- **网络请求**: Retrofit + OkHttp
- **地图服务**: 高德地图SDK
- **数据存储**: SharedPreferences + 文件系统
- **异步处理**: Kotlin Coroutines

## 构建说明

### 前置要求
- Android Studio Giraffe | 2022.3.1+
- Android SDK API 24+
- Kotlin 1.8.10+
- 高德地图API Key

### 构建步骤
1. 在 `gradle.properties` 中配置高德API Key
2. 运行构建脚本：
   - Windows: `build.bat`
   - Linux/Mac: `./build.sh`
3. 或使用 Android Studio 直接构建

## 权限说明
应用需要以下权限：
- `CAMERA`: 相机功能
- `ACCESS_FINE_LOCATION`: 精确定位
- `ACCESS_COARSE_LOCATION`: 大概定位
- `WRITE_EXTERNAL_STORAGE`: 存储照片
- `INTERNET`: 网络访问

## 作者
超人 (Superman)

## 版本
1.0.0