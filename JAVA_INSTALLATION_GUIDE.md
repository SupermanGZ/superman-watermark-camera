# 超人水印相机 - Java 安装指南

## ☕ Java环境安装

### 确认：您需要安装Java
检测结果：❌ 系统未安装Java环境
项目要求：✅ JDK 8+ (推荐 JDK 11 或 JDK 17)

## 🚀 推荐安装方案

### 方案一：Microsoft OpenJDK（推荐）
```
下载地址：https://docs.microsoft.com/en-us/java/openjdk/download
版本选择：JDK 17 (LTS长期支持版本)
安装文件：microsoft-jdk-17.x.x-windows-x64.msi
```

### 方案二：Eclipse Temurin（开源推荐）
```
下载地址：https://adoptium.net/
版本选择：JDK 17 (LTS) 或 JDK 11 (LTS)
安装文件：OpenJDK17U-jdk_x64_windows_hotspot_xx.x.x_xx.msi
```

### 方案三：Oracle JDK（官方版本）
```
下载地址：https://www.oracle.com/java/technologies/downloads/
版本选择：JDK 17 或 JDK 11
注意：商业使用需要许可证
```

## 📝 安装步骤

### 1. 下载JDK
- 选择上述任一方案下载JDK
- 推荐下载JDK 17（最新LTS版本）

### 2. 安装JDK
```
1. 双击下载的 .msi 文件
2. 按照安装向导进行安装
3. 默认安装路径通常为：C:\Program Files\Java\jdk-17
```

### 3. 配置环境变量（重要）
```
设置 JAVA_HOME:
- 变量名：JAVA_HOME
- 变量值：C:\Program Files\Java\jdk-17

更新 PATH:
- 在PATH变量中添加：%JAVA_HOME%\bin
```

### 4. 验证安装
```bash
# 重新打开命令提示符后执行
java -version
javac -version
```

预期输出：
```
java version "17.0.x" 2023-xx-xx LTS
Java(TM) SE Runtime Environment (build 17.0.x+xx)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.x+xx, mixed mode)
```

## ⚡ 快速安装命令（Windows）

### 使用 Chocolatey（如果已安装）
```powershell
# 安装 Chocolatey 包管理器（如果没有）
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# 安装OpenJDK 17
choco install openjdk17
```

### 使用 winget（Windows 10/11）
```powershell
# 搜索可用的JDK
winget search openjdk

# 安装Microsoft OpenJDK 17
winget install Microsoft.OpenJDK.17
```

## 🎯 针对超人水印相机项目

### 项目配置信息
- **当前配置**：JDK 8 兼容性
- **Gradle版本**：8.0
- **Android Gradle Plugin**：8.1.0
- **Kotlin版本**：1.8.10

### 兼容性确认
```
✅ JDK 8  - 完全兼容
✅ JDK 11 - 完全兼容（推荐）
✅ JDK 17 - 完全兼容（推荐）
✅ JDK 21 - 完全兼容
```

## 🔧 安装后操作

### 1. 重启命令提示符
```
关闭当前命令提示符窗口
重新打开以加载新的环境变量
```

### 2. 验证Java环境
```bash
java -version
javac -version
echo %JAVA_HOME%
```

### 3. 测试项目编译
```bash
cd c:\App\SupermanSYXJ
.\gradlew.bat --version
```

## ❓ 常见问题

### Q: 安装多个Java版本怎么办？
A: 通过JAVA_HOME环境变量控制使用哪个版本

### Q: 环境变量设置后不生效？
A: 需要重新打开命令提示符窗口

### Q: 选择JDK 8还是JDK 17？
A: 推荐JDK 17（LTS版本），向后兼容性更好

## 📞 后续步骤

安装Java后，您就可以：
1. ✅ 编译超人水印相机APK
2. ✅ 使用Gradle构建工具
3. ✅ 运行Android开发工具

---
**提示**：安装Java是Android开发的第一步，没有Java环境就无法编译任何Android项目。