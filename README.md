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
| 5sing原创音乐 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-fivesing.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-fivesing.json |
| 喜马拉雅 | https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-ximalaya.json | https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platform-ximalaya.json |

十个平台都在 `checkQuery` 中指定常规音源检测的首选搜索词，并在存在 VIP 限制的平台通过 `vipCheckQuery` 指定 VIP 曲目检测词（支持 VIP 检测的客户端通过完整音频校验后会展示 VIP 徽章）。检测只覆盖已导入音源脚本声明支持的平台和音质，搜到样本不保证能播放。

QQ 音乐和网易云音乐支持歌单搜索、查看曲目和链接导入。支持 `playlist.useForSearch` 的客户端在网易云搜索页也会批量读取歌单曲目。旧版客户端可能只显示前 10 首，可以用分享链接导入完整歌单。

咪咕音乐支持歌曲和歌单搜索、歌单链接导入、专辑、榜单和评论。逐行歌词通过 LRCLIB 按歌名和歌手匹配，部分版本可能缺失或不同步。播放需另行导入支持 `mg` 的音源脚本。

波点音乐支持歌曲和歌单搜索、公开歌单分享链接导入、专辑、榜单、相似歌曲和热门评论。粘贴分享链接时请保留 `playlistId` 和来源参数。支持 `playlistVariants` 的客户端优先按 `source` 或 `sourceType` 区分来源 4 和 5。旧版客户端或缺少来源时会自动判断，同号歌单可能匹配错误。逐行歌词由酷我同曲目接口提供，部分歌曲可能无歌词。播放需另行导入支持 `bodian` 的音源脚本。

哔哩哔哩支持音乐区视频搜索、排行榜、相关视频、评论和 UP 主公开合集链接导入。支持 `playlistVariants` 的客户端还可以导入公开收藏夹（如空间中带 `favlist?fid=` 的链接），每次最多读取 100 页，每页 20 项。失效、不可见或缺少 BV 号的条目可能缺失。歌手栏显示 UP 主，播放需另行导入支持 `bilibili` 的音源脚本。

5sing原创音乐（`fivesing`）支持歌曲和歌单搜索、公开歌单分享链接导入、原创/翻唱排行榜、单曲详情、动态 LRC 歌词和歌曲评论，走官方单级 HTTPS 域名 `5sapi.kugou.com`。播放需另行导入支持 `fivesing` 的音源脚本。

喜马拉雅支持单集搜索，在歌单页可搜索专辑，也可通过公开专辑链接导入。未登录时专辑详情和导入仅包含首页，最多 30 集。播放需另行导入支持 `ximalaya` 的音源脚本。

十平台合并包（一次导入全部，沿用原链接）

原始链接
https://raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platforms-five-bundle.json

加速链接
https://gh-proxy.org/raw.githubusercontent.com/kiseding/koyze-source/refs/heads/main/platforms-five-bundle.json
