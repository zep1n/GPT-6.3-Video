[全部作品](../README.md) · [English](README.en.md) · [渲染 Skill](https://github.com/zep1n/cinematic-renderer/blob/main/README.zh-CN.md)

# 01　NIGHT RUN · 雨夜追车

镜头从楼群上方冲下来，钻进车阵。转弯时，穿越机贴近左后轮，尾翼上的 `zep1nyr` 刚好能读清。耳边只有引擎、换挡、风雨和压水声。

| [成片 · 15 秒](film.mp4) | [初版与成片 · 7.5 秒](comparison.mp4) |
| :---: | :---: |
| [![线框、白模、材质和雨夜成片在同一个机位展开，镜头随后俯冲到车尾](film.webp)](film.mp4) | [![上方初版蓝色灯廊，下方成片雨夜追拍](comparison.webp)](comparison.mp4) |
| 1920 × 1080 · 24 fps · 无配乐 | 上为初版，下为成片 · 原速后半速 |

## 这 15 秒怎么拍

| 时间 | 镜头 | 观察点 |
| --- | --- | --- |
| 0–3.5 秒 | 同一机位并排呈现线框、白模、车漆和成片 | 水花越过分割线，左后轮遮挡画面 |
| 3.5–10.5 秒 | 俯冲入弯，穿过车阵 | 远景向下移动，眼前护栏加速后掠 |
| 10.5–13 秒 | 低位跟拍尾翼 | 冷光穿过水雾，红色反光在积水里断开 |
| 13–15 秒 | 掠过车侧，切到字卡 | 尾翼离开构图后，听最后一次引擎变化 |

## 试拍提示词

> 用 $cinematic-renderer 拍 10.5 到 13 秒的贴地追车。保留橙色车漆和 zep1nyr 字样。相机抖动调到 0.7，水雾调到 1.15。先看第 11.68 秒的静帧，再按同样的设置输出 1080p 片段，保留拟音，不加配乐。

## 画面和声音

用 C++ 构建车辆和镜头轨迹，在 Apple Silicon 上用 Metal 逐帧渲染湿路倒影、水雾和镜头水滴。Python 合成立体声，FFmpeg 编码。成片使用一张 AI 静态效果图提供尾翼图案和局部车尾材质，没有使用视频生成模型。两版追拍的相机路径和光线都有调整。

[查看可直接运行的源码与安装说明](https://github.com/zep1n/cinematic-renderer) · [观看纯程序材质版本](https://github.com/zep1n/cinematic-renderer/blob/main/docs/night-run.mp4)
