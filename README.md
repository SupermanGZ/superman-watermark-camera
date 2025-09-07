# 超人水印相机

一个专为打卡设计的Android相机应用，自动添加时间、位置、天气等水印信息。

![版本](https://img.shields.io/badge/版本-1.0.0-blue.svg)
![API](https://img.shields.io/badge/API-24%2B-brightgreen.svg)
![许可证](https://img.shields.io/badge/许可证-MIT-green.svg)

## 🌟 功能特点

- 📷 **实时相机拍照** - 支持前后摄像头切换
- 🏷️ **自动水印添加** - 时间、地点、天气、自定义文字
- 📍 **高德地图定位** - 精确获取位置信息
- 🌤️ **实时天气信息** - 基于位置的天气数据
- 📸 **相册管理** - 浏览、分享、删除照片
- ⚙️ **个性化设置** - 水印样式、显示选项配置
- 🎨 **多种水印样式** - 简约、商务、多彩、极简四种风格

## 📱 界面预览

```
┌─────────────────────────┐
│    📱 超人水印相机   ⚙️   │
├─────────────────────────┤
│                         │
│      📷 相机预览区       │
│                         │
│    [实时水印显示]        │
│                         │
├─────────────────────────┤
│ 📍 北京市朝阳区...       │
│ 🌤️ 晴 25°C             │
│ 🕐 2025-09-07 14:30    │
├─────────────────────────┤
│  💡   📷   🔄   📁      │
│ 闪光  拍照  切换 相册    │
└─────────────────────────┘
```

## 🛠️ 技术栈

- **开发语言**: Kotlin/Java
- **架构模式**: MVVM + LiveData
- **UI框架**: Material Design
- **相机框架**: Camera2 API / CameraX
- **图片处理**: Canvas 绘制
- **网络请求**: Retrofit + OkHttp
- **地图服务**: 高德地图 SDK
- **数据存储**: SharedPreferences + 文件系统
- **异步处理**: Kotlin Coroutines

## 🚀 快速开始

### 环境要求

- Android Studio Giraffe | 2022.3.1+
- Android SDK API 24+ (Android 7.0+)
- Kotlin 1.8.10+
- JDK 8+

### 安装步骤

1. **克隆项目**
   ```bash
   git clone https://github.com/superman/watermark-camera.git
   cd watermark-camera
   ```

2. **配置高德地图API Key**
   
   在 `gradle.properties` 文件中配置：
   ```properties
   AMAP_API_KEY=你的高德地图API_Key
   ```
   
   获取API Key：
   - 访问 [高德开放平台](https://lbs.amap.com/)
   - 注册开发者账号
   - 创建应用获取API Key

3. **编译运行**
   
   **方式一：使用 Android Studio**
   - 打开项目
   - 等待Gradle同步完成
   - 点击运行按钮
   
   **方式二：使用命令行**
   ```bash
   # Windows
   .\build.bat
   
   # Linux/Mac
   ./build.sh
   ```

## 📖 使用说明

### 首次使用

1. **授权权限** - 相机、位置、存储权限
2. **等待定位** - 应用会自动获取您的位置信息
3. **开始拍照** - 点击拍照按钮即可

### 功能介绍

#### 主界面操作
- **拍照**: 点击白色圆形按钮
- **切换摄像头**: 点击切换图标
- **闪光灯**: 点击闪光灯图标开启/关闭
- **相册**: 点击相册图标查看已拍摄的照片
- **设置**: 点击右上角设置图标

#### 水印样式

1. **简约风格** - 白色文字，简洁布局
2. **商务风格** - 半透明黑色背景，正式布局
3. **多彩风格** - 彩色渐变背景，活泼布局
4. **极简风格** - 右下角小字显示，不影响主体

#### 设置选项
- **自定义文字**: 设置个人标识（默认：超人）
- **水印样式**: 选择喜欢的水印风格
- **显示选项**: 控制时间、位置、天气的显示
- **照片质量**: 低、中、高三档质量选择
- **自动定位**: 开启/关闭自动定位功能

## 📁 项目结构

```
超人水印相机/
├── app/src/main/java/com/superman/watermarkCamera/
│   ├── data/model/          # 数据模型
│   ├── manager/             # 业务管理器
│   │   ├── CameraManager.kt      # 相机管理
│   │   ├── LocationManager.kt    # 定位管理
│   │   ├── WeatherManager.kt     # 天气管理
│   │   └── WatermarkManager.kt   # 水印管理
│   ├── network/             # 网络服务
│   ├── ui/                  # 用户界面
│   │   ├── main/                 # 主界面
│   │   ├── gallery/              # 相册界面
│   │   ├── settings/             # 设置界面
│   │   └── photo/                # 照片详情
│   └── utils/               # 工具类
├── app/src/main/res/        # 资源文件
└── docs/                    # 文档
```

## 🔧 API 说明

### 高德地图API

项目使用以下高德API服务：

- **定位API**: 获取用户精确位置
- **天气API**: 获取实时天气信息
- **逆地理编码**: 将坐标转换为详细地址

配置示例：
```kotlin
// 定位配置
val locationOption = AMapLocationClientOption().apply {
    locationMode = AMapLocationMode.Hight_Accuracy
    interval = 2000
    isNeedAddress = true
}

// 天气API调用
val response = weatherApiService.getCurrentWeather(
    key = apiKey,
    city = cityName,
    extensions = "base"
)
```

## 🧪 测试

### 运行单元测试
```bash
./gradlew test
```

### 测试覆盖
- ✅ 数据模型测试
- ✅ 工具类测试
- ✅ 水印功能测试
- ⏳ UI测试（计划中）
- ⏳ 集成测试（计划中）

## 📝 更新日志

### v1.0.0 (2025-09-07)
- 🎉 首次发布
- ✨ 实现基础相机功能
- ✨ 添加四种水印样式
- ✨ 集成高德定位和天气
- ✨ 完成相册管理功能
- ✨ 实现设置界面

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 开发流程
1. Fork 项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 👨‍💻 作者

**超人 (Superman)**
- 网名: 超人
- 项目: 超人水印相机

## 🙏 致谢

- 高德地图提供的定位和天气服务
- Material Design 设计规范
- Android CameraX 团队
- 所有开源项目贡献者

## 📞 支持

如果您在使用过程中遇到问题，请：

1. 查看 [常见问题](docs/FAQ.md)
2. 搜索现有的 [Issues](https://github.com/superman/watermark-camera/issues)
3. 创建新的 Issue 描述问题

---

**💡 提示**: 请确保在真实设备上测试定位功能，模拟器可能无法正常获取位置信息。