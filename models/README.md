# Aholo3D (Lux3D) 3D 模型替换说明

将 Aholo3D / Lux3D 生成并拆件导出的 `.glb` 模型放入 `public/models/iphone8/` 目录，然后在 `src/models/modelManifest.js` 中填写对应路径即可自动替换：

- `chassis.glb` — 手机中框与内部结构
- `backCover.glb` — 手机后盖（含无线充电线圈）
- `logicBoard.glb` — A11 主板
- `batteryOld.glb` — 鼓包旧电池
- `batteryNew.glb` — 全新电池
- `screenCracked.glb` — 碎屏总成
- `screenNew.glb` — 全新屏幕总成
- `screwdriver.glb` / `brush.glb` / `pryTool.glb` — 维修工具
