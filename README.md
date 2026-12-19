# 蒙迪欧运动版车型文件

这边放的是 2025 款蒙迪欧运动版的车型参数，还有读车速、读盲区和 Panda 做安全检查用的代码。

- **横向（看车道、打方向）**：横向辅助启用后，由 openpilot 看车道、控制方向盘。
- **纵向（跟车、加速、刹车）**：巡航时仍由原车 ACC 负责。

要装到设备上，直接去[蒙迪欧安装分支](https://github.com/pangjiazuo/sunnypilot/tree/mondeo-sport-cn-2025#readme)。那边会用到这里的文件，不用再单独装一遍。

## 蒙迪欧用到了哪些文件？

| 想看什么 | 去哪里找 |
| --- | --- |
| 车型参数 | [values.py](./opendbc/car/ford/values.py) 里搜 `FORD_MONDEO_SPORT_CN_2025`，能看到轴距、质量和转向比。[override.toml](./opendbc/car/torque_data/override.toml) 里是横向参数的参考值。 |
| 怎么认出这台车 | [fingerprints.py](./opendbc/car/ford/fingerprints.py) 列了用来匹配车型的固件版本；[interface.py](./opendbc/car/ford/interface.py) 检查实车报文，选对应的 Panda 安全配置。 |
| 车速、挡位和盲区 | [carstate.py](./opendbc/car/ford/carstate.py) 负责读车辆状态。报文里每一位代表什么，沿用福特的 [DBC 文件](./opendbc/dbc/ford_lincoln_base_pt.dbc)。 |
| 方向控制和安全检查 | 方向控制沿用福特的 [carcontroller.py](./opendbc/car/ford/carcontroller.py)。蒙迪欧车速报文的计数规则在 [ford.h](./opendbc/safety/modes/ford.h) 里，Panda 用它校验收到的数据。 |
| 设置里的车型名字 | [car_list.json](./opendbc/sunnypilot/car/car_list.json) 里能找到 `Ford Mondeo Sport 2025`；[platform_list.py](./opendbc/sunnypilot/car/platform_list.py) 负责生成这份列表。 |

## 适配其他车型参考

如果想适配其他车型，可参考[这份ai适配文档](./vehicle-porting-guide.md)。

## 声明

仅供研究使用，请勿在公共道路上使用。
