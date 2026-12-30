# 下载与上游项目索引（Fork 归档说明）

> 本仓库由 `margbug01/MyDouyin` Fork 而来，源码、分支、标签与提交历史均来自上游；安装包未在本仓库 Release 内重新上传，以下为官方下载地址与选型说明，便于归档查阅。

## 一、上游项目地址

| 项目 | 地址 |
| --- | --- |
| 上游源码仓库 | https://github.com/margbug01/MyDouyin |
| 上游作者 | [@margbug01](https://github.com/margbug01) |
| 官网（多线路加速下载） | https://mydouyin.pages.dev/#install |
| 赞助作者（爱发电） | https://afdian.com/a/margbug01 |
| 开源协议 | Apache-2.0 |

## 二、安装包下载入口

### 桌面端（macOS / Windows / Linux）
- 最新版 Release：https://github.com/margbug01/MyDouyin/releases/latest
- 全部桌面端历史版本：https://github.com/margbug01/MyDouyin/releases

### 移动端（Android 手机 / 平板 / TV、iOS）
- 最新版（`mobile-latest`）：https://github.com/margbug01/MyDouyin/releases/tag/mobile-latest
- 全部移动端历史版本：Release 列表中 `mobile-v0.4.x` 标签

## 三、各平台安装包选型

### Windows 10 / 11（x64 / ARM64）
- 64 位 Intel/AMD：`mydouyin-setup-<版本>-amd64.exe`
- ARM64：`mydouyin-setup-<版本>-arm64.exe`
- PowerShell 一行安装：

```powershell
irm https://mydouyin.pages.dev/mydouyin/install.ps1 | iex
```

### macOS 13 Ventura 及以上
- Apple Silicon（M 系列）：`mydouyin-<版本>-arm64.dmg`
- Intel：`mydouyin-<版本>-amd64.dmg`
- 拖入 `/Applications`；首次打开若被拦截，在「系统设置 › 隐私与安全性」点「仍要打开」，或执行：

```sh
xattr -dr com.apple.quarantine /Applications/MyDouyin.app
```

### Linux（x86_64，实验性）
- 发行包：`.deb` / `.rpm` / `.tar.gz`，一行安装：

```sh
curl -fsSL https://mydouyin.pages.dev/mydouyin/install.sh | sh
```

### Android 6.0+（手机 / 平板）
- 不确定架构选通用包：`mydouyin-tv-<版本>-universal.apk`
- 64 位：`arm64-v8a`；32 位：`armeabi-v7a`

### Android 5.1（API 22）老电视
- 独立包：`mydouyin-tv-api22-<版本>-<架构>.apk`

### iOS / iPadOS 15.0+（侧载，未签名）
- 安装包：`mydouyin-ios-<版本>-unsigned.ipa`
- 侧载工具：TrollStore / SideStore / AltStore / Sideloadly
- SideStore / AltStore 源：`https://mydouyin.pages.dev/mydouyin/sidestore-source.json`

### Docker Web 浏览器客户端（NAS / Linux）
- Compose 模板：`docker-compose.web.yml`，须先设置 `MYDOUYIN_WEB_PASSWORD`

```sh
docker compose -f docker-compose.web.yml up -d
```

### 无头 Docker 客厅伴侣服务端

```sh
mkdir -p data && chown 10001:10001 data && docker compose up -d --build
```

## 四、备用下载线路

国内无法直连 GitHub 时，可使用官网加速页切换线路：https://mydouyin.pages.dev/#install

非 CF 备用直连前缀（无代理时可用）：
`https://wget.la/https://github.com/margbug01/MyDouyin/releases/latest/download/`

## 五、注意事项

- MyDouyin 为第三方非官方开源客户端，与抖音、红果短剧、B站、YouTube、TikTok、喜马拉雅等平台无官方关联。
- 登录个人账号存在平台风控风险，仅浏览视频 / 短剧建议使用免登录模式。
- Windows 安装包由 SignPath 免费代码签名；macOS 包为临时签名（ad-hoc），首次打开需手动放行。
