# UNKNOWN 目黑 · iPhone 360° 真景 VR 全景图投放目录

把标准 2:1 球形全景原图放进 raw/，按下方房号 ID 或编号命名，如 zone_reception.jpg 或 L01.jpg。
在项目根目录运行 python scripts/process_vr_panos.py 检查全批，再加 --apply 输出网页 WebP 和 JPG。
如需指定房号，使用 --map 跟一个 JSON 文件路径，内容示例 {"IMG_001.jpg":"zone_reception"}。
非 2:1、重复或无法识别时不写入。归档原件、体积记录和被替换的旧成品在 docs/vr-panos-raw/ 时间目录里。
不要在 raw 内有文件时构建或对外开预览，Vite 会复制 public 内容，gitignore 不控制打包。

只把成品放在本层。启动本地预览后用 /?v=vr&mode=vr 直进，/?v=vr 默认显示雕塑。
照片放好后重新构建。未校准照片可以拖动查看，通过房间目录切换，不会用模型中心冒充门洞。
在 src/data/vrTourData.ts 中为每张图填写 panoYawOffsetDeg 和 panoWaypoints。按原图像素 x、y 测量。
入场中心与门口都用 yaw = 360 × (x / 宽度 - 0.5)，负数可加 360。pitch = 90 - 180 × y / 高度。
光圈中心取门槛前地面，targetId 必须在当前房间 neighbors 中。不要把镜面反射当作入口。

核心舞房（建议先拍这几个）：
- room_dance1.jpg    -> S01 舞房一 · 黑匣子主厅（113㎡）
- room_dance3.jpg    -> S02 舞房三 · 镭射大厅（78㎡）
- west_class3.jpg    -> S03 教室 3 · 灰墙大厅
- west_wood.jpg      -> S04 木地板主厅 · 橙光镜墙
- west_white.jpg     -> S05 白色小厅 · 发光镜墙
- west_large.jpg     -> S06 右侧独立大教室
- room_dance2.jpg    -> S07 舞房二 · 暗黑小厅（12㎡）
- room_dance4.jpg    -> S08 舞房四 · 极简白厅（14㎡）
- west_private3.jpg  -> S09 私教教室 3 · 少儿专厅

打卡与公区：
- zone_reception.jpg -> L01 前台接待大厅
- zone_corridor.jpg  -> L02 月球肌理 · 地球灯长廊
- west_foyer.jpg     -> L03 橙色标志分厅 · B 点
- west_waiting.jpg   -> L04 候坐与奖杯展示区
- zone_clothing.jpg  -> L05 服装与周边展区
- zone_lounge.jpg    -> L06 北侧休息与洽谈区
