# 展示材料与第三方素材说明

[English](NOTICE.md) | **中文**

## 2026-12-23 · 门窗识别与复核

Edge 截图只展示复核控件。门窗编号和图上估算宽度来自一次测试，公开展示未附底图和工程文件。

[操作示例、范围与验收](docs/updates-2026-12-23-openings.zh-CN.md)

## 2026-12-18 · 房间查漏与家具搬运净距

四张 Edge 截图使用合成户型和测试家具工程，商品名称与尺寸均为示例。本次公开更新未附识别评测所用的参考底图。

[操作示例、范围与验收](docs/updates-2026-12-18-rooms-and-fit.zh-CN.md)

## 2026-12-06 · P21 CAD 视口、尺寸与文字

公开截图来自 Edge 对合成 DXF 样图的验收。第三方 CAD 样图用于本地验证。[验收范围](docs/updates-2026-12-06-p21-cad.zh-CN.md)

## 2026-12-01 · P21 CAD 导入与显示

公开图片来自自建 DXF 验收样图，分别为 Edge 窄屏截图和实际生成的渐变预览。Autodesk 样图仅用于本机验证。 [验证范围](docs/updates-2026-12-01-p21-cad.zh-CN.md)

## 2026-11-28 · P21 DXF 建墙与导入记录复用

修订图映射、圆形房间和混合门窗墙体截图均取自本机 Edge 验收，使用自建 DXF 测试样件。[范围与验收](docs/updates-2026-11-28-p21-dxf.zh-CN.md)

## 2026-11-26 · P24 通用软件验收

曲面截图来自 Edge 测试生成的 STEP 样件。手部可达性图片由生成柜体样件验收图包中的步骤 SVG 渲染得到。 [源码及验收证据](docs/updates-2026-11-26-p24-closeout.zh-CN.md)

## 2026-11-20 · P24 板件与工具联合避碰

[源码合入提交 4e634dc](https://github.com/ETET114514/GewuZhizaoNew/commit/4e634dc8d72c61db9b72b6d270e211b1fae3828b) · [源码 PR #3，已合并](https://github.com/ETET114514/GewuZhizaoNew/pull/3) · [范围与验收](docs/updates-2026-11-20-p24.zh-CN.md)

截图为 Edge 验收中程序化柜体样例的已通过退出路径。

[截图来源](https://github.com/ETET114514/GewuZhizaoNew/blob/8bc8569d42d706ee2fd10a44722f3d4349c3e28f/wall-recognition/output/p24-joint-stage-turn/preview.png)

## 2026-11-18 · 墙体区间引用与厨房图纸/接触检查

[源码 9b48db1](https://github.com/ETET114514/GewuZhizaoNew/commit/9b48db190e64f437662d0ac37662332151c6fe97) · [范围与验收](docs/updates-2026-11-18-p12-p24.zh-CN.md)

本轮四张共用PNG均为合成验收工程的自行截图，按源码修订逐字节复制；Showcase不复制客户图纸、本机项目包、完整源码、模型或贴图。墙体截图实际显示弧墙水平截面，以可见内容而非原文件名命名；联合/爆炸图截图反映各自验收阶段。具体源路径和来源见双语截图索引，既有第三方说明保留。

P12和P24整项仍未完成。当前为有限参考图与几何检查；未知引用语义、任意墙体拓扑、完整施工节点、专业隐藏线、五金/连接强度、安装约束、拆装顺序/运动及厂家CNC继续保留。设备采用现有示意几何，材料重叠可能属于预期嵌入，需要人工核对。

开发验收：809项全量Node、57项相关Python、新15组Edge及原跨柜14组/单柜11组浏览器通过；24套正常/低吊柜工程经GEOS独立核验，实际ZIP/CSV/HTML/JSON和原生尺寸CAD下载经独立读回。2026-11-18发布准备另补验22项P12区间引用/单墙图Python并通过。计数交叠不累加，不声称本轮跑全量Python或重新跑全部历史浏览器。Showcase发布核对双语、链接与截图来源。

## 2026-11-16 · 连续截面、曲线节点与声明式引用迁移

[源码 00dd9d8](https://github.com/ETET114514/GewuZhizaoNew/commit/00dd9d883d67ce5c9be5de6e7b9fae626efedbc0) · [范围与验收](docs/updates-2026-11-16-p12-sections.zh-CN.md)

新增五张PNG均为独立合成验收工程的实际应用截图：p12-variable-wall-3d.png、p12-continuous-fillet.png、p12-variable-merge.png、p12-reference-bindings.png和p12-angle-elevation.png，中英页面共用。未复制客户图纸、本机项目包、完整源码、模型或纹理。既有第三方许可不变。

P12原清单整项仍未完成。截面有2～64个控制点，厚度50～600mm、高度100～20000mm；所有墙高可共同继承全局，不与明确高度节点混填。节点选择3～12个墙端，每端移动0～1000mm：可保留原支撑，明确调整直墙支撑，或重构支撑圆并保持远端位置/切向及曲率方向；无有限解或引用语义不支持时整笔拒绝。JSON Pointer规则支持fraction、station、host及一对多改绑，未声明的业务/程序语义继续保护。标高选项校核测线端点，不在该高度重新推断房间分区/面积。圆弧使用既有有界采样，碰撞仍为保守包络，墙面量保留按轴线的参考面积口径。任意曲面/拓扑过渡实体、未定义引用语义、完整立剖面/施工节点及报告外无限制推断/全局最优保证继续保留。

2026-11-16源码验收：全部183个模块的**1363项全量Python、760项全量Node、78项最终相关Python和14组新Edge浏览器流程**通过。六套既有浏览器流程重新通过：饰面、closeout、engineering、整房/节点、原斜弧墙及P27图纸导出。最终相关复验亦确认最后补充的重标定/近似投影绑定分支。覆盖独立网格体积/螺线长度、真实三维、洞口、拆分守恒、继承、过渡跟随、支撑圆重构、重叠选源、外部绑定、撤销重做、保存重开及390px。独立读回下载的DXF/PDF确认5317mm斜向和3760mm标高带净距。计数重叠，不累加。Showcase发布仅核对双语、站内链接和截图来源，不重复运行应用测试。

## 2026-11-16 · P12 整房完成面、活关联净距与多直墙节点

[源码 65ad14a](https://github.com/ETET114514/GewuZhizaoNew/commit/65ad14a203f1e00fc7e36aebf07fda4530b349a2) · [范围与验收](docs/updates-2026-11-16-p12-room.zh-CN.md)

本批三张PNG为独立合成验收工程的实际应用截图：p12-room-finishes.png、p12-room-finishes-narrow.png和p12-wall-junction.png，中英页面共用。未复制客户图纸、本机项目包、完整源码、模型或纹理。既有第三方许可保持不变。

原P12整项仍未完成。圆弧完成面采用最大0.5mm弦高采样，周长为采样多边形边长，与已有单墙解析沿程报表分开。整房结果是平面毛轮廓，不扣门窗或标高带。P27保存房间身份、相对测线位置与区间意图；房间归属不明确或区间数量变化时待校核。节点整理保持原直线支撑，每端点可移动0～1000mm，至少保留100mm墙长；不支持的引用、门窗截断和新增共线重叠拒绝整笔操作。含圆弧/须移动支撑线的节点、连续变厚/变高、未知引用重构、任意拓扑、完整立剖面/施工节点及报告外无限制推断/全局最优保证继续保留。

2026-11-16源码验收：四个独立进程覆盖全部181个模块，**1349项全量Python**通过；另有**753项全量Node、66项最终相关Python、12组新Edge流程及24组既有P12浏览器回归**通过。最终相关/浏览器亦确认最后的源快照防过期分支。覆盖实际保存重开、改墙后房间身份迁移与净距重算、撤销重做、旧快照拒绝及390px。独立读回下载的DXF/PDF确认更新后的3720mm净距，PNG为1754×1240。计数重叠，不累加。Showcase发布仅核对双语、站内链接和截图来源，不重复运行应用测试。

## 2026-11-16 · P12墙体工程与斜弧饰面测量

[源码 9189120](https://github.com/ETET114514/GewuZhizaoNew/commit/918912079639253fb9ad7cfcb07d010239d822ed) · [范围与证据](docs/updates-2026-11-16-p12.zh-CN.md)

新增四张PNG均为隔离合成验收工程的真实应用截图：p12-routes.png、p12-sections.png、p12-path-finishes.png和p12-path-report.png，中英共用。未复制客户图纸、项目归档、模型、贴图或完整源码；原第三方许可证保持。截图索引记录来源路径与对应源码修订。

完整P12仍未完成。完整枚举仅在结束后认证当前有限报告（最多100候选、确认20处、补后500段墙），不保证报告外建筑语义或无限规模全局最优。投影须明确支撑线/圆弧且容差≤10px，未知引用/不支持冲突整笔拒绝。圆角须有可用有限解析解，异厚保留明确阶差。斜弧饰面是施工计量规则，不新增饰面实体，也未生成整房非正交完成面、厚度阶差连接边、多墙节点重构、连续变截面或P27关联施工图。

2026-11-16源码发布前最终复验：**1342项全量Python、744项全量Node通过**。实际Edge通过5组新增饰面、原9组closeout和10组engineering验收，无意外页面/HTTP错误；包含独立圆弧公式、实际CSV/JSON读回、预览/取消/历史、墙板逐块数据/体积、门扇姿态、保存重开和390px布局，Python另覆盖恢复/ZIP。8项新增Python专项已计入全量数。历史各轮覆盖重叠，不累计。Showcase发布检查双语文档、相对链接和截图来源，不重复应用测试。

[截图来源](screenshots/README.zh-CN.md)

## 2026-11-14 · 空间工具、整柜视图与采购续作

[源码 2c0bbbb](https://github.com/ETET114514/GewuZhizaoNew/commit/2c0bbbb7c9481c78dec968c07d40b92ef56eb7da) · [范围与验证](docs/updates-2026-11-14.zh-CN.md)

本轮新增6张PNG，均为隔离合成验收工程的实际截图，两种语言共用。未向展示仓库复制客户图纸、项目归档、采购交付包、上游截图、模型、贴图或完整源码。源码研究注明了chencheng666与ZWD11的MIT house-plan-designer项目，既有第三方运行资源许可不变。

功能区保持物理房间与铺装工程量，色层仅作示意；尺寸建议不改几何。PDF仅提取独立直线/多边形边界，HouseSpec只导入选定单层的支持结构并逐项列未转换内容。P24整组厨房/装配/工艺图，以及P28真实库存、任意制造和身份/ERP/支付/签章/CNC等完整外部目标仍待，不据此宣称通用识别精度。

验证：本开发批次744项全量Node、58项相关Python、22组新浏览器及原P31/DXF轴线/墙体复核回归通过；发布前另复跑27项P24/P28相关Python，通过。计数重叠，不声称全量Python或已完整重跑此前柜体/采购浏览器验收。Showcase发布检查双语文档、链接和截图来源。

## 2026-11-13 · P28制造参考交付与本机采购收退货

源码 [7714f04](https://github.com/ETET114514/GewuZhizaoNew/commit/7714f0486a557d35aa069b249a37d29947030ed6) · [P28制造参考交付与本机采购收退货](docs/updates-2026-11-13-p28.zh-CN.md)

本轮仅新增三张自行生成的合成验收截图：p28-custom-board.png, p28-stock-planning.png, p28-procurement.png。来源与说明见[截图索引](screenshots/README.zh-CN.md)。未复制完整源码、客户项目、合同/采购交付包、模型或贴图；既有第三方素材许可不变。制造参考和本机采购的验证范围见上方更新记录。

## 2026-11-10 · 资料交付、原生CAD尺寸与地理日光

源码 [0de6906](https://github.com/ETET114514/GewuZhizaoNew/commit/0de69064f7a98e5cab7dd4db0e9707ab3a6ce458) · 范围与验证: [资料交付、原生CAD尺寸与地理日光](docs/updates-2026-11-10-delivery-sun.zh-CN.md)

本批交付四类重算清单（房间面积、家具尺寸/房间归属、门窗洞口及柱梁构件）、搜索/待校核筛选、筛选CSV及离线HTML/JSON，并与图纸组成同快照ZIP。图纸集新增可选项目封面/目录，直线DXF尺寸可选原生DIMENSION、单位数值占位符及图形块。地理日光按经纬度、当地日期时间、明确UTC时差和图上北向计算，支持24整点、CSV/JSON及预览/应用/取消/历史，地平线下关闭直射。

新增四张PNG为隔离合成工程的实际验收截图，两种语言共用。源码路径：wall-recognition/output/project-schedules/desktop.png、p27-drawing-cover/render-1.png、native-dimensions/desktop.png及solar-position/desktop.png。没有复制客户图纸、完整源码、项目/交换包、贴图或模型素材，原有许可保持。太阳位置公式来源：https://gml.noaa.gov/grad/solcalc/solareqns.PDF 。

当前仍为参考交付：导出CAD尺寸不与墙体约束关联，弧长/端点不等的净长口径保留静态；清单不是制造采购BOM或正式签审。NOAA分数年公式计算近似几何方向，不含折射/天气/时区检索或规范日照时数/照度分析；环境光/HDRI/室内灯另行控制。不据此宣布云协作或DWG等完整目标完成。

源码阶段最终证据：**692项全量Node、75项相关Python**，以及实际Edge流程、390px与原生DXF/ZIP校验及共同修订/太阳位置CSV和JSON独立读回。更早各阶段数字有重叠，不相加；未跑全量Python。Showcase发布只检查文档、相对链接、双语导航与素材来源，不重新运行应用测试集。

## 2026-11-07 · 本机渲染与模型/平面交付

源码 [f913696](https://github.com/ETET114514/GewuZhizaoNew/commit/f913696701fd4c8e94aaea153ea14f6d65bb86b1). [素材与验证](docs/updates-2026-11-07-render-exchange.zh-CN.md)

新增三张PNG仅来自独立合成验收工程；两种语言共用。来源为New中的`output/p20-model-export/plan-paper-{desktop,mobile}.png`及`output/render-studio/full-render.png`。不携带用户户型、源码、模型/贴图/HDR或工程/导出包，不改变既有素材许可。

## 2026-10-31 · P26与P13整项收尾

源码 [77736ba](https://github.com/ETET114514/GewuZhizaoNew/commit/77736bac6b0e83db23a9c269ad21c66d09f9c1d9); [范围与证据](docs/updates-2026-10-31-closeout.zh-CN.md). 本轮新增五张PNG为程序生成空房间中的真实验收画面，包含P13厚度/标高与P26成片/只读分享。仅复制概要和截图；测试音调、MP4、项目ZIP、全景包和源码仍仅在New中。

## 2026-10-31 · 全景验收素材

源码 [b9ee167](https://github.com/ETET114514/GewuZhizaoNew/commit/b9ee167b494268e74a54c2e242c904004dbced65); [范围与证据](docs/updates-2026-10-31-panorama.zh-CN.md). 新增四张PNG来自本机生成的空房间验收场景；两种语言共用图片。仅复制截图与概要，没有用户图纸、源码、全景/工程包、贴图或模型素材。

## 2026-10-30 · 设计功能材料

源码[0f28b3e](https://github.com/ETET114514/GewuZhizaoNew/commit/0f28b3e043333f733bcf8c89ca6fc11f0b6eb1cf)；[范围与验证](docs/updates-2026-10-30-design.zh-CN.md)。新增P15/P26/P27/P28图片均为隔离验收场景的实际运行截图，两种语言共用PNG并分别翻译说明。不镜像源码、用户工程、CAD文件、模型/贴图或录像包；源码侧测试录像单独记录，合成场景不证明独立真实识别精度。

## 2026-10-30 本轮材料

对应New [d9338b5](https://github.com/ETET114514/GewuZhizaoNew/commit/d9338b5dd8194e8acb36768fa068e6626959531e)。[范围与验证](docs/updates-2026-10-30.zh-CN.md)。P21 CAD/双线/门窗/住宅骨架、P31 OCR、P17 glTF及P30路线图片为隔离验收场景的实际运行截图；中英文共用图片并分别翻译说明。仅发布PNG和概要，不复制源代码、CAD/工程包、模型/贴图或标注数据。合成场景不能作为真实泛化精度证明。

## 2026-10-28 新增材料

新增 P30/P29/P31 图片均为实际隔离验收场景，两种语言共用。仅发布截图及文档，不携带项目 ZIP、方案 JSON、模型或贴图原文件；对应源码检查点 01e2db7。

本仓库用于展示格物智造（GewuZhizao）的项目功能与开发成果，发布文档和运行截图。源代码保持私有；本仓库未授予私有源码的访问或使用权限。

## 截图说明

截图来自项目真实界面或三维渲染，包含已有户型示例及专用功能演示场景。展示材料不包含源码、模型权重、原始户型项目包、原始材质贴图或原始 GLB 文件。

部分截图拍摄于不同开发阶段，界面文案与样式可能随迭代变化。功能状态以本仓库功能清单的更新日期为准。

## 第三方内容

三维预览使用 [Three.js](https://github.com/mrdoob/three.js)，其软件采用 MIT 许可；本仓库未分发该软件。

真实家具模型预览中出现的 Sofa 03、Gothic Bed 01、Dining Table、Dining Chair 02 和 Gothic Cabinet 01 来自 [Poly Haven](https://polyhaven.com/)，原始素材采用 [CC0 许可](https://polyhaven.com/license)。这些素材不作为项目原创建模成果声明。

材质库包含外部 CC0 素材、项目制作的图案和物理材质预设。材质总览用于说明已接入的选择与预览能力，不声明所有素材均为原创。

P35 在源码仓库增加六款项目原创 CC0 灯具 GLB 示例，与上述五款外部家具素材分开。Showcase 发布其应用截图，不分发原始 GLB。原创示例和验收专用品牌字段不代表真实品牌关联；尚未连接外部厂商在线目录。用户/提供方填写的品牌资料不替代模型原始来源和许可。

原始第三方素材与其他内容的权利归各自权利人所有。此处的私有源码声明不改变第三方素材原有许可。

[返回项目首页](README.zh-CN.md)
