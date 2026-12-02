# NEXUS 安装包

NEXUS 安卓代理客户端的安装包发布页。源码不在这里。

**[下载最新版本](https://github.com/Kingvast/NEXUS-releases/releases/latest)**

| 文件 | 适用设备 |
|---|---|
| `NEXUS-版本号-arm64-v8a.apk` | 绝大多数手机 |
| `NEXUS-版本号-armeabi-v7a.apk` | 老旧的 32 位手机 |
| `NEXUS-版本号-universal.apk` | 全量包,不确定选哪个时用它 |
| `NEXUS-版本号-x86_64.apk` | 电脑上的安卓模拟器 |

装好以后 NEXUS 会自动检查更新,有新版本时在 App 里一键更新。每个版本附带 `SHA256SUMS.txt`,App 下载后会自动校验。

## update.json

```json
{ "min-version": "1.1.1" }
```

最低可用版本。低于它的 NEXUS 会停止使用、不能连接,只能更新。直接在网页上编辑这个文件即可生效,不用发新版本;删除文件即解除限制。
