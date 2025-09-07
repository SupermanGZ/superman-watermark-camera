# 高德地图API Key配置说明

为了使用高德地图的定位和天气功能，你需要：

1. 访问高德开放平台：https://lbs.amap.com/
2. 注册开发者账号
3. 创建应用获取API Key
4. 在项目根目录的 `gradle.properties` 文件中配置：

```
AMAP_API_KEY=你的API_Key
```

## 所需权限

应用需要以下权限：
- 定位权限（ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION）
- 网络权限（INTERNET, ACCESS_NETWORK_STATE）
- 相机权限（CAMERA）
- 存储权限（WRITE_EXTERNAL_STORAGE）

## 功能说明

1. **定位功能**：获取用户当前位置，显示详细地址信息
2. **天气功能**：根据位置获取实时天气信息
3. **水印功能**：将位置、天气、时间等信息添加到照片中

## 注意事项

- 请确保在真实设备上测试定位功能
- 模拟器可能无法正常获取位置信息
- 首次使用需要用户授权位置权限