# 安装指南

本页介绍如何下载、安装并启用 iKit。

## 下载

从 [Releases](https://github.com/xuzheyang/iKit-release/releases) 页面下载最新版本的 `.dmg` 或 `.zip` 安装包。

## 安装步骤

### 1. 安装应用

**DMG 安装包：**
1. 双击打开下载的 `.dmg` 文件
2. 将 `iKit.app` 拖入「应用程序」文件夹
3. 弹出 DMG 磁盘映像

<!-- 📷 需要截图：DMG 打开后的窗口，显示 iKit.app 和 Applications 快捷方式 -->

**ZIP 压缩包：**
1. 双击解压 `.zip` 文件
2. 将 `iKit.app` 移动到「应用程序」文件夹

### 2. 首次打开

由于 iKit 未经 Apple 公证，首次打开时可能会提示"无法打开"：

<!-- 📷 需要截图：Gatekeeper 提示 "无法打开" 的弹窗 -->

**解决方法：**

1. 打开「系统设置」→「隐私与安全性」
2. 滚动到下方，找到关于 iKit 的提示
3. 点击「仍要打开」

<!-- 📷 需要截图：系统设置中的 "仍要打开" 按钮位置 -->

或者使用终端命令移除隔离属性：

```bash
xattr -cr /Applications/iKit.app
```

### 3. 启用 Finder 扩展

这是最关键的一步！iKit 的右键菜单功能需要启用 Finder 扩展才能生效。

1. 打开「系统设置」
2. 进入「隐私与安全性」→「扩展」→「已添加的扩展」
3. 找到「iKit」，勾选「iKit Finder」

<!-- 📷 需要截图：系统设置 → 扩展 → 已添加的扩展，显示 iKit Finder 勾选状态 -->

**注意：** 如果列表中没有看到 iKit，请确保已经打开过一次 iKit 应用。

### 4. 验证安装

1. 打开 Finder，进入任意文件夹
2. 右键点击任意文件或文件夹
3. 如果看到 iKit 的菜单项，说明安装成功

<!-- 📷 需要截图：右键菜单中显示 iKit 菜单项 -->

## 菜单栏图标

安装成功后，iKit 会在菜单栏显示一个图标，点击可以：

- 打开偏好设置
- 快速访问各项功能
- 退出应用

<!-- 📷 需要截图：菜单栏图标和下拉菜单 -->

## 开机自启动

如果希望 iKit 开机自动启动：

1. 点击菜单栏的 iKit 图标
2. 选择「偏好设置」
3. 在「通用」标签页中勾选「登录时启动」

## 卸载

如需卸载 iKit：

1. 退出 iKit（点击菜单栏图标 → 退出）
2. 将 `/Applications/iKit.app` 移到废纸篓
3. 可选：删除配置文件
   ```bash
   rm -rf ~/Library/Group\ Containers/group.com.ikit.app
   rm -rf ~/Library/Containers/com.ikit.app
   rm -rf ~/Library/Containers/com.ikit.app.FinderSync
   ```

## 下一步

安装完成后，查看 [[Features|功能介绍]] 了解 iKit 的各项功能。
