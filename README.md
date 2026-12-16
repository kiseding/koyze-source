lx-music-source
洛雪音乐源，内容源于网络

在线导入 - 加速链接

xunhuisi
https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/koyze-source.js

Huibq
https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/huibq/latest.js

Flower
https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/flower/latest.js

LX
https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/lx-music-source.js

Grass
https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/grass/latest.js

JuheApi
https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/juhe/latest.js

QDY
https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/qdy/latest.js


### 其他加速站点

当以上链接无法访问时，可将连接开头的 `https://ghproxy.net/` 替换为下边任一地址，然后重试。

- https://gh.llkk.cc/
- https://github.moeyy.xyz/
- https://ghproxy.cn/
- https://gh.api.99988866.xyz/
- https://ghp.ci/
- https://gh-proxy.org/

> 加速链接仅推荐访问GitHub受限的用户使用，如果你的网络可以流畅访问GitHub，建议直接使用原始链接。

部分数据来源
@pdone
@Suxiaoqinx/Netease_url
@CharlesPikachu/musicdl

---

## Koyze 平台配置

每个平台一份 `platform-<id>.json`，格式 `koyze-platform-api/1`。可在应用内「平台 → 导入」按链接/文件载入，也可在对应平台的「换 API」里只导入那一家。

| 平台 | 原始链接 | 加速链接 |
| --- | --- | --- |
| QQ音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-tx.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-tx.json |
| 酷我音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-kw.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-kw.json |
| 网易云音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-wy.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-wy.json |
| 酷狗音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-kg.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-kg.json |
| 汽水音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-qishui.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-qishui.json |
| 咪咕音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-mg.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-mg.json |
| 波点音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-bodian.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-bodian.json |
| 哔哩哔哩 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-bilibili.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-bilibili.json |

咪咕音乐支持歌曲和歌单搜索、歌单链接导入、专辑、榜单和评论。支持歌词文件的 Koyze 客户端会读取 `lrcUrl` 提供的逐行歌词和 `trcUrl` 提供的翻译，缺少链接时通过歌曲详情补取。仅刷新配置无法让 v0.1.4 读取这些文件。播放需另行导入支持 `mg` 的音源脚本。

波点音乐支持歌曲和歌单搜索、专辑、榜单、相似歌曲和热门评论。逐行歌词由酷我同曲目接口提供，部分歌曲可能无歌词。播放需另行导入支持 `bodian` 的音源脚本。

哔哩哔哩支持音乐区视频搜索、排行榜、相关视频、评论和 UP 主公开合集链接导入。歌手栏显示 UP 主，播放需另行导入支持 `bilibili` 的音源脚本。

八平台合并包（一次导入全部，沿用原链接）

原始链接
https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platforms-five-bundle.json

加速链接
https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platforms-five-bundle.json
