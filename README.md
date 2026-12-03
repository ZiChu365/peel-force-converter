# 胶带剥离力单位换算 / Peel Force Unit Converter

在线工具：**https://zichu365.github.io/peel-force-converter/**

用于胶带、保护膜等压敏胶制品的剥离力（剥离强度）单位换算。

## 功能

- 力单位（N、kN、cN、mN、kgf、gf、g、lbf、ozf）与长度单位（m、dm、cm、mm、in、10mm、20mm、25mm）自由组合
- 输入任意数值，实时输出目标单位；中间 ⇄ 可整体互换两侧数值与单位
- 常见组合等效值一览，点击任意格即可设为输出单位
- 默认输出 gf/25mm，可自行更改并保存到本机
- 深色 / 浅色双主题，支持手机端
- 一键复制「数值 单位 = 结果 单位」

## 换算基准

1 kgf = 9.80665 N，1 in = 25.4 mm，1 ozf = 1/16 lbf；所有单位先折算为 N/m 再互转。

## 部署

单文件静态页面，直接由 GitHub Pages 托管，源文件为 `index.html`。
