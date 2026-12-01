# 👋 林先语 · Dawnivers

WebGIS 开发 ｜ 地理信息科学（211 / 双一流）大三在读 · 2028 届 ｜ 武汉

把「空间数据 → 服务 → 地图」整条链路自己走一遍的人。

🔗 **作品站** [dawnivers.top](https://dawnivers.top)　·　**在线演示** [project4.dawnivers.top](https://project4.dawnivers.top)　·　📮 1651146928@qq.com

---

## 核心优势

- **空间数据全链路**：独立走完「采集 → 坐标纠偏 → PostGIS 建库 → 瓦片服务 → 地图渲染」，并已部署上线，演示地址可直接打开验证。
- **矢量瓦片与性能**：三类图层由 WMS 改造为 MVT，z12 同范围传输 **441 KB → 43 KB**、耗时 99 → 50 ms；点选/悬停改本地命中后交互 **0 次 `GetFeatureInfo`**；SQL 侧按 zoom 抽稀，把单张 **2.02 MB** 的格网瓦片降到 0 B。
- **空间 SQL 与后端**：Spring Boot + MyBatis + PostGIS；3857 生成列 + GiST 索引、`ST_AsMVT` 函数化、pgRouting 等时圈 3.2 s；能定位「`WHERE` 里 `ST_Transform` 令索引失效」这类隐性瓶颈（读页 1,225 → 4,019）。
- **三维与交付**：Cesium 线网级重建、3D Tiles 分层分户与分片 LOD；Docker Compose + Nginx 独立部署上线。

---

## 项目

### 1. 武汉公共服务设施可达性分析平台 · 全栈（独立完成）

`Vue3` `OpenLayers` `Spring Boot` `PostgreSQL / PostGIS` `pgRouting` `Docker`

- 独立开发并上线 [project4.dawnivers.top](https://project4.dawnivers.top)：高德 POI 采集、GCJ02→WGS84 纠偏入库、瓦片服务、前端可视化与 Docker 部署全部自建。
- 三类图层（点 **16,016** / 500 m 格网 **39,820** / 步行路网 **241,611**）由 GeoServer WMS 改造为 PostGIS `ST_AsMVT` 矢量瓦片：**z12 同范围 441 KB → 43 KB**、耗时 99 → 50 ms，缩放只补新层级瓦片。
- 点选与悬停改为读本地 `RenderFeature` 属性，**0 次 `GetFeatureInfo`**；配 Caffeine（按字节称重）+ Service Worker + `immutable` + URL 版本位共四层缓存，发版后两端 `md5` 校验瓦片字节一致。
- SQL 侧按 zoom 抽稀（z<11 每格留一点、z<8 直接空瓦片），把单张 **2.02 MB / 2.16 s** 的格网瓦片降到 0 B。
- 按 **800 m / 10 分钟步行生活圈**口径用 pgRouting 计算真实路网等时圈（**3.2 s**），与直线距离口径做可达面积对比。
- 📄 开发手册：《矢量瓦片与性能优化》《服务器配置与部署》（[dawnivers.top](https://dawnivers.top) 在线阅读）

### 2. 上海智慧地铁三维可视化平台 · 前端 / 数据与接口

`Vue3` `Cesium` `Express` `PostgreSQL` `3D Tiles`

- Cesium 三维重建上海地铁 **1–18 号线**全线网，含线路轨迹、建设历程、重点保护区、站点状态四类可视化。
- 负责地理数据筛选入库、后端接口搭建与前端渲染，覆盖线网管理、实时列车、路径规划等业务模块。
- 针对学生服务器带宽有限导致的加载慢，用 3D Tiles 分片 LOD 与 `requestRenderMode` 压缩首屏与常驻开销。

### 3. 小区分层分户业主管理系统 · 前端

`Vue3` `Cesium` `3D Tiles`

- 楼栋按「栋 → 户」几何分层并单体化，点选单户联动业主信息的录入与回显，打通三维构件与业务数据。
- 地形与影像底图自制并切为离线瓦片，可在完全无网环境下演示。

### 4. 个人作品站 · 独立开发

- [dawnivers.top](https://dawnivers.top)：把 **6 份共 110 MB** 的开发手册（Word）转为按段加载的在线阅读，首屏文字 **76–202 ms**（52 MB 文档同量级），图片懒加载 + 内容哈希缓存。

---

## 专业技能

| 分类 | 技能 |
|---|---|
| 地图三维 | OpenLayers、Cesium、Three.js、Mapbox GL、GeoServer（OGC 服务发布） |
| 前端 | Vue3 / Pinia、Vite、原生三件套、TypeScript（在读） |
| 后端数据 | Spring Boot、MyBatis、Node/Express、PostgreSQL / PostGIS、pgRouting、GDAL / GeoPandas |
| 工程化 | Docker Compose、Nginx、Git、Linux 部署运维、AI Agent（MCP 接 QGIS 做数据清洗） |

---

## 教育与荣誉

- **延边大学**（211 / 双一流）· 地理信息科学 · 本科 · 2024.09 – 2028.06
- 全国测绘技能大赛 · 程序设计组 · **省级一等奖**

---

## 现在在做什么

- 读 3D Tiles 规范、用官方工具链做开源重切（OSGB / LAS → 3D Tiles），以及配准纠偏与 Cesium 运行时性能
- 每周留一个**别人能验证**的产出：一张对比表、一段 diff、一个能跑的 tileset

---

📮 求职方向：**WebGIS 开发实习**（武汉 / 杭州 / 深圳 · 每周可 4 天，连续 3 个月以上）