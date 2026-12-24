# 2025 款蒙迪欧运动版（中国版）

我在自己的蒙迪欧上用的是一加 6T、Red Panda（红熊） 和福特 Q4 线束。其他设备我没测过。

- **横向（看车道、打方向）**：横向辅助启用后，由 openpilot 看车道、控制方向盘。
- **纵向（跟车、加速、刹车）**：巡航时仍由原车 ACC 负责。

安装时，仓库填 `pangjiazuo/sunnypilot`，分支填 `mondeo-sport-cn-2025`。装好以后，在车型列表里选 **Ford Mondeo Sport 2025** 就行。

## 想看代码，从哪里找？

- **看车型适配**：点进 [opendbc_repo](./opendbc_repo)，就是安装分支实际用的那一版车型代码。想按文件找，可以先看[蒙迪欧车型文件说明](https://github.com/pangjiazuo/sunnypilot/tree/mondeo-opendbc#readme)。
- **看 Panda 固件**：[panda](./panda) 里是固件源码；设备启动后怎么检查固件、什么时候刷写，看 [pandad.py](./openpilot/selfdrive/pandad/pandad.py)。

## 声明

仅供研究使用，请勿在公共道路上使用。
