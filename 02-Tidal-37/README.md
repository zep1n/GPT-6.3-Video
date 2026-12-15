[← 返回作品集](../README.md)　/　[English](README.en.md)

# 02　潮汐 37 · TIDAL 37

一辆八轮港区抢修车在雨后的码头起身。盯住车侧写着 **37** 的蓝色散热器外壳，看看最后它们落在了哪里。

| [▶ 从建模到成片 · 52 秒](film.mp4) | [▶ 一镜到底 · 15 秒](shot.mp4) |
| :---: | :---: |
| [![潮汐 37 站在湿润的港区地面上，两个编号 37 朝向镜头](film.jpg)](film.mp4) | [![变形前的八轮抢修车，红色驾驶室后是蓝色散热器舱](shot.jpg)](shot.mp4) |

网页预览为 1280 × 720，24 帧/秒，立体声。原片为 2560 × 1440。全片保留机械拟音和港区环境声，无配乐和旁白。

## 镜头拆解

| 主片时间 | 画面 | 可以留意的细节 |
| --- | --- | --- |
| 0–1 秒 | 重踏与头部特写 | 脚落地后，撞击的余音延续到灯带亮起。 |
| 1–37 秒 | Blender 搭建回放 | 从轮毂截面开始，逐步装上八个轮组、液压件和车身。镜头最后推入渲染窗口，从同一角度切到港区。 |
| 37–52 秒 | 连续 360 帧变形 | 前轮卸载，支脚接替承重。驾驶室分开，机体站稳后，手指依次扣紧。 |

## 如何制作

在 Blender 5.3 里逐步重放建模操作，录制窗口画面并剪成搭建段。变形段以 95 组机械总成驱动动作，车身、湿地、接触阴影由 Cycles 渲染。Unreal Engine 5.9 输出港区远景 HDR，供 Blender 投射海雾、吊机与天空。

声轨跟随机械运动。两只手腕在三维空间里的速度控制液压泵录音的播放速度，画面中的位置控制左右声像。两脚落地相隔约 0.23 秒，戴耳机能分辨两次冲击。

## 试试这段提示词

> 设计一个 15 秒、24 帧/秒的连续低机位镜头。雨后码头，一辆红色驾驶室、蓝色侧舱的八轮抢修车缓慢起身。保持车侧两个 37 号外壳清晰可辨。轮胎离地前，让观众看清下一处支撑。两脚错开落地，手指逐节握紧，最后抬头点亮灯带。声音只留柴油机、液压泵、金属锁止和远处的港区风声。

## 素材鸣谢

- 灯光与表面材质采用 [Poly Haven](https://polyhaven.com/license) 的 [Freight Station](https://polyhaven.com/a/freight_station)、[Rusty Metal 02](https://polyhaven.com/a/rusty_metal_02)、[Rusty Metal 03](https://polyhaven.com/a/rusty_metal_03)、[Asphalt 04](https://polyhaven.com/a/asphalt_04)、[Dirty Concrete](https://polyhaven.com/a/dirty_concrete) 和 [Worn Concrete Floor](https://polyhaven.com/a/worn_concrete_floor)。
- 拟音使用五段 Freesound [CC0](https://creativecommons.org/publicdomain/zero/1.0/) 录音，分别来自 [ibirdfilm · 柴油机](https://freesound.org/people/ibirdfilm/sounds/128160/)、[bruno.auzet · 港区](https://freesound.org/people/bruno.auzet/sounds/838020/)、[Elements-Library · 滴水](https://freesound.org/people/Elements-Library/sounds/683772/)、[peridactyloptrix · 液压泵](https://freesound.org/people/peridactyloptrix/sounds/221925/) 和 [timonunderwater · 门闩](https://freesound.org/people/timonunderwater/sounds/532787/)。
