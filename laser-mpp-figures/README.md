# 激光最大功率点四幅重绘图

根据两张实验数据表重绘，包含四幅 SVG 矢量图、600 dpi PNG 高清图片及原始数据。

## 下载

- [四幅 SVG 矢量图打包下载](four_SVG_figures.zip?raw=true)
- [全部图片与数据打包下载](all_figures_and_data.zip?raw=true)

| 图 | SVG 矢量图 | 高清 PNG |
|---|---|---|
| 连续激光：最大输出功率与转换效率 | [SVG](01_continuous_output_efficiency.svg?raw=true) | [PNG](01_continuous_output_efficiency.png?raw=true) |
| 连续激光：最大功率点电压与电流 | [SVG](02_continuous_voltage_current.svg?raw=true) | [PNG](02_continuous_voltage_current.png?raw=true) |
| 脉冲激光：最大输出功率与转换效率 | [SVG](03_pulsed_output_efficiency.svg?raw=true) | [PNG](03_pulsed_output_efficiency.png?raw=true) |
| 脉冲激光：最大功率点电压与电流 | [SVG](04_pulsed_voltage_current.svg?raw=true) | [PNG](04_pulsed_voltage_current.png?raw=true) |

## 图片规格

- SVG 中的曲线、标记和文字均为矢量对象，没有嵌入位图；文字已转曲以保持字体外观。
- PNG 为 6000 × 4440 像素、600 dpi、白底。
- 保留双纵轴、蓝色圆点、红色方点、实线连接和浅灰虚线网格。
- 使用 Matplotlib 绘制，字体为 Liberation Serif。

## 数据说明

- 连续图以连续激光输出功率为横轴；脉冲图以平均功率为横轴。
- 脉冲图脚注列出表中的脉冲功率 3.5、5.7、10.0、12.0、14.2、18.2 W。
- 电压、电流、功率和效率均直接采用所给表值，未重新计算功率或效率。
- 第三幅图效率轴整理为 38–50%，步长 2%。
- [连续激光数据](data_continuous.csv)、[脉冲激光数据](data_pulsed.csv)、[绘图配置与数据](data_and_plot_settings.json)。

## 预览

### 连续激光输出功率与效率

![连续激光输出功率与效率](01_continuous_output_efficiency.svg)

### 连续激光最大功率点电压与电流

![连续激光最大功率点电压与电流](02_continuous_voltage_current.svg)

### 脉冲激光输出功率与效率

![脉冲激光输出功率与效率](03_pulsed_output_efficiency.svg)

### 脉冲激光最大功率点电压与电流

![脉冲激光最大功率点电压与电流](04_pulsed_voltage_current.svg)
