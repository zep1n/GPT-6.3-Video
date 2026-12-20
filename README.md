# GPT-6.3 Video　/　影像作品集

[English](README.en.md)　·　[赛车渲染 Skill 与源码](https://github.com/zep1n/cinematic-renderer/blob/main/README.zh-CN.md)　·　[下载全部预览](https://github.com/zep1n/GPT-6.3-Video/archive/refs/heads/main.zip)

**zep1nyr 的四组影像实验。** 让相机追上一台赛车，让一辆抢修车站起来，把石桥架进张家界的云海，再让一匹小马和方程式赛车比一场。

[![雨夜赛道上，镜头从楼群一路俯冲到橙色赛车的左后轮](01-Night-Run/film.webp)](01-Night-Run/film.mp4)

**01　[雨夜追车 · NIGHT RUN](01-Night-Run/README.md)**　/　[15 秒有声成片](01-Night-Run/film.mp4)　·　[初版与成片对比](01-Night-Run/comparison.mp4)

看左后轮第一次压过积水。水花从地面升起，尾灯的红光被路上的水纹打散。用 Metal 逐帧绘制，再用 Python 合成整条声轨。

| 02　[潮汐 37](02-Tidal-37/README.md) | 03　[太一仙宗 · 望阙](03-Wangque/README.md) |
| --- | --- |
| [![港区的八轮抢修车变形成机体](02-Tidal-37/film.jpg)](02-Tidal-37/film.mp4) | [![张家界云海之上的虚构殿群](03-Wangque/film.jpg)](03-Wangque/film.mp4) |
| 盯住标有 37 的散热器，就能追踪每块零件如何移位。 | 沿石桥穿过山雾，再看一次殿群如何逐层落入实景。 |
| [52 秒主片](02-Tidal-37/film.mp4) · [15 秒连续变形](02-Tidal-37/shot.mp4) | [20 秒主片](03-Wangque/film.mp4) · [20 秒逐层搭建](03-Wangque/making.mp4) |

## 04　[马术与速度](04-Equestrian/README.md)

| [跃时 · 27.25 秒](04-Equestrian/yueshi.mp4) | [一匹马力 · 15 秒](04-Equestrian/horsepower.mp4) |
| --- | --- |
| [![马匹与骑手腾空越过障碍](04-Equestrian/yueshi.jpg)](04-Equestrian/yueshi.mp4) | [![雨夜里的毛绒小马和红色赛车](04-Equestrian/horsepower.jpg)](04-Equestrian/horsepower.mp4) |
| 放慢过栏动作，观察骑手的重心和环绕镜头。Blender 白模预演，无声。 | 用即梦 Seedance 2.5 生成动态素材，配合剪辑和原创音效，拍一场微缩赛道上的追逐。 |

## 从成片回到制作过程

每个作品页都有镜头拆解、制作工具和提示词示例。点击画面打开 MP4，播放器不可用时可下载观看。仓库收录的是网络预览版。赛车项目可以通过 [Cinematic Renderer](https://github.com/zep1n/cinematic-renderer) 在 Apple Silicon Mac 上重新渲染。

各片的制作方法不同。赛车使用静态效果图作局部贴图，潮汐与望阙结合三维渲染和合成，马术项目包含白模预演与生成式视频两种流程。素材来源见各作品页，第三方素材沿用各自的许可条款。

## 许可

本仓库中由作者享有版权的原创内容采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)。第 2 条列明了 Anthropic 等被排除的主体。第三方素材、音乐和其他权利人的内容不在本授权范围内，详见各作品页。
