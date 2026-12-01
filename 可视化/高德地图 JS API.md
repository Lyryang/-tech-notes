底图（瓦片）：服务端预渲染的切片，按 `z/x/y` 请求。缩放级别（zoom）越大，瓦片越多越细。

覆盖物/图层：你自己叠加在底图上的矢量数据（点、线、面）。

视口（View）：由 `center + zoom + rotation + pitch` 决定你"看到哪里"。几乎所有地图操作都是在改视口或改叠加数据。



WGS-84：GPS 原始坐标，国际通用。

GCJ-02（火星坐标）：国内合规坐标，高德使用它



学习顺序

```
1. 初始化地图（center/zoom/viewMode）→ 2. 坐标与单位 → 3. Marker/InfoWindow/事件 → 4. Polyline/Polygon + GeoJSON → 5. 搜索/地理编码/路径规划 → 6. 大数据量（聚合/MassMarks/Loca）→ 7. 结合 Turf.js 做空间分析。
```







### 初始化地图

安装

```
pnpm add @amap/amap-jsapi-loader
```

在 `.env` 中配置Key 与安全密钥（不要提交到 git）：

```
VITE_AMAP_KEY='afe29c92d6f63b4452d5a74a73d700e7'
VITE_AMAP_SECURITY_CODE='545d60cd43d478ee86bfa9d3352353ed'
```

步骤

1. 准备容器：地图容器必须有宽高，高度为 0 时地图不显示。
2. 设置安全密钥：`window._AMapSecurityConfig` 必须在加载 API 之前设置。
3. 加载 API：`AMapLoader.load({ key, version: "2.0", plugins: [] })` 返回 `AMap`，`plugins` 按需加载。
4. 创建地图：`new AMap.Map("container", options)`。



最小示例

```ts
import AMapLoader from "@amap/amap-jsapi-loader";

(window as any)._AMapSecurityConfig = {
  securityJsCode: import.meta.env.VITE_AMAP_SECURITY_CODE,
};

AMapLoader.load({
  key: import.meta.env.VITE_AMAP_KEY,
  version: "2.0",
}).then((AMap) => {
  const map = new AMap.Map("container", {
    viewMode: "3D",
    zoom: 12,
    center: [116.397428, 39.90923],
    pitch: 40,
    rotation: 0,
  });
});
```

| 参数 | 含义 |
|---|---|
| `viewMode` | `"2D"` 或 `"3D"`；只有 `"3D"` 支持 `pitch` / `rotation` |
| `zoom` | 缩放级别，越大越细；城市级约 10~12，街道级约 16+ |
| `center` | `[经度, 纬度]`，经度在前，GCJ-02 坐标 |
| `pitch` | 俯仰角，仅 3D 有效 |
| `rotation` | 旋转角度 |

- 读取视口：`map.getCenter()`、`map.getZoom()`
- 修改视口：`map.setZoomAndCenter(zoom, center)`
- 事件：`map.on("moveend", fn)`

```
features
default ['bg','point','road','building']
设置地图上显示的元素种类, 支持 'bg' （地图背景）、 'point' （POI点）、 'road' （道路）、 'building' （建筑物）

mapStyle
设置地图的显示样式，目前支持两种地图样式：

第一种：自定义地图样式，如:
amap://styles/d6bf8c1d69cea9f5c696185ad4ac4c86.
可前往地图自定义平台定制自己的个性地图样式；

第二种：官方样式模版，如：
amap://styles/normal
amap://styles/grey
amap://styles/whitesmoke
amap://styles/dark
amap://styles/light
amap://styles/graffiti.
其他模版样式及自定义地图的使用说明见开发指南。
```





### 坐标与单位

坐标系

| 坐标系 | 使用方 |
|---|---|
| WGS-84 | GPS 原始数据、国际通用、标准 GeoJSON |
| GCJ-02 | 高德、腾讯、谷歌中国 |

- 境外不做偏移，GCJ-02 等同于 WGS-84。



坐标类型

```ts
const p1 = new AMap.LngLat(116.397428, 39.90923); // 对象
const p2: [number, number] = [116.397428, 39.90923]; // 数组，大多数 API 都接受

p1.getLng(); p1.getLat();
p1.distance(p2); // 两点距离，单位：米
p1.offset(100, 50); // 向东 100 米、向北 50 米后的新点
```

- `AMap.Pixel(x, y)`：屏幕像素坐标，原点在容器左上角，常用于 `offset`。
- `AMap.Bounds(sw, ne)`：西南角与东北角围成的矩形，`map.getBounds()` 返回它。





### Marker（点标记）

```ts
const marker = new AMap.Marker({
  position: [116.397428, 39.90923],
  title: "天安门",
  offset: new AMap.Pixel(-13, -30),
  draggable: true,
});
map.add(marker);      // 添加（可传数组批量添加）
map.remove(marker);   // 移除
```

| 参数 / 方法 | 含义 |
|---|---|
| `position` | 标记位置 `[lng, lat]` |
| `title` | 鼠标悬停提示 |
| `draggable` | 是否可拖拽 |

<img src="./assets/image-20261110163438468.png" alt="image-20261110163438468" style="zoom:67%;" />

`getPosition()` / `setPosition()`  读写位置





#### 自定义

用于更复杂内容的marker展示，可以自定义dom节点的html片段

```js
const content = `<div class="custom-content-marker">
<img src="//a.amap.com/jsapi_demos/static/demo-center/icons/dir-via-marker.png">
</div>`;
const marker = new AMap.Marker({
  content: content, //自定义点标记覆盖物内容
  position: [116.397428, 39.90923], //基点位置
  offset: new AMap.Pixel(-13, -30), //相对于基点的偏移位置
});
map.add(marker);
```





#### 锚点

1. anchor调整标记的基准点；
2. offset调整标记点的偏移量。



通过 `anchor` 可以方便的设置锚点方位。

参考下图，红点位置为标记点的实际位置。

<img src="./assets/image-20261110164239991.png" alt="image-20261110164239991" style="zoom: 80%;" />



通过设置 `offset` 来调整偏移量。

```js
const marker = new AMap.Marker({
  icon: "//a.amap.com/jsapi_demos/static/demo-center/marker/marker-bottom-left.png", //自定义点标记
  position: [116.418481, 39.90833], //基点位置
  offset: new AMap.Pixel(0, 0), //设置点标记偏移量，默认值为 [0,0]
});
map.add(marker);
```

当偏移量为（0，0）或缺省时，默认以左上角为基准点（若设置了`anchor`，就以`anchor`设置的基准点为准）

具体偏移规则如下：

![偏移规则](./assets/偏移规则.png)









### InfoWindow（信息窗体）

```ts
const infoWindow = new AMap.InfoWindow({
  // 支持 HTML 字符串或 DOM 节点
  content: "<div><b>高德软件有限公司</b><br/>电话 : 010-84107000   邮编 : 100102<br/>地址 : 北京市望京阜通东大街方恒国际中心A座16层</div>", 
  offset: new AMap.Pixel(0, -30), // 避免遮住 Marker 图标
});


infoWindow.open(map, position);   // 在指定位置打开
infoWindow.setContent("新内容");   // 复用同一实例，只换内容
infoWindow.close();               // 或 map.clearInfoWindow()
```

<img src="./assets/image-20261110165329704.png" alt="image-20261110165329704" style="zoom:80%;" />





### 事件

```ts
marker.on("click", handler);   // 绑定
marker.off("click", handler);  // 解绑（要传入同一个函数引用）
marker.once("click", handler); // 只触发一次
```

| 对象 | 常用事件 |
|---|---|
| `Map` | `click` `dblclick` `mousemove` `moveend` `zoomend` `dragend` `complete`（加载完成） |
| `Marker` | `click` `mouseover` `mouseout` `dragstart` `dragging` `dragend` |
| `InfoWindow` | `open` `close` |

- 回调参数 `e`：
  - `e.lnglat`：事件发生位置（`LngLat` 对象）。
  - `e.target`：触发事件的对象。
- `moveend` / `zoomend` 在操作结束后触发一次；需要实时跟随用 `mapmove` / `zoomchange`，但触发频繁，注意节流。





### 插件

`AMap.GeoJSON` 和 `AMap.GeometryUtil` 不是核心类，必须在 `plugins` 里声明

```ts
AMapLoader.load({
  key: import.meta.env.VITE_AMAP_KEY,
  version: "2.0",
  plugins: ["AMap.GeoJSON", "AMap.GeometryUtil"],
});
```

`GeometryUtil`为一组空间数据计算的函数库，v1.4.2新增。支持点线面的空间关系计算、长度、面积计算等等，





### Polyline（折线）

`Polyline` / `Polygon` 是核心类，不需要插件。

```ts
const polyline = new AMap.Polyline({
  path: [            
    [116.37, 39.91],
    [116.385, 39.915],
    [116.4, 39.908],
    [116.42, 39.915],
  ],
  strokeColor: "#3366ff",    // 线色
  strokeWeight: 6,             // 线宽（像素）
  strokeOpacity: 0.9,          // 透明度
  strokeStyle: "dashed",       // 线样式，"solid" 或 "dashed"
  strokeDasharray: [10, 6],    // 仅 dashed 时生效：[实线, 空白] 像素
  lineJoin: "round",           // 拐角
  lineCap: "round",            // 端点
  showDir: true,     // 沿线显示箭头（会忽略 strokeStyle）
  bubble: false,     // 点击不再冒泡给 map，否则会同时触发地图 click
  zIndex: 10,
});
map.add(polyline);
polyline.getLength(); // 长度，单位：米
```

![image-20261110170858572](./assets/image-20261110170858572.png)









### Polygon（多边形）

```ts
const polygon = new AMap.Polygon({
  path: [
    [[116.39, 39.93], [116.41, 39.93], [116.41, 39.945], [116.39, 39.945]], // 外环
    [[116.396, 39.9345], [116.404, 39.9345], [116.404, 39.9405], [116.396, 39.9405]], // 洞
  ],
  fillColor: "#ff6633",
  fillOpacity: 0.35,
  strokeColor: "#ff6633",
  strokeWeight: 2,
  extData: { name: "带洞多边形" },       // 挂业务数据，点击时 `e.target.getExtData()` 取回
});
map.add(polygon);

polygon.getArea();                                   // 面积，单位：平方米
polygon.setOptions({ fillOpacity: 0.6 });            // 动态改样式（hover 高亮）
```

<img src="./assets/image-20261110171039334.png" alt="image-20261110171039334" style="zoom:67%;" />

Polygon 的 `path` 不需要首尾重复同一个点，API 会自动闭合；GeoJSON 则要求首尾闭合。





### AMap.GeoJSON



`new AMap.GeoJSON` 创建的是一个覆盖物容器（`OverlayGroup`），内部把每个 Feature 转成 Marker / Polyline / Polygon，再整体 `map.add(geoLayer)`。

```ts
const geoLayer = new AMap.GeoJSON({
  geoJSON: geojson, // 用到的数据，具体如下图
    
  getMarker: (feature, lnglat) =>
    new AMap.Marker({ position: lnglat, title: feature.properties.name, extData: feature.properties }),
    
  getPolyline: (feature, lnglats) =>
    new AMap.Polyline({ path: lnglats, strokeColor: "#00aa66", extData: feature.properties }),
    
  getPolygon: (feature, lnglats) =>
    new AMap.Polygon({ path: lnglats, fillColor: "#9933cc", extData: feature.properties }),
});
map.add(geoLayer);
```

![image-20261110172154608](./assets/image-20261110172154608.png)



常用方法：

```ts
geoLayer.getOverlays();   // 所有生成的覆盖物数组
geoLayer.toGeoJSON();     // 导出回 GeoJSON 对象
geoLayer.addOverlay(o);   // / removeOverlay(o) / clearOverlays()
geoLayer.setMap(null);    // 从地图上拿掉
```



给 GeoJSON 生成的覆盖物统一绑定事件：

```ts
geoLayer.getOverlays().forEach((o) => {
  o.on("click", () => console.log(o.getExtData())); // 得到 feature.properties
});
```





### GeometryUtil：几何计算

需要 `AMap.GeometryUtil` 插件，都是纯计算函数，不会修改地图：

```ts
AMap.GeometryUtil.isPointInRing(point, ring);        // 点是否在环内（不考虑洞）
AMap.GeometryUtil.distance(p1, p2);                  // 两点距离（米）
AMap.GeometryUtil.distanceOfLine(path);              // 折线长度（米）
AMap.GeometryUtil.ringArea(ring);                    // 单个环的面积（㎡）
```







### POI 搜索

POI（Point of Interest，兴趣点）：地图上有意义的"地点"，如咖啡店、学校、地铁站、写字楼。每个 POI 有名称、坐标、地址、电话、分类、`id` 等属性。

| 插件 | 用途 |
|---|---|
| `AMap.PlaceSearch` | 关键字、周边、范围搜索 |
| `AMap.AutoComplete` | 输入提示 |

```ts
// AMap.PlaceSearch返回一个实例，该实例可用于发起关键字搜索
const placeSearch = new AMap.PlaceSearch({
  city: "北京",
  citylimit: true, // 只返回该城市内的结果
  pageSize: 10,
  map,
});

// .search方法发起关键字搜索
placeSearch.search("咖啡", (status: string, result: any) => {
  if (status === "complete") {
    console.log(result.poiList.pois.map((p: any) => p.name));
  }
});
```

- 结果在 `result.poiList.pois[]`，每项有 `name`、`location`、`address`、`tel`、`id`。
- 只有在`status === "complete"`，才会自动在地图上绘制红色水滴标志

![image-20261111165036300](./assets/image-20261111165036300.png)





### 地理编码 `AMap.Geocoder`

地理编码（Geocoding）：地址文字 → 坐标，如 "北京市朝阳区阜通东大街6号" → `[116.48, 39.99]`。

逆地理编码（Reverse Geocoding）：坐标 → 地址文字，如点击地图后显示所在地址。

```ts
const geocoder = new AMap.Geocoder({ city: "北京" });

geocoder.getLocation("北京市朝阳区阜通东大街6号", (status: string, result: any) => {
  // 正向：result.geocodes[0].location
});

geocoder.getAddress(e.lnglat, (status: string, result: any) => {
  // 逆向：result.regeocode.formattedAddress
});
```

- 正向编码时设置 `city` 能提高准确度。





### 路径规划

| 插件 | 场景 |
|---|---|
| `AMap.Driving` | 驾车，支持 `policy`（最快、最短、避开拥堵）和途经点 |
| `AMap.Walking` | 步行 |
| `AMap.Riding` | 骑行 |
| `AMap.Transfer` | 公交，必须传 `city` |

```ts
const driving = new AMap.Driving({
  map,
  policy: AMap.DrivingPolicy.LEAST_TIME, // 时间最短
});
driving.search(
  [116.397428, 39.90923], // 起点
  [116.427281, 39.903719], // 终点
  (status: string, result: any) => {
    if (status === "complete") {
      const route = result.routes[0];
      console.log(route.distance, "米", route.time, "秒");
    }
  },
);
```

- 途经点：`driving.search(起点, 终点, { waypoints: [...] }, cb)`。
- 结果在 `result.routes[0]`：`distance`（米）、`time`（秒）、`steps`（逐段导航）。

![image-20261111165648829](./assets/image-20261111165648829.png)











### 大数据量

每个 `Marker` 都是一个 DOM 节点，几千个就开始卡。

三种思路：合并显示（聚合）、不用 DOM（Canvas/WebGL）、换表达方式（热力/网格）。

| 方案                      | 渲染方式              | 量级       | 适合                       |
| ------------------------- | --------------------- | ---------- | -------------------------- |
| `AMap.MarkerCluster`      | 聚合后仍是 DOM Marker | ≤ 数万     | 要自定义样式、点击交互丰富 |
| `AMap.MassMarks`          | Canvas，整批画        | 十万级     | 只要"一堆点"，样式简单     |
| `Loca`（散点/热力/蜂窝…） | WebGL                 | 十万～百万 | 热力、散点、3D 效果        |

加载（Loca 是独立的库，要单独声明；Loca 需要 `viewMode: "3D"`）：

```ts
AMapLoader.load({
  key, version: "2.0",
  plugins: ["AMap.MarkerCluster", "AMap.MassMarks"],
  Loca: { version: "2.0.0" },
});
```





#### MarkerCluster 聚合

```ts
const cluster = new AMap.MarkerCluster(map, points, {
  gridSize: 60,        // 网格像素，越大聚得越狠
  maxZoom: 17,         // 到这一级全部展开
  renderClusterMarker: (ctx) => { /* ctx.count、ctx.marker */ },
  renderMarker: (ctx) => { /* 未聚合的单点 */ },
});
cluster.on("click", (e) => { /* e.clusterData、e.marker */ });
```

- `points` 是 `{ lnglat: [lng, lat], ...任意字段 }[]`。
- `renderClusterMarker` 和 `renderMarker` 分别表示聚合点和非聚合点的自定义绘制

<img src="./assets/image-20261111171926617.png" alt="image-20261111171926617" style="zoom:67%;" />





#### MassMarks 海量点

```ts
const mass = new AMap.MassMarks(data, {
  style: [{ url, anchor: new AMap.Pixel(5, 5), size: new AMap.Size(10, 10) }],
  zooms: [3, 20], 
  cursor: "pointer",
});
mass.setMap(map);
mass.on("click", (e) => e.data); // 拿到的就是你传入的那条数据。
```

![image-20261111172117651](./assets/image-20261111172117651.png)





#### Loca 2.0

热力图

```ts
const loca = new Loca.Container({ map }); // 创建Loca容器，绑定到现有地图

const layer = new Loca.HeatMapLayer({ zIndex: 10, opacity: 1 }); // 创建热力图层

layer.setSource(new Loca.GeoJSONSource({ data: geojson })); // 设置数据源

// 设置样式
layer.setStyle({ radius: 8, unit: "px", value: (i, f) => f.properties.weight });

loca.add(layer); // 把图层加入容器

loca.animate.start();
```

- 流程固定：`Container` → `Source`（数据）→ `Layer`（`setSource` + `setStyle`）→ `loca.add`。

<img src="./assets/image-20261111173244500.png" alt="image-20261111173244500" style="zoom:50%;" />





散点图

```ts
// 创建散点图层
const layer = new Loca.ScatterLayer({ zIndex: 10, opacity: 1, blend: "lighter" }); 

layer.setSource(new Loca.GeoJSONSource({ data: geojson }));

layer.setStyle({
  unit: "px",
  size: (i, f) => [6 + f.properties.weight / 10, 6 + f.properties.weight / 10], // [宽, 高]
  color: (i, f) => (f.properties.weight > 80 ? "rgba(255,80,0,1)" : "rgba(0,200,255,0.8)"),
  borderWidth: 0,
});

loca.add(layer);
```

<img src="./assets/image-20261111173312230.png" alt="image-20261111173312230" style="zoom:50%;" />





















## 高德LOCA 数据可视化 API 2.0





## 待研究







AMap数据结构，map数据结构

模型放进去后，要创建 `scaler` 组并设缩放,公式为 `20 / 最长边 / cos(纬度)`。高德墨卡托坐标中 1 单位约等于 cos(纬度) 米,所以要除以它来补偿。

GLCustomLayer
