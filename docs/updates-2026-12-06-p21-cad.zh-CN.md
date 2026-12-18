# 2026-12-06 · P21 CAD 视口、尺寸与文字

[English](updates-2026-12-06-p21-cad.md) | **中文**

[展示首页](../README.zh-CN.md) · [演示导览](demo.zh-CN.md) · [截图索引](../screenshots/README.zh-CN.md)

[源码 PR #8，已合并](https://github.com/ETET114514/GewuZhizaoNew/pull/8) · [合并提交 `11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073`](https://github.com/ETET114514/GewuZhizaoNew/commit/11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073) · [源码分支提交 `817523b0c16dfdea0f76f883efedaf8c69283cf2`](https://github.com/ETET114514/GewuZhizaoNew/commit/817523b0c16dfdea0f76f883efedaf8c69283cf2)

## 图纸范围与图层

可套用 CAD 命名视图或布局视口，再在轮廓内继续框选。支持直边多边形、圆、椭圆及符合条件的带弧多段线和平面闭合样条。底图与受支持的建墙候选共用裁剪范围，可叠加视口图层设置、模型空间图层状态、外部 LAS 或已保存的图层筛选。

## 图块、文字与尺寸

- 读取动态块实例已保存的平面图形，可按原始名或匿名变体搜索。原图回放可恢复所选变体。图纸修订或 DWG 转换结果变化后，原记录中的匿名块需重新选择。
- 平面多行文字和嵌入式多行属性按参照宽度折行。导入记录保留原文字及折行后的行数。
- 可提取受支持的半径、直径、角度、弧长和坐标标注，并以原生 DXF 类型导出。底图支持补绘符合条件的缺失标注图形、可选 SHX 符号及改进后的填充。

## 验收与边界

12 月 6 日开发回归中，Python 1,699 项通过、2 项跳过，前端 1,190 项通过。Edge 通过 18 项文字、33 项显示及 57 项裁剪检查。动态块另通过 22 项 DXF 和 21 项 DWG 检查。真实 DWG 的三处备注分别折为 2、2、3 行，回放及保存重开后的底图指纹一致。

DWG 依赖配置好的本机转换器。文字排版采用系统字体近似。动态参数求值与外部参照仍属后续范围。

[源码验收记录](https://github.com/ETET114514/GewuZhizaoNew/blob/817523b0c16dfdea0f76f883efedaf8c69283cf2/P21_LOCAL_ACCEPTANCE.md)

![390 像素下的多行文字折行与房间命名选择](../screenshots/p21-cad-mtext-wrap.png)

![390 像素下按原始名称搜索动态块变体](../screenshots/p21-cad-dynamic-variants.png)

![390 像素下按圆形布局视口裁剪的图纸](../screenshots/p21-cad-curved-viewport.png)
