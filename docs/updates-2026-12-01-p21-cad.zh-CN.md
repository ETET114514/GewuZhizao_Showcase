# 2026-12-01 · P21 CAD 导入与显示

[English](updates-2026-12-01-p21-cad.md) | **中文**

[展示首页](../README.zh-CN.md) · [演示导览](demo.zh-CN.md) · [截图索引](../screenshots/README.zh-CN.md)

[源码 PR #7，已合并](https://github.com/ETET114514/GewuZhizaoNew/pull/7) · [源码合并提交 7bf6411aca8b58eb09acd11fdde41841f146b2ac](https://github.com/ETET114514/GewuZhizaoNew/commit/7bf6411aca8b58eb09acd11fdde41841f146b2ac) · [源码提交 `effe5b87f25d32b2b5d441c70920a33afc61d91f`](https://github.com/ETET114514/GewuZhizaoNew/commit/effe5b87f25d32b2b5d441c70920a33afc61d91f)

## 导入与建模

- 支持文本和二进制 DXF。配置本机 LibreDWG 后，可读取 DWG。多楼层图纸展开超限时可按顶层块缩小范围，也可在整图线框总览中框选局部。
- 用 CAD 两点和已知长度校准比例。可确认指定图层的矩形家具和支持的可编辑线性尺寸。修订图可复用导入设置，随后核对新候选。
- 墙体和门窗匹配增加近同心弧边、多段线门窗轴线与符号，以及弧线与门扇合在同一多段线中的平开门。创建项目之前需确认候选。

## 底图显示

可预览平面裁剪块、块属性、样条、引线和多线。线框与普通填充可选 CAD 原色，嵌套块实例可继承线属性。基本虚线可按多段线拐点生成，裁剪后保留相位。线性渐变读取保存的色标，变换和裁剪时保留原始颜色范围。

## 验收与边界

12 月 1 日发布复验通过 316 项 DXF Python、7 项 DWG 转换、1,173 项前端检查，以及 Edge 显示、裁剪和图块回归。开发阶段使用 Autodesk 多楼层和多视图样图验证按块导入及总览裁剪。自建 DWG 在转换器保留有效色标时可以预览渐变。偏移线性渐变按居中预览，遇到未支持的形状或缺失色标会提示。动态块求值、外部参照和更多真实图纸验证仍待完成。

[源码验收记录](https://github.com/ETET114514/GewuZhizaoNew/blob/effe5b87f25d32b2b5d441c70920a33afc61d91f/P21_LOCAL_ACCEPTANCE.md)

![390 像素布局的 CAD 显示开关及状态](../screenshots/p21-cad-display-mobile.png)

![自建样图的线性渐变及保留的中间孔洞](../screenshots/p21-cad-gradient-hole.png)
