<h1 align="center" style="padding-top: 60px;padding-bottom: 40px;">
    <a href="https://electerm.org">
        <img src="https://github.com/electerm/electerm-resource/raw/master/static/images/electerm.png", alt="" />
    </a>
</h1>

**语言:** [English](README.md) | [中文](README_cn.md)

# cpp Electerm 同步服务器

[![Build Status](https://github.com/electerm/electerm-sync-server-cpp/actions/workflows/linux.yml/badge.svg)](https://github.com/electerm/electerm-sync-server-cpp/actions)


一个简单的 electerm 数据同步服务器。

## 依赖项

### 系统依赖

**macOS (使用 Homebrew):**

```bash
brew install cmake boost asio sqlite3
```

**Ubuntu/Debian:**

```bash
sudo apt update
sudo apt install cmake libboost-all-dev libasio-dev libssl-dev libsqlite3-dev
```

**CentOS/RHEL/Fedora:**

```bash
sudo yum install cmake boost-devel asio-devel openssl-devel sqlite-devel  # CentOS/RHEL
# 或
sudo dnf install cmake boost-devel asio-devel openssl-devel sqlite-devel  # Fedora
```

### 项目依赖

项目使用 Crow (web 框架) 和 jwt-cpp 头文件，这些会自动下载。

## 设置

```bash
git clone git@github.com:electerm/electerm-sync-server-cpp.git
cd electerm-sync-server-cpp

# 创建环境文件，然后编辑 .env
cp sample.env .env
# 编辑 .env 设置您的 JWT_SECRET 和 JWT_USERS

# 下载项目依赖 (Crow 和 jwt-cpp 头文件)
./scripts/init

# 构建项目
./scripts/build

# 运行服务器
./scripts/run
```

服务器将启动并显示类似信息：

```text
server running at http://127.0.0.1:7837
```

## 配置

编辑 `.env` 文件进行配置：

- `PORT`: 服务器端口 (默认: 7837)
- `HOST`: 服务器主机 (默认: 127.0.0.1)
- `JWT_SECRET`: JWT 令牌的密钥 (生产环境请更改!)
- `JWT_USERS`: 允许的用户名列表，用逗号分隔
- `FILE_STORE_PATH`: 可选的数据存储路径 (默认为当前目录)

## 在 Electerm 中使用

在 electerm 同步设置中，设置自定义同步服务器：

- **服务器 URL**: `http://127.0.0.1:7837`
- **JWT_SECRET**: 您的 `.env` 中的 JWT_SECRET
- **JWT_USER_NAME**: 您的 `.env` 中的某个 JWT_USERS

## API 端点

- `GET /api/sync` - 检索用户数据 (需要 JWT 认证)
- `POST /api/sync` - 测试端点 (需要 JWT 认证)
- `PUT /api/sync` - 存储用户数据 (需要 JWT 认证)
- `GET /test` - 健康检查端点

## 测试

```bash
./scripts/test
```

## 编写自己的数据存储

以 [src/data_store.hpp](src/data_store.hpp) 为例实现您自己的读写方法。

## 其他语言的同步服务器

[https://github.com/electerm/electerm/wiki/Custom-sync-server](https://github.com/electerm/electerm/wiki/Custom-sync-server)

## 关于 electerm

electerm 是一款开源终端，支持 SSH、SFTP、Telnet、串口、RDP、VNC、Spice 和 FTP (Linux, Mac, Windows, Android, HarmonyOS, iOS)。

<p>
  <a href="https://electerm.org/zh-cn/#windows"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/windows.svg" width="104" alt="下载 Windows 版"></a>
  <a href="https://electerm.org/zh-cn/#mac"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/mac.svg" width="104" alt="下载 macOS 版"></a>
  <a href="https://electerm.org/zh-cn/#linux"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/linux.svg" width="104" alt="下载 Linux 版"></a>
  <a href="https://electerm.org/zh-cn/#android"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/android.svg" width="104" alt="下载 Android 版"></a>
  <a href="https://electerm.org/zh-cn/#harmony"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/harmony.svg" width="104" alt="下载 HarmonyOS 版"></a>
  <a href="https://electerm.org/zh-cn/#ios"><img src="https://raw.githubusercontent.com/electerm/electerm-resource/master/static/icons/ios.svg" width="104" alt="下载 iOS 版"></a>
</p>

<p>
  <a href="https://electerm.org/zh-cn/#windows-win7">Windows&nbsp;7</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#mac">macOS&nbsp;10.15+</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">Ubuntu&nbsp;18.04</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">UOS</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-x86_64_legacy">麒&#8288;麟</a>
  &emsp;
  <a href="https://electerm.org/zh-cn/#linux-loong64">龙&#8288;芯</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-riscv64">RISC&#8209;V</a>&nbsp;·&nbsp;<a href="https://electerm.org/zh-cn/#linux-ppc64le">PowerPC</a>
</p>

<p>
  <a href="https://electerm.org">主页</a> ·
  <a href="https://docs.electerm.org">文档</a> ·
  <a href="https://theme.electerm.org">主题</a> ·
  <a href="https://github.com/electerm/electerm-web-docker">Docker</a> ·
  <a href="https://demo.electerm.org">在线演示</a> ·
  <a href="https://www.microsoft.com/store/apps/9NCN7272GTFF">微软商店</a> ·
  <a href="https://apps.apple.com/us/app/electerm/id6792971552">App&nbsp;Store</a> ·
  <a href="https://play.google.com/store/apps/details?id=org.electerm.electerm">Google&nbsp;Play</a> ·
  <a href="https://appgallery.huawei.com/app/detail?id=org.electerm.electerm">华&#8288;为&#8288;应&#8288;用&#8288;市&#8288;场</a> ·
  <a href="https://snapcraft.io/electerm">Snap&nbsp;商店</a>
  <br>
  <a href="https://repos.electerm.org/deb">deb&nbsp;仓库</a> ·
  <a href="https://repos.electerm.org/rpm">rpm&nbsp;仓库</a> ·
  <a href="https://github.com/electerm/electerm-android">Android</a> ·
  <a href="https://github.com/electerm/electerm-harmony">鸿蒙</a>
</p>

<div>🌐 <strong><a href="https://cloud.electerm.org">electerm 在线版</a></strong> — 公共免费在线 electerm 应用</div>
<div>🤖 <strong><a href="https://ai.electerm.org">electerm AI</a></strong> — 免费为 electerm 用户提供 AI</div>
<div>💻 <strong><a href="https://github.com/electerm/electerm-web">electerm-web</a></strong> — 运行于浏览器(支持移动设备)的 web app 版本</div>

## 许可证

MIT
