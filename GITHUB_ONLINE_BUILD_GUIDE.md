# 超人水印相机 - GitHub在线编译APK指南

## 🚀 概述
本指南将帮助您将项目上传到GitHub并使用GitHub Actions自动编译APK，完全避免本地环境配置问题。

## 📋 准备工作

### 1. 创建GitHub账户
- 访问 [github.com](https://github.com) 注册账户
- 验证邮箱地址

### 2. 安装Git（可选）
如果要使用命令行：
- 下载：https://git-scm.com/downloads
- 安装后配置用户信息：
```bash
git config --global user.name "超人"
git config --global user.email "your-email@example.com"
```

## 🌐 方法一：通过GitHub网页上传（推荐新手）

### 步骤1：创建新仓库
1. 登录GitHub
2. 点击右上角 "+" → "New repository"
3. 填写仓库信息：
   - Repository name: `superman-watermark-camera`
   - Description: `超人水印相机 - 智能拍照打卡应用`
   - 设置为 Public（公开）或 Private（私有）
   - ✅ 勾选 "Add a README file"
4. 点击 "Create repository"

### 步骤2：上传项目文件
1. 在新建的仓库页面，点击 "uploading an existing file"
2. 将以下文件夹和文件拖拽到上传区域：
   ```
   📁 .github/          (GitHub Actions配置)
   📁 app/              (应用源代码)
   📁 gradle/           (Gradle包装器)
   📄 build.gradle     (项目构建配置)
   📄 gradle.properties (Gradle属性)
   📄 gradlew.bat      (Windows Gradle包装器)
   📄 settings.gradle  (项目设置)
   📄 README.md        (项目说明)
   📄 *.md             (所有文档文件)
   ```

3. ⚠️ **不要上传以下文件**：
   ```
   ❌ .gradle/         (本地缓存)
   ❌ .idea/           (IDE配置)
   ❌ local.properties (本地SDK路径)
   ❌ *.bat            (Windows脚本)
   ❌ *.log            (日志文件)
   ```

4. 填写提交信息：`初始项目上传`
5. 点击 "Commit changes"

### 步骤3：等待自动编译
1. 上传完成后，GitHub会自动检测到 `.github/workflows/build-apk.yml`
2. 点击仓库顶部的 "Actions" 标签
3. 会看到自动运行的编译任务
4. 等待编译完成（通常需要3-5分钟）

## 💻 方法二：使用Git命令行

### 步骤1：初始化本地仓库
```bash
cd c:\App\SupermanSYXJ
git init
git add .
git commit -m "初始项目提交"
```

### 步骤2：连接到GitHub仓库
```bash
git remote add origin https://github.com/你的用户名/superman-watermark-camera.git
git branch -M main
git push -u origin main
```

## 📱 下载编译好的APK

### 方法1：从Actions页面下载
1. 进入GitHub仓库
2. 点击 "Actions" 标签
3. 选择最新的成功编译任务（绿色✅）
4. 在 "Artifacts" 部分下载：
   - `超人水印相机-debug.zip` - 调试版APK
   - `超人水印相机-release.zip` - 发布版APK

### 方法2：从Releases页面下载
编译成功后，APK会自动发布到Releases页面，方便用户下载。

## 🔧 编译配置详情

项目已预配置以下编译环境：
- **运行环境**: Ubuntu最新版
- **Java版本**: OpenJDK 17
- **构建工具**: Gradle
- **编译目标**: 
  - Debug APK（调试版）
  - Release APK（发布版）

## 📊 自动编译触发条件

GitHub Actions会在以下情况自动编译：
- ✅ 推送代码到 `main` 或 `master` 分支
- ✅ 创建Pull Request
- ✅ 手动触发编译

## 🎯 优势对比

### GitHub Actions在线编译 ✅
- ✅ 无需本地环境配置
- ✅ 统一的编译环境
- ✅ 自动化CI/CD流程
- ✅ 支持多版本并行编译
- ✅ 编译历史记录
- ✅ 免费使用（公开仓库）

### 本地编译 ❌
- ❌ 需要复杂的环境配置
- ❌ 不同机器环境差异大
- ❌ 需要下载大量依赖
- ❌ 可能遇到各种环境问题

## 🆘 常见问题

### Q: 编译失败怎么办？
A: 
1. 检查Actions日志中的错误信息
2. 确保所有必要文件都已上传
3. 检查代码是否有语法错误

### Q: 如何更新代码后重新编译？
A: 
1. 上传新的代码文件
2. GitHub会自动检测变化并重新编译

### Q: 可以私有仓库使用吗？
A: 可以，但私有仓库有编译时间限制（每月2000分钟免费）

## 🎉 下一步

1. 按照本指南上传项目到GitHub
2. 等待自动编译完成
3. 下载APK到手机安装测试
4. 如需修改代码，直接在GitHub网页编辑或本地修改后上传

---

**作者**: 超人  
**项目**: 超人水印相机  
**更新**: 2025-09-07