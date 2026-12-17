# openlayers

```
const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 4, 
})

const map1 = new Map({
  target: "map",
  layers: [], // 图层添加要按照顺序，后面的会盖在前面的
  view: view,
})
你看啊，openlayers创建的地图实例new Map里面（Map也是个类，要从import Map from 'ol/Map.js';引入），target好像是个属性，layers是个装图层的属性，view是个存储视图信息的属性，

view属性的属性值要用View类的实例化对象，View类也要从import View from 'ol/View.js'引入
实例化的视图对象也有各种属性，像projection和center
const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 8, 
})

接着layers属性的属性值里面要装图层对象，图层对象还是从各种类里面实例化出来的，比如下面：
有瓦片图层类：要从import TileLayer from 'ol/layer/Tile.js'引入
const gaodevVectorLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"
  })
})
有矢量图层类，要从import VectorSource from 'ol/source/Vector.js';引入
// 创建一个矢量图层
const ChinaVectorLayer = new VectorLayer({
  source: new VectorSource({
    url: "https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json",
    format: new GeoJSON(), // 指定数据格式
  }),
  style: new Style({
    fill: new Fill({
      color: 'rgba(255, 0, 0, 0.5)' //
    }),
    stroke: new Stroke() 
  })
})
map1.addLayer(ChinaVectorLayer)  这里好像是map实例里的一个方法addLayer，给layers属性添加图层的
还有静态图片类图层，要从import ImageLayer from 'ol/layer/Image.js'引入
// 静态图片图层
let center = [114.25, 30.59]
const imageExtent = [center[0]-0.5, center[1]-0.5, center[0]+0.5, center[1]+0.5]
const imageLayer = new ImageLayer({
  source: new Static({
    url: "../public/vite.svg",
    imageExtent: imageExtent  // 图片的地理范围  [minX, minY, maxX, maxY]
  })
})

然后实例化的图层对象还有各种属性，属性值也是从一个一个类实例过来的，比如每种图层里都有的source属性，属性值也是从各种类实例过来的，
比如瓦片图层的XYZ类，从import XYZ from 'ol/source/XYZ.js'引入，实例化的对象中有url属性，属性值是图层的资源定位符，矢量图层的矢量数据源类VectorSource，从import VectorSource from 'ol/source/Vector.js'引入，还要用source下的format属性指定数据格式，属性值还要从GeoJSON实例化而来，引入方式是import GeoJSON from 'ol/format/GeoJSON.js';，静态图片图层source属性值要用Static类的实例，引入方式是import Static from 'ol/source/ImageStatic.js';

最后实例化的图层对象中还有style属性，同样要从import Style from 'ol/style/Style.js';引入Style类，引入并实例化后还没完，Style的实例中各种属性还要引入各种类，比如Fill填充和Stroke描边类等，分别从import Fill from 'ol/style/Fill.js';和import Stroke from 'ol/style/Stroke.js'中引入，才能设置颜色color等具体样式

我感觉整个openlayers整个对象树很繁杂，你能帮我梳理一下吗，能类似文件结构图表示一下各种类的层级关系就更好了
```

## OpenLayers 对象结构图

```js
Map（地图实例）                  [ol/Map.js]
├─ view（视图/投影/中心/缩放）           [ol/View.js]
├─ layers（图层数组/图层组）              [ol/layer/XXX.js]
│  ├─ TileLayer（瓦片图层）               [ol/layer/Tile.js]
│  │   └─ source（数据源）                [ol/source/XYZ.js 等]
│  │       ├─ XYZ（瓦片XYZ源）            [ol/source/XYZ.js]
│  │       ├─ OSM（OpenStreetMap）        [ol/source/OSM.js]
│  │       └─ WMTS（瓦片地图服务）        [ol/source/WMTS.js]
│  ├─ ImageLayer（图片/影像图层）         [ol/layer/Image.js]
│  │   └─ source
│  │       ├─ ImageStatic（静态图片）     [ol/source/ImageStatic.js]
│  │       └─ ImageWMS（WMS服务）        [ol/source/ImageWMS.js]
│  ├─ VectorLayer（矢量图层）             [ol/layer/Vector.js]
│  │   ├─ style（图层级样式，可选）        [ol/style/Style.js]
│  │   └─ source: VectorSource            [ol/source/Vector.js]
│  │       ├─ features: Feature[]         [ol/Feature.js]
│  │       │   ├─ Feature                 [ol/Feature.js]
│  │       │   │   ├─ geometry            [ol/geom/XXX.js]
│  │       │   │   │   ├─ Point           [ol/geom/Point.js]
│  │       │   │   │   ├─ LineString      [ol/geom/LineString.js]
│  │       │   │   │   ├─ Polygon         [ol/geom/Polygon.js]
│  │       │   │   │   └─ Circle          [ol/geom/Circle.js]
│  │       │   │   └─ style（要素级样式，可选） [ol/style/Style.js]
│  │       │   └─ ...（更多Feature）
│  │       └─ format（格式化器）      [ol/format/GeoJSON.js 等]
│  │           ├─ GeoJSON              [ol/format/GeoJSON.js]
│  │           ├─ TopoJSON             [ol/format/TopoJSON.js]
│  │           └─ ...
│  ├─ HeatmapLayer（热力图图层）          [ol/layer/Heatmap.js]
│  │   └─ source: VectorSource            [ol/source/Vector.js]
│  │       └─ features: Feature[]          [ol/Feature.js]
│  │           └─ 权重weight属性可设置
│  ├─ ClusterLayer（聚合图层，基于VectorLayer） [ol/layer/Vector.js + ol/source/Cluster.js]
│  │   ├─ source: Cluster                  [ol/source/Cluster.js]
│  │   │   └─ source: VectorSource        [ol/source/Vector.js]
│  │   │       └─ features: Feature[]
│  │   └─ style（聚合样式，动态显示点数或图标）
│  └─ AnimatedClusterLayer（动态聚合图层）[第三方扩展 ol-ext/layer/AnimatedCluster.js]
│      ├─ source: Cluster
│      └─ animation配置与聚合样式
│
├─ controls（地图控件，如缩放/比例尺）      [ol/control/XXX.js]
├─ interactions（用户交互）                [ol/interaction/XXX.js]
│   ├─ Draw（绘制要素）                   [ol/interaction/Draw.js]
│   ├─ Select（要素选中）                 [ol/interaction/Select.js]
│   └─ ...
│
├─ overlays（覆盖物）                     [ol/Overlay.js]
│   └─ Overlay（HTML自定义弹窗/标注）
│
├─ feature animation（要素动画）          [ol-ext/featureanimation/XXX.js]
│   ├─ Path（路径动画）                    [ol-ext/featureanimation/Path.js]
│   └─ ...
│
└─ events
    ├─ map.on('click', handler)（地图点击事件）
    ├─ vectorLayer.on('animationend', handler)（动画结束事件）
    └─ select.on('select', handler)（选中事件）
```

矢量样式结构

```
VectorLayer
└─ style
    └─ Style         [ol/style/Style.js]
        ├─ Fill      [ol/style/Fill.js]
        ├─ Stroke    [ol/style/Stroke.js]
        ├─ Icon      [ol/style/Icon.js]
        └─ Text      [ol/style/Text.js]
```



理解：

1. **Map 是一切的根对象**
   - `new Map({...})` 之后，你就有了一个“地图实例”。
   - 它主要由几块组成：`view`、`layers`、`controls`、`interactions`、`overlays`、`events`。
2. **view：控制“相机”**
   - `View` 管的是“怎么看地图”：坐标系（projection）、中心（center）、缩放级别（zoom）、旋转等。
3. **layers：控制“画什么”**
   常见几类图层：
   - **TileLayer（瓦片图层）**：
     - `source` 是各种瓦片服务：`XYZ`、`OSM`、`WMTS` 等；
     - 它只负责一张张图片拼到底图上。
   - **ImageLayer（图片图层）**：
     - `ImageStatic`：一整张静态图片盖在某个地理范围上；
     - `ImageWMS`：WMS 服务返回的地图图片。
   - **VectorLayer（矢量图层）**：
     - `source` 是 `VectorSource`；
     - `VectorSource` 中存的是 `Feature[]`；
     - 每个 `Feature` 有一个 `geometry`（Point/LineString/Polygon/Circle 等 geom 对象），可以有自己的 `style`；
     - 图层自己也可以有一个统一的 `style`（图层级样式）；
     - 如果是从文件/接口加载数据，则通过 `format`（如 `GeoJSON`）负责解析。
   - **HeatmapLayer**：
     - 本质上是基于 `VectorSource` 的一个子类图层；
     - 从 `Feature[]` 里读点（和可选权重），画成热力图。
   - **ClusterLayer / AnimatedClusterLayer**：
     - 内部 `source` 是 `Cluster`（对一个 `VectorSource` 做聚合）；
     - `Cluster` 自己再包了一层原始 `VectorSource`；
       聚合后的 Feature 里有 `features: Feature[]` 属性；
     - `AnimatedCluster` 是 ol-ext 扩展，用动画渲染聚合/拆分过程。
4. **controls：地图控件**
   - 比如缩放按钮、比例尺、图层切换控件等，都挂在 `controls` 下。
5. **interactions：用户交互**
   - 比如：
     - `Draw`：在地图上画点/线/面；
     - `Select`：选中 Feature；
     - `Modify`、`Translate` 等；
   - 这些交互注册到 `map` 上之后，就可以监听相应事件（如 `drawend`、`select`）。
6. **overlays：HTML 覆盖物**
   - 每个 `Overlay` 把一个 DOM 元素绑定到一个地理坐标上；
   - 用来做自定义信息框、提示标签、弹出卡片等。
7. **feature animation（ol-ext）**
   - 不是 OpenLayers 核心的一部分，而是 ol-ext 扩展，比如：
     - `Path`：让一个 Feature 沿着给定几何路径运动；
     - 其它 Blink、Zoom 等动画。
8. **events：各种对象上的事件系统**
   - Map：`map.on('click', handler)`；
   - Layer：比如 `animationend`；
   - Select：`select.on('select', handler)`；
   - 基本所有主要对象都支持 `.on(...)` 统一事件风格。



伪代码版本

```ts
// 最顶层：地图实例
const map = new Map({
  view: new View({
    projection: 'EPSG:4326',
    center: [114.25, 30.59],
    zoom: 8,
  }),

  layers: [
    // 1) 瓦片图层
    new TileLayer({
      source: new XYZ({ /* url, tileGrid... */ }),
      // 或 source: new OSM()
      // 或 source: new WMTS({ ... })
    }),

    // 2) 图片图层（静态/ WMS）
    new ImageLayer({
      source: new ImageStatic({ /* url, imageExtent... */ }),
      // 或 source: new ImageWMS({ ... })
    }),

    // 3) 矢量图层
    new VectorLayer({
      style: new Style({ /* 填充、描边等图层级样式 */ }),
      source: new VectorSource({
        features: [
          new Feature({
            geometry: new Point([x, y]),
            // 或 new LineString([...])
            // 或 new Polygon([...])
            // 或 new Circle([x, y], r)
            // 要素自己的属性：
            name: '武汉',
          }),
          // 更多 Feature...
        ],
        format: new GeoJSON(), // 如果是从 url/文本加载
      }),
    }),

    // 4) 热力图图层（基于 VectorSource）
    new HeatmapLayer({
      source: new VectorSource({ features: pointFeatures }),
    }),

    // 5) 聚合图层
    new VectorLayer({
      source: new Cluster({
        source: new VectorSource({ features: pointFeatures }),
      }),
      style: clusterStyleFn,
    }),

    // 6) 动态聚合图层（ol-ext）
    new AnimatedClusterLayer({
      source: new Cluster({ source: rawVectorSource }),
      animationDuration: 700,
      style: animatedClusterStyleFn,
    }),
  ],

  controls: [
    // 各种控件，如 Zoom, ScaleLine 等
  ],

  interactions: [
    // 默认交互 + 自己加的
    new Draw({ type: 'LineString', source: drawSource }),
    new Select({ /* condition: pointerMove 等 */ }),
  ],

  overlays: [
    new Overlay({
      element: document.querySelector('.overlay'),
    }),
  ],
});

// 要素动画（来自 ol-ext）
lineLayer.animateFeature(
  movingFeature,
  new Path({ path: lineFeature.getGeometry(), duration: 4000 })
);

// 事件示例
map.on('click', (evt) => { /* 处理地图点击 */ });
vectorLayer.on('animationend', (evt) => { /* 动画结束 */ });
select.on('select', (evt) => { /* 选中 / 取消选中 */ });
```







## 外部地图服务图层

```js
import OSM from 'ol/source/OSM.js'  // OSM瓦片数据源类
import XYZ from 'ol/source/XYZ.js'  // 瓦片数据源类


// OSM瓦片图层
const osmLayer = new TileLayer({
  source: new OSM()
})

// 高德瓦片图层
const gaodeLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"  // 图层的资源定位符，定位具体的服务提供者
  })
})

// 高德影像图层
const gaodeImageLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=6&x={x}&y={y}&z={z}"
  })
})

// 高德文字标注图层
const gaodeTextLayer = new TileLayer({
  source: new XYZ({
    url: "http://webst02.is.autonavi.com/appmaptile?x={x}&y={y}&z={z}&lang=zh_cn&size=1&scale=1&style=8"
  })
})

// 高德矢量图层
const gaodevVectorLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"
  })
})

// 天地图影像图层  	天地图key 4a050b56e21976c2bb53fec757797dc1
const tiandituImgLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/img_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=img&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})

// 天地图矢量图层
const tiandituVectorLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/vec_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=vec&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})

// 天地图矢量注记图层
const tiandituTextLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/cva_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=cva&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})
```



1. 基础骨架：Map + View + TileLayer
2. 矢量要素：VectorLayer + VectorSource + Feature + Geometry + Style
3. 交互：Draw / Select / Overlay（测距、信息框）
4. 进阶可视化：Heatmap / Cluster / AnimatedCluster / Path 动画
5. 常用工具函数：getArea / getLength / 事件 on/unByKey



## 基础骨架：Map + View + TileLayer

### 概念

- **Map**：整个地图应用的容器，负责把图层渲染到指定 DOM 上。
- **View**：地图的“相机”或“视角”，负责中心点、缩放级别、投影等。
- **Layer（图层）**：真正显示内容的“画布”，最常见的是瓦片图层 `TileLayer`。

```Text
HTML <div id="map">   ←  Map.target 挂这里
        ↑
      Map
        ├─ view: View               ← 相机：center / zoom / projection
        └─ layers: [ TileLayer... ] ← 底图、影像、矢量等图层
```

------

### 最小可运行示例（OSM 底图）

这个例子是你每次新建 OL 页面时的“起点模板”。

```ts
// main.ts / main.js
import 'ol/ol.css';
import Map from 'ol/Map';
import View from 'ol/View';
import TileLayer from 'ol/layer/Tile';
import OSM from 'ol/source/OSM';

const map = new Map({
  target: 'map',                // 绑定到哪一个 DOM 容器上（id="map"）
  layers: [
    new TileLayer({
      source: new OSM(),        // OSM 瓦片底图
    }),
  ],
  view: new View({
    projection: 'EPSG:3857',    // 默认投影是 Web 墨卡托（EPSG:3857）
    center: [0, 0],             // 注意：3857 下是“投影坐标”，不是经纬度
    zoom: 2,
  }),
});
```

HTML：

```html
<style>
  html, body {
    margin: 0;
    padding: 0;
  }
  #map {
    width: 100vw;
    height: 100vh;
  }
</style>
<div id="map"></div>
<script type="module" src="/src/main.ts"></script>
```

> 面试前/项目开头，你只要记得这段，就能迅速把一张世界地图跑起来。

------

### 使用经纬度坐标（EPSG:4326）

如果地点是直接用 `[lon, lat]`，这在 OL 中需要把 View 的投影设为 `'EPSG:4326'`。

```ts
const map = new Map({
  target: 'map',
  layers: [
    new TileLayer({
      source: new OSM(),  // 不少在线底图也能自动适配 4326
    }),
  ],
  view: new View({
    projection: 'EPSG:4326',     // 使用经纬度坐标系
    center: [114.25, 30.59],     // 武汉
    zoom: 8,
  }),
});
```

- 如果**直接在代码里写 `[经度, 纬度]`**，View 的 `projection` 最好写 `'EPSG:4326'`；
- 如果用默认的 3857，则需要 `fromLonLat([lon, lat])` 做一次转换。

------

### 多种在线瓦片源示例（OSM / 高德 / 天地图）

OSM（开源地图）

```ts
import TileLayer from 'ol/layer/Tile';
import OSM from 'ol/source/OSM';

const osmLayer = new TileLayer({
  source: new OSM(),
});
```



高德（XYZ）

```ts
import TileLayer from 'ol/layer/Tile';
import XYZ from 'ol/source/XYZ';

const gaodeLayer = new TileLayer({
  source: new XYZ({
    url:
      'http://wprd0{1-4}.is.autonavi.com/appmaptile?' +
      'lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}',
  }),
});
```



天地图（WMTS as XYZ）

```ts
import TileLayer from 'ol/layer/Tile';
import XYZ from 'ol/source/XYZ';

const tiandituImgLayer = new TileLayer({
  source: new XYZ({
    url:
      'http://t0.tianditu.gov.cn/img_w/wmts?' +
      'SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=img&STYLE=default&' +
      'TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&' +
      'tk=你的key',
  }),
});
```



把上面的图层变量放在 `new Map({ layers: [...] })` 里，按顺序把它们放进去即可：

```ts
const map = new Map({
  target: 'map',
  layers: [gaodeLayer, tiandituImgLayer], // 后面的会盖在前面的上面
  view: new View({ projection: 'EPSG:4326', center: [...], zoom: 8 }),
});
```

------

### View 的常用操作（移动 / 缩放 / 动画）

获取 / 设置 View

```ts
const view = map.getView();

const center = view.getCenter();           // [x, y]
const zoom = view.getZoom();               // 当前缩放等级

view.setCenter([114.25, 30.59]);           // 立即移动中心
view.setZoom(10);                          // 立即缩放
```



视图动画（平移 / 缩放）

“去广州”例子可以简化成这样模板：

```ts
const view = map.getView();

function goToGuangzhou() {
  view.animate(
    { center: [113.27, 23.13], duration: 1000 }, // 第一段动画：平移
    { zoom: 12, duration: 1000 }                 // 第二段动画：缩放
  );
}
```

点击按钮触发：

```ts
document.querySelector('.goTo')?.addEventListener('click', goToGuangzhou);
```

------

### Map / View / Layer 常用 getter / setter 速查

这一块你原来总结得很好，可以压成一张表，方便你忘了时快速翻。

Map

- `map.getTarget()` / `map.setTarget(domOrId)`
- `map.getView()` / `map.setView(view)`
- `map.getLayers()` → 返回 LayerGroup
  - `.getArray()` → 真正的图层数组
- `map.addLayer(layer)`
- `map.removeLayer(layer)`

View

- `view.getCenter()` / `view.setCenter([x, y])`
- `view.getZoom()` / `view.setZoom(z)`
- `view.animate(...keyframes)`

Layer（以 TileLayer/VectorLayer 为例）

- `layer.getSource()` / `layer.setSource(source)`
- `layer.setVisible(true/false)`
- `layer.setZIndex(z)` 调整图层上下顺序

------

### 小结

> - Map 管“挂在哪个 DOM 上 + 渲染哪些图层”
> - View 管“相机”：中心点、缩放、投影、动画
> - TileLayer + Source(OSM/XYZ) 管“底图长什么样”
>
> 只要你能从空文件重新写出：
>
> ```ts
> new Map({ target, layers: [new TileLayer({ source })], view: new View({...}) })
> ```
>
> 这套骨架就算完全复习回来了。

------





## 矢量要素：VectorLayer + VectorSource + Feature + Geometry + Style

### 概念

- **VectorLayer**：矢量“图层”（负责渲染）。
- **VectorSource**：矢量“数据源”（存放 Feature 的仓库）。
- **Feature**：一个具体的“地理要素”（点/线/面 + 属性）。
- **Geometry**：Feature 的几何形状（Point / LineString / Polygon …）。
- **Style**：点/线/面的显示样式（颜色、宽度、图标、文字等）。



```Text
VectorLayer  ← 设置样式 style
  └─ source: VectorSource
        └─ features: Feature[]
              ├─ geometry: Geometry(Point / LineString / Polygon...)
              └─ properties: 业务属性（name, id, ...）
```

------

### 用 GeoJSON 加载一整个矢量图层（最常用）

这是你在项目里**最常见的一种方式**：直接给个 GeoJSON URL，让 OpenLayers 帮你解析为 Feature。



```ts
import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import GeoJSON from 'ol/format/GeoJSON';
import Style from 'ol/style/Style';
import Fill from 'ol/style/Fill';
import Stroke from 'ol/style/Stroke';

// 1. 用 VectorSource 从远程 GeoJSON 加载数据
const chinaSource = new VectorSource({
  url: 'https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json',
  format: new GeoJSON(),      // 告诉它：这是 GeoJSON 格式
});

// 2. 创建 VectorLayer，绑定数据源和样式
const chinaLayer = new VectorLayer({
  source: chinaSource,
  style: new Style({
    fill: new Fill({ color: 'rgba(255, 0, 0, 0.5)' }), // 半透明红色
    stroke: new Stroke({ color: '#333', width: 1 }),   // 灰色描边
  }),
});

// 3. 添加到 map
map.addLayer(chinaLayer);
```

> - 远程的 GeoJSON FeatureCollection → VectorSource.features
> - 每个 Feature → 一块省的 polygon
> - VectorLayer = 把这些 polygon 渲染出来的“图层”

------

### 手工创建 Feature（点 / 线 / 面）

你平时手写数据或响应交互时，会用这一套：`Geometry → Feature → VectorSource → VectorLayer`。

点要素（手动添加一个点）

```ts
import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import Feature from 'ol/Feature';
import Point from 'ol/geom/Point';

// 1. 创建几何对象（点）
const pointGeom = new Point([114.3162, 30.5278]);   // 武汉某个位置

// 2. 创建 Feature，挂上 geometry 和属性
const pointFeature = new Feature({
  geometry: pointGeom,
  name: '黄鹤楼',
});

// 3. 创建矢量数据源，放入 Feature
const pointSource = new VectorSource({
  features: [pointFeature],
});

// 4. 创建矢量图层，挂载数据源
const pointLayer = new VectorLayer({
  source: pointSource,
});

// 5. 加到 map
map.addLayer(pointLayer);
```



线要素（武汉 → 北京）

```ts
import LineString from 'ol/geom/LineString';
import Feature from 'ol/Feature';
import VectorSource from 'ol/source/Vector';
import VectorLayer from 'ol/layer/Vector';

// 1. 创建 LineString 几何（折线）
// 注意：数组里是点坐标序列
const lineGeom = new LineString([
  [114.31, 30.52],  // 武汉
  [116.40, 39.90],  // 北京
]);

// 2. 包装成 Feature
const lineFeature = new Feature({
  geometry: lineGeom,
});

// 3. 数据源 + 图层
const lineLayer = new VectorLayer({
  source: new VectorSource({
    features: [lineFeature],
  }),
});

map.addLayer(lineLayer);
```



面要素（三角形 Polygon）

```ts
import Polygon from 'ol/geom/Polygon';
import Feature from 'ol/Feature';
import VectorSource from 'ol/source/Vector';
import VectorLayer from 'ol/layer/Vector';

// 1. Polygon 需要“环数组”：[[[x1,y1],[x2,y2],...,[x1,y1]]]
//   最外层是“多个环”，第一个环是外轮廓，后续为洞（可选）
const triangleGeom = new Polygon([[
  [114.25, 35.59],
  [124.26, 25.60],
  [104.27, 25.59],
  [114.25, 35.59],    // 闭合，首尾坐标相同
]]);

// 2. 包装为 Feature
const triangleFeature = new Feature({
  geometry: triangleGeom,
});

// 3. 放入 VectorSource & VectorLayer
const triangleLayer = new VectorLayer({
  source: new VectorSource({
    features: [triangleFeature],
  }),
});

map.addLayer(triangleLayer);
```

------

### Style：图层样式 & 要素样式

图层统一样式（所有要素共享）

```ts
import Style from 'ol/style/Style';
import Fill from 'ol/style/Fill';
import Stroke from 'ol/style/Stroke';

const vectorLayer = new VectorLayer({
  source: new VectorSource({ /* ... */ }),
  style: new Style({
    fill: new Fill({ color: 'rgba(255, 0, 0, 0.5)' }),
    stroke: new Stroke({ color: '#000', width: 1 }),
  }),
});
```



Feature 单独样式（每个要素自己一套）

**关键点：**

- **不能**在 `new Feature({ ..., style: xxx })` 里写 `style` 字段；
- 必须用 `feature.setStyle(style)`。

```ts
import Style from 'ol/style/Style';
import Icon from 'ol/style/Icon';
import Text from 'ol/style/Text';
import Fill from 'ol/style/Fill';

// 1. 创建点 Feature
const point = new Feature({
  geometry: new Point([114.3162, 30.5278]),
});

// 2. 定义样式：图标 + 文本
const pointStyle = new Style({
  image: new Icon({
    src: '/401位置.png',
    scale: 0.2,
    anchor: [0.5, 1],  // 图标锚点：底部中央
  }),
  text: new Text({
    text: '黄鹤楼',
    offsetY: -20,
    font: '12px Calibri,sans-serif',
    fill: new Fill({ color: 'orange' }),
  }),
});

// 3. 赋给要素
point.setStyle(pointStyle);
```

然后像前面一样，把 `point` 放进 `VectorSource` → `VectorLayer` 即可。

> - 图层统一样式 → 在 VectorLayer 上用 `style`
> - 要素单独样式 → `feature.setStyle()`，不要写到构造对象里



按要素类型/属性动态返回样式（style 函数）

当一个图层里既有点又有线（如你“点+线共图层”的例子），可以用 style 函数按几何类型区分。

```ts
const pointStyle = new Style({ /* ... */ });
const lineStyle = new Style({ /* ... */ });

const mixedLayer = new VectorLayer({
  source: new VectorSource({
    features: [pointFeature, lineFeature],
  }),
  style: function (feature) {
    const geomType = feature.getGeometry().getType(); // 'Point' / 'LineString' / 'Polygon' ...
    if (geomType === 'Point') {
      return pointStyle;
    } else if (geomType === 'LineString') {
      return lineStyle;
    }
    return null;
  },
});
```

> 聚合图层（Cluster/AnimatedCluster）的 style 函数参数是“聚合要素”，
> 里面通过 `feature.get('features')` 拿到原始 Feature 数组，这个我们在后面聚合那一章再专讲。

------

### 监听矢量数据加载完成（异步 Source）

你之前已经用过这一段流程：Source 是异步加载的，要等 `state === 'ready'` 再拿 features。

```ts
const source = chinaLayer.getSource();

source.on('change', () => {
  if (source.getState() === 'ready') {
    const features = source.getFeatures();
    console.log('矢量数据加载完成，数量：', features.length);
    // 可以在这里做缩放、统计等后续操作
  }
});
```

> 心里记一下：**GeoJSON URL → VectorSource 加载是异步的**，
> 真正用数据（比如统计 feature 数量、计算范围）最好放到这个回调里做。

------

### 小结

**真正需要掌握**的是下面这些：

1. **从 GeoJSON URL 加载矢量图层**
   - `VectorSource({ url, format: new GeoJSON() })`
   - `new VectorLayer({ source, style })` → `map.addLayer(layer)`
2. **手动创建点/线/面 Feature**
   - 点：`new Point([x, y])` → `Feature({ geometry })`
   - 线：`new LineString([[x1,y1],[x2,y2],...])`
   - 面：`new Polygon([[ [x1,y1],[x2,y2],...,[x1,y1] ]])`（注意闭合）
3. **样式系统**
   - 图层统一样式：VectorLayer 的 `style` 属性
   - 单独要素样式：`feature.setStyle(style)`
   - style 函数：`(feature) => style`，可按 `getGeometry().getType()` 或属性字段决定样式
4. **知道 Feature / Geometry / VectorSource / VectorLayer 的关系图**

```Text
VectorLayer
  └─ source: VectorSource
        └─ features: Feature[]
              ├─ geometry: Geometry(Point/LineString/Polygon)
              └─ properties: 任意字段（properties）
```



## 交互：Draw / Select / Overlay（测距、信息框）

### 概念

- **Draw 交互**：让用户在地图上“画”几何（点/线/面），画完产出一个 `Feature`，放进指定的 `VectorSource`。
- **Select 交互**：让用户通过点击 / 悬停等方式“选中”已有的 Feature。
- **Overlay**：在地图上的某个坐标位置“挂”一个 HTML 元素（信息框 / 浮动标签）。

常见组合：

- `Draw(LineString) + getLength` → 交互画线测距。
- `Select + Overlay` → 悬停/点击显示要素属性信息。
- `Select(Polygon) + getArea` → 选中多边形计算面积。

------

### Draw：在地图上画几何（点/线/面）

基本流程

1. 创建一个空的 `VectorLayer` + `VectorSource` 当“画布”。
2. 用 `new Draw({ type, source })` 创建绘图交互。
3. `map.addInteraction(draw)` 注册到地图。
4. 监听 `drawend` 事件，拿到用户画出的 Feature 继续处理（测量、保存等）。



画线

```ts
import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import Draw from 'ol/interaction/Draw';
import Style from 'ol/style/Style';
import Stroke from 'ol/style/Stroke';

// 1. 创建一个空矢量图层，用来存储用户画出来的要素
const drawSource = new VectorSource();

const drawLayer = new VectorLayer({
  source: drawSource,
  style: new Style({
    stroke: new Stroke({
      color: 'blue',
      width: 2,
    }),
  }),
});

map.addLayer(drawLayer);

// 2. 创建 Draw 交互（画线）
const draw = new Draw({
  type: 'LineString',     // 'Point' | 'LineString' | 'Polygon' | 'Circle' ...
  source: drawSource,     // 画完的 Feature 会自动加到这个 source 里
});

// 3. 添加到地图
map.addInteraction(draw);

// 4. 监听绘制开始/结束事件
draw.on('drawstart', (evt) => {
  console.log('绘制开始：', evt.feature);
});

draw.on('drawend', (evt) => {
  console.log('绘制结束，得到的 Feature：', evt.feature);
  // evt.feature.getGeometry() 就是用户画的线
});
```

> - Draw 不直接画在 map 上，而是往 `VectorSource` 里丢一个 Feature；
> - 画什么类型，由 `type: 'Point' | 'LineString' | 'Polygon'` 决定。

------

### Select：选中要素（点击 / 悬停）

基本流程

1. `new Select(...)` 创建选择交互。
2. `map.addInteraction(select)` 注册到地图。
3. 监听 `select` 事件，看 `evt.selected` / `evt.deselected`。
4. 常见触发方式：
   - 默认是鼠标点击；
   - 也可以改成 `pointerMove`（悬停高亮）。



最小示例：点击选中要素并打印属性

```ts
import Select from 'ol/interaction/Select';

// 1. 创建 Select 交互（默认：点击选中）
const select = new Select();

// 2. 注册到地图
map.addInteraction(select);

// 3. 监听 select 事件
select.on('select', (evt) => {
  console.log('选中要素：', evt.selected);
  console.log('取消选中：', evt.deselected);

  evt.selected.forEach((feature) => {
    console.log('选中要素属性：', feature.getProperties());
  });
});
```



改成“鼠标悬停选中”（pointerMove）

```ts
import Select from 'ol/interaction/Select';
import { pointerMove } from 'ol/events/condition';

const hoverSelect = new Select({
  condition: pointerMove,   // 由鼠标移动触发
});

map.addInteraction(hoverSelect);
```

> 常见用途：在行政区图层上悬停时高亮一个省，配合 Overlay 显示简要信息。

------

### Overlay：在地图上挂一个 HTML 信息框

基本模型

- Overlay ≈ “地图坐标 → DOM 元素定位” 的桥梁。
- 你在 HTML 里写一个 `<div class="overlay"></div>`，再创建一个 Overlay，把该 DOM 元素和一个坐标绑定起来。



最小示例：在某点显示一个标签

HTML：

```html
<div id="map"></div>
<div class="overlay"></div>

<style>
  .overlay {
    position: absolute;
    background-color: rgba(255, 255, 255, 0.8);
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 12px;
  }
</style>
```

JS：

```ts
import Overlay from 'ol/Overlay';

// 1. 创建 Overlay：把 DOM 元素挂到地图上
const infoOverlay = new Overlay({
  element: document.querySelector('.overlay') as HTMLElement,
});

map.addOverlay(infoOverlay);

// 2. 设置位置 & 内容
infoOverlay.setPosition([114.25, 30.59]);  // 武汉某坐标
(document.querySelector('.overlay') as HTMLElement).innerHTML = '武汉';
```

之后你可以随时调用：

```ts
infoOverlay.setPosition(undefined); // 隐藏覆盖物
```

------

### Select + Overlay：行政区悬停高亮 + 显示属性信息

这是你之前的一个完整例子，简化成模板后可以经常复用。



加载省级 GeoJSON 图层（略）

前一章已经有：

```ts
const chinaLayer = new VectorLayer({
  source: new VectorSource({
    url: 'https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json',
    format: new GeoJSON(),
  }),
  // 可以加一个基础样式
});
map.addLayer(chinaLayer);
```



悬停选择 + 自定义高亮样式

```ts
import Select from 'ol/interaction/Select';
import { pointerMove } from 'ol/events/condition';
import Style from 'ol/style/Style';
import Fill from 'ol/style/Fill';
import Stroke from 'ol/style/Stroke';

// 高亮样式
const highlightStyle = new Style({
  fill: new Fill({ color: 'rgba(33, 150, 243, 0.5)' }),
  stroke: new Stroke({ color: 'rgba(13, 71, 161, 0.8)', width: 2 }),
});

// 悬停选择
const hoverSelect = new Select({
  condition: pointerMove,
});

hoverSelect.setStyle(highlightStyle as any); // 或 hoverSelect.style_ = highlightStyle（内部属性）
// 新版可用 options 里的 style，具体看文档版本

map.addInteraction(hoverSelect);
```



绑定 Overlay 显示属性

HTML 与 之前 类似，有一个 `.overlay` 元素。

```ts
import Overlay from 'ol/Overlay';

const overlay = new Overlay({
  element: document.querySelector('.overlay') as HTMLElement,
});
map.addOverlay(overlay);

hoverSelect.on('select', (e) => {
  const el = overlay.getElement() as HTMLElement;

  if (e.selected.length > 0) {
    const feature = e.selected[0];
    const props = feature.getProperties();
    const center = props.center || feature.getGeometry().getExtent(); // 有些数据自带 center

    // 设置 Overlay 位置和内容
    overlay.setPosition(center);   // center 是 [x,y] 或你自己算 bbox 中心
    el.innerHTML = `
      <p>adcode: ${props.adcode}</p>
      <p>name: ${props.name}</p>
      <p>level: ${props.level}</p>
    `;
  } else {
    overlay.setPosition(undefined); // 鼠标移走，隐藏
  }
});
```

> “用 Select 找到当前鼠标下的 Feature，用 Overlay 把一个 div 放到该 Feature 的坐标上，把属性渲染进去。”

------

### Draw + getLength：画线测距

这一部分经常被问，也很有实际价值。你之前已经写过一大段，我帮你浓缩成一个“最小测距模板”。

核心逻辑

1. 创建一个专门的 `VectorLayer` 用于存放测距线。
2. 用 `Draw({ type: 'LineString' })` 让用户画线。
3. 在`drawend`时：
   - 拿到 `evt.feature.getGeometry()`；
   - 用 `getLength(geometry, { projection })` 算长度（米）；
   - 显示到 Overlay 上。



示例代码

```ts
import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import Draw from 'ol/interaction/Draw';
import Overlay from 'ol/Overlay';
import Style from 'ol/style/Style';
import Stroke from 'ol/style/Stroke';
import { getLength } from 'ol/sphere';

// 1. 测距专用图层
const measureSource = new VectorSource();
const measureLayer = new VectorLayer({
  source: measureSource,
  style: new Style({
    stroke: new Stroke({ color: 'red', width: 2 }),
  }),
});
map.addLayer(measureLayer);

// 2. Draw 交互（画线）
const measureDraw = new Draw({
  type: 'LineString',
  source: measureSource,
});
map.addInteraction(measureDraw);

// 3. Overlay 显示测距文字
const measureOverlay = new Overlay({
  element: document.querySelector('.overlay-measure') as HTMLElement,
});
map.addOverlay(measureOverlay);

// 4. 监听 drawend
measureDraw.on('drawend', (e) => {
  const geom = e.feature.getGeometry(); // LineString
  let length = getLength(geom, { projection: 'EPSG:4326' }); // 单位：米
  length = length / 1000; // 转为千米

  // 取线的最后一个点作为显示位置
  const coords = geom.getCoordinates();
  const lastPoint = coords[coords.length - 1];

  measureOverlay.setPosition(lastPoint);
  (measureOverlay.getElement() as HTMLElement).innerHTML =
    `长度：${length.toFixed(2)} km`;
});
```



HTML 示例：

```html
<div id="map"></div>
<div class="overlay-measure"></div>

<style>
  .overlay-measure {
    position: absolute;
    padding: 4px 8px;
    background-color: rgba(0, 0, 0, 0.5);
    color: #fff;
    border-radius: 4px;
    font-size: 12px;
  }
</style>
```

------

### 交互切换：在 Draw 和 Select 之间切换

你已经写过一个“按钮切换交互”的例子，这个思想非常好：

- 测距模式（Draw）；
- 悬停查看属性模式（Select）。



个简化模板：

```ts
const btnSelect = document.querySelector('.btn-select')!;
const btnDraw = document.querySelector('.btn-draw')!;

btnSelect.addEventListener('click', () => {
  map.removeInteraction(measureDraw);
  map.addInteraction(hoverSelect);
  // 清理测距图层 & 测距 overlay
});

btnDraw.addEventListener('click', () => {
  map.removeInteraction(hoverSelect);
  map.addInteraction(measureDraw);
  // 显示测距 overlay / 隐藏属性 overlay
});
```

> OpenLayers 里“模式切换”本质就是在不同 Interaction 之间 `addInteraction` / `removeInteraction`。

------

### 小结

1. 用 Draw 在地图上画点/线/面，并在 `drawend` 里拿到 Feature 做后续处理。
2. 用 Select（点击或悬停）选中 Feature， `evt.selected` / `evt.deselected` 的含义。
3. 用 Overlay 把一个 HTML div 绑定到地图坐标上，并配合 Select 显示要素属性（信息框）。
4. 最小的“画线测距”功能：
   - Draw(LineString) + getLength + Overlay。
5. 交互模式之间切换（添加/移除 Interaction）。





## 进阶可视化：Heatmap / Cluster / AnimatedCluster / Path 动画

###  统一前提：一堆点 Feature

这几种效果（热力图、聚合、路径动画）本质上都基于**一堆点坐标**。

```ts
// 原始点数据（经纬度）
const points = [
  { name: '黄鹤楼', coords: [114.3162, 30.5278] },
  { name: '武汉博物馆', coords: [114.288, 30.547] },
  { name: '武汉大学', coords: [114.366, 30.538] },
  // ...
];

// 转为 Feature[]
import Feature from 'ol/Feature';
import Point from 'ol/geom/Point';

const pointFeatures = points.map((item) => {
  return new Feature({
    geometry: new Point(item.coords), // 你这套一般都用 EPSG:4326
    name: item.name,
  });
});
```

后面的 Heatmap / Cluster / 动画，复用这批 `pointFeatures`。

------

### Heatmap：热力图

基本流程

- **HeatmapLayer** = 特殊的 VectorLayer，不画具体点，而是画“密度/权重分布”。
- 输入：一堆点 Feature（可带权重属性）。
- 输出：颜色渐变的区域，点越密/权重越大 → 越亮/越红。



使用模板

```ts
import Heatmap from 'ol/layer/Heatmap';
import VectorSource from 'ol/source/Vector';

// 1. 用 pointFeatures 构建 VectorSource
const pointSource = new VectorSource({
  features: pointFeatures,
});

// 2. 创建热力图层
const heatmapLayer = new Heatmap({
  source: pointSource,
  // 可选参数：
  // blur: 15,
  // radius: 8,
  // weight: (feature) => ...  // 指定权重字段或函数
});

// 3. 添加到 map
map.addLayer(heatmapLayer);
```

> - HeatmapLayer 仍然是 VectorLayer 的子类，只是渲染方式变成热力图；
> - 如果不设置 `weight`，所有点权重一样；
>   也可以给 Feature 设置一个字段（如 `feature.set('weight', 0.5)`），然后 `weight: f => f.get('weight')`。

------



### Cluster：聚合点

基本流程

- 聚合 = 在屏幕像素距离内，把多个邻近点“合并”为一个聚合点，显示为“一个圆圈+数量”。
- 适合在“点特别多”的情况下避免地图铺满图标。

结构：

```Text
原始点 Feature[] → VectorSource
             ↓
         ClusterSource（按 distance 聚合）
             ↓
        VectorLayer(style 函数里 feature.get('features') 拿到子点)
```



普通聚合

```ts
import Feature from 'ol/Feature';
import Point from 'ol/geom/Point';
import VectorSource from 'ol/source/Vector';
import Cluster from 'ol/source/Cluster';
import VectorLayer from 'ol/layer/Vector';
import Style from 'ol/style/Style';
import Icon from 'ol/style/Icon';
import CircleStyle from 'ol/style/Circle';
import Fill from 'ol/style/Fill';
import Text from 'ol/style/Text';

// 1. 原始点 Feature[]（前面 pointFeatures）
const rawSource = new VectorSource({
  features: pointFeatures,
});

// 2. 聚合数据源
const clusterSource = new Cluster({
  distance: 40,   // 像素距离内的点会聚成一团，可调
  source: rawSource,
});

// 3. 样式函数：区分“单点聚合”和“多点聚合”
const clusterLayer = new VectorLayer({
  source: clusterSource,
  style: (feature) => {
    const features = feature.get('features') as Feature[];
    const size = features.length;

    if (size === 1) {
      // 只有 1 个点 → 渲染单点图标
      return new Style({
        image: new Icon({
          src: '/地点.png',
          scale: 0.2,
        }),
      });
    } else {
      // 多点 → 画圆圈+数量
      return new Style({
        image: new CircleStyle({
          radius: 15,
          fill: new Fill({ color: '#3399CC' }),
        }),
        text: new Text({
          text: size.toString(),
          fill: new Fill({ color: '#fff' }),
        }),
      });
    }
  },
});

// 4. 添加到 map
map.addLayer(clusterLayer);
```

> - 聚合后的 Feature 本身不是真实的点，而是“容器”；
> - 它有一个属性 `'features'`，里面是聚在一起的原始 Feature 数组。

------

### AnimatedCluster（ol-ext）：带动画的聚合

基本流程

- AnimatedCluster = ol-ext 提供的“带动画的聚合图层”。
- 本质上还是 VectorLayer，只是在聚合更新时有平滑动画。



和上面的 `clusterLayer` 几乎一样，只是 Layer 类换成 AnimatedCluster：

```ts
import AnimatedCluster from 'ol-ext/layer/AnimatedCluster';
import { easeOut } from 'ol/easing';

// 仍然使用前面构建好的 clusterSource

const animatedClusterLayer = new AnimatedCluster({
  source: clusterSource,
  animationDuration: 700,      // 动画时长（毫秒）
  animationEasing: easeOut,    // 缓动函数（可用 easeIn/easeOut/linear）
  style: (feature) => {
    const features = feature.get('features') as Feature[];
    const size = features.length;

    if (size === 1) {
      return new Style({
        image: new Icon({
          src: '/地点.png',
          scale: 0.2,
        }),
      });
    } else {
      return new Style({
        image: new CircleStyle({
          radius: 15,
          fill: new Fill({ color: '#3399CC' }),
        }),
        text: new Text({
          text: size.toString(),
          fill: new Fill({ color: '#fff' }),
        }),
      });
    }
  },
});

map.addLayer(animatedClusterLayer);
```

> - 使用 ol-ext 的 `AnimatedCluster` 替换普通 `VectorLayer`；
> - 其它写法（source/style）和普通聚合完全一样。

------

### Path 动画（要素沿路径运动）

基本流程

- 用一条 `LineString` 定义路径；
- 用一个点 Feature + Icon 标记“移动物体”；
- 用 ol-ext 的 `featureAnimation/Path` 在该路径上播放动画。

适合场景：

- 车辆/轨迹回放；
- “沿线巡游”效果。



```ts
// 1. 使用武汉景点数组 points 构建一条折线路径
import { LineString } from 'ol/geom';
import Feature from 'ol/Feature';

const lineFeature = new Feature({
  geometry: new LineString(points.map((p) => p.coords)),
});

// 2. 创建一个矢量图层，包含这条线
import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import Style from 'ol/style/Style';
import Stroke from 'ol/style/Stroke';

const lineLayer = new VectorLayer({
  source: new VectorSource({
    features: [lineFeature],
  }),
  style: new Style({
    stroke: new Stroke({
      color: 'blue',
      width: 2,
    }),
  }),
});
map.addLayer(lineLayer);

// 3. 在线起点创建一个点 Feature，作为“移动的小图标”
import Point from 'ol/geom/Point';
import Icon from 'ol/style/Icon';

const movingPoint = new Feature({
  geometry: new Point(points[0].coords),
});

movingPoint.setStyle(
  new Style({
    image: new Icon({
      src: '/地点.png',
      scale: 0.1,
    }),
  })
);

// 把点要素也加到同一个图层（或单独一个图层）
lineLayer.getSource().addFeature(movingPoint);

// 4. 使用 ol-ext 的 Path 动画，让 movingPoint 沿 lineFeature 跑一遍
import Path from 'ol-ext/featureanimation/Path';
// import { easeOut } from 'ol/easing';

let animating = false;

map.on('click', () => {
  if (animating) return;
  animating = true;

  lineLayer.animateFeature(
    movingPoint,
    new Path({
      path: lineFeature.getGeometry() as LineString, // 路径几何
      duration: 4000,                                // 4s 跑完
      // repeat: true,
      // reverse: true,
      // easing: easeOut,
    })
  );

  // 监听动画结束
  lineLayer.on('animationend', (e: any) => {
    if (e.feature === movingPoint) {
      animating = false;
      console.log('路径动画结束');
    }
  });
});
```

> - `lineLayer.animateFeature(feature, new Path({ path, duration }))` 是核心；
> - `Path` 使用的 `path` 就是一个 `LineString` 几何；
> - 你可以通过点击/按钮来触发这段动画。

------

### 小结：“模板思维”

1. Heatmap（热力图）
   - 适合：展示“点密度或强度分布”；
   - 模板：`new Heatmap({ source: new VectorSource({ features }) })`；
   - 可选权重：`weight: (feature) => feature.get('weight') ?? 1`.
2. Cluster（点聚合）
   - 适合：点多而密集时避免界面太乱；
   - 模板：
     - 原始点 → VectorSource；
     - `clusterSource = new Cluster({ distance, source })`；
     - VectorLayer 里 style 函数：`feature.get('features').length` 判断聚合数量。
3. AnimatedCluster（带动画聚合）
   - 适合：聚合视图切换时更平滑好看；
   - 模板：把 VectorLayer 换成 `new AnimatedCluster({ source, animationDuration, style })`。
4. Path 动画（沿线移动）
   - 适合：轨迹回放，车辆/点沿线路径移动；
   - 模板：
     - `LineString` 定义路径；
     - 点 Feature + Icon 作为“运动物”；
     - `lineLayer.animateFeature(pointFeature, new Path({ path, duration }))`。

## 测量 & 事件

### 测量函数：getArea / getLength（`ol/sphere`）

基本概念

- **getLength(geometry)**：算一条线（或多边形边界）的**球面长度**，单位：米。
- **getArea(geometry)**：算一个多边形的**球面面积**，单位：平方米。
- 需要告诉它数据的坐标系（`projection`），一般用的都是 `'EPSG:4326'`。

------

计算线长（测距）

```ts
import { getLength } from 'ol/sphere';

// 假设 geom 是一个 LineString（比如 Draw 画出来的）
const geom = feature.getGeometry(); // LineString

let length = getLength(geom, {
  projection: 'EPSG:4326',   // 你的数据坐标系
});                          // 返回单位：米

const km = length / 1000;
console.log('长度(km)：', km.toFixed(2));
```

- 画一条 LineString → `drawend` 里用 `getLength` 算长度；
- 对多边形 `getLength` 也可以得到“周长”。

------

计算面积（多边形面积）

```ts
import { getArea } from 'ol/sphere';

// 假设 geom 是一个 Polygon（行政区边界、多边形 Feature）
const geom = feature.getGeometry(); // Polygon

let area = getArea(geom, {
  projection: 'EPSG:4326',
});                            // 返回单位：平方米

const sqKm = area / (1000 * 1000);
console.log('面积(km²)：', sqKm.toFixed(2));
```

“万平方千米”：

```ts
const wanSqKm = area / (1000 * 1000 * 10000);
```

> - `projection` 必须和你的数据真实坐标系一致；
> - `getLength` / `getArea` 返回值都以“米”为基础单位。

------

### 事件监听：`on` & 取消监听 `unByKey`

基本概念

- 几乎所有主要对象（`Map`、`View`、`Layer`、`Source`、`Feature`、`Interaction`…）都支持 `.on(type, handler)`。
- `.on` 返回一个 listenerKey，可以用 `unByKey(listenerKey)` 取消监听。

------

基本用法

```ts
// 监听
const key = map.on('click', (evt) => {
  console.log('坐标：', evt.coordinate);
});

// 取消监听
import { unByKey } from 'ol/Observable';
unByKey(key);
```

------

### 常见事件类别速查

#### Map / View：鼠标 & 视图变化



```ts
// 点击地图
map.on('click', (evt) => {
  console.log('点击坐标：', evt.coordinate);  // EPSG 与 view 一致
});

// 鼠标移动（可用于 hover 高亮）
map.on('pointermove', (evt) => {
  // 做命中检测、高亮等
});

// 视图缩放变化
const view = map.getView();

const key = view.on('change:resolution', () => {
  console.log('zoom =', view.getZoom());
});
```

事件类型小表：

| 对象 | 事件名                | 含义                |
| ---- | --------------------- | ------------------- |
| Map  | `'click'`             | 地图点击            |
| Map  | `'pointermove'`       | 鼠标移动            |
| Map  | `'movestart'`         | 视图开始移动        |
| Map  | `'moveend'`           | 视图移动结束        |
| View | `'change:resolution'` | 分辨率/缩放级别变化 |

------

#### VectorSource：要素加载 / 增删



```ts
const source = vectorLayer.getSource();

// 要素添加
source.on('addfeature', (evt) => {
  console.log('新增要素：', evt.feature);
});

// 远程加载完成（GeoJSON 等）
source.on('featuresloadend', () => {
  console.log('要素加载完成');
});

// state 变为 ready（你之前用过）
source.on('change', () => {
  if (source.getState() === 'ready') {
    console.log('矢量数据加载完成，数量：', source.getFeatures().length);
  }
});
```

常见事件：

| 对象         | 事件名                | 含义             |
| ------------ | --------------------- | ---------------- |
| VectorSource | `'addfeature'`        | 添加 Feature     |
| VectorSource | `'removefeature'`     | 移除 Feature     |
| VectorSource | `'featuresloadstart'` | 开始加载远程要素 |
| VectorSource | `'featuresloadend'`   | 完成加载         |
| VectorSource | `'featuresloaderror'` | 加载出错         |

------

#### Interaction：Draw / Select 等



```ts
// Draw
draw.on('drawstart', (evt) => {
  console.log('开始绘制：', evt.feature);
});

draw.on('drawend', (evt) => {
  console.log('绘制完成：', evt.feature);
});

// Select
select.on('select', (evt) => {
  console.log('selected:', evt.selected);
  console.log('deselected:', evt.deselected);
});
```

常见交互事件：

| 交互类型  | 事件名                                | 含义          |
| --------- | ------------------------------------- | ------------- |
| Draw      | `'drawstart'`                         | 开始绘制      |
| Draw      | `'drawend'`                           | 完成绘制      |
| Select    | `'select'`                            | 选中/取消选中 |
| Modify    | `'modifystart'` / `'modifyend'`       | 修改开始/结束 |
| Translate | `'translatestart'` / `'translateend'` | 平移开始/结束 |
| Snap      | `'snap'`                              | 吸附事件      |

------

#### 推荐用法：组件销毁时统一解绑

在真实项目里，你可以把所有 `on` 返回的 key 存起来：



```ts
import { unByKey } from 'ol/Observable';

const keys: any[] = [];

keys.push(map.on('click', handler1));
keys.push(view.on('change:resolution', handler2));
// ...

// 销毁组件 / 页面时统一解绑
keys.forEach(unByKey);
```

------

### 小结

- 测量：
  - `getLength(geometry, { projection })` → 米；画线测距；
  - `getArea(geometry, { projection })` → 平方米；多边形面积。
- 事件：
  - `obj.on(type, handler)` 注册，返回 `key`；
  - `unByKey(key)` 取消；
  - Map/ View/ Source/ Interaction 全家桶都这么用







## ol-ext

https://viglino.github.io/ol-ext/

安装

```
pnpm install ol-ext
```



### 基本介绍

```js
第三方的、开源的 OpenLayers 扩展库

高级控件（Controls）：例如测距工具、图例、比例尺增强版、时间轴控件、多图层切换器、导航控件、鸟瞰图、打印控件等。
交互（Interactions）：例如绘制辅助线、多边形编辑、更复杂的选中、框选、捕捉等交互。
图层和渲染：扩展的图层类型，特殊渲染方式。
样式和符号库：自定义复杂符号、标注。
动画和动态效果：路径动画、移动要素动画等。
```



### 动画效果API

```js
1. ol.featureAnimation.Blink
效果：要素快速闪烁，透明度不断变化出现和消失。
用途：用于强调某个点或区域，吸引用户注意。
2. ol.featureAnimation.Bounce
效果：要素像球一样弹跳，有明显的上下跳动动画。
用途：模拟弹跳效果，增强要素的活跃感。
3. ol.featureAnimation.Drop
效果：要素从地图上方向下掉落，类似物体落地的感觉。
用途：体现要素生成或加载的过程，给人“落地生根”的感觉。
4. ol.featureAnimation.Fade
效果：要素缓慢地淡入或淡出，透明度平滑过渡。
用途：常用于要素出现或消失的平滑过渡。
5. ol.featureAnimation.None / ol.featureAnimation.Null
效果：无动画效果。
用途：作为占位或禁用动画时使用。
6. ol.featureAnimation.Path
效果：要素沿着指定路径运动，比如线形路径上的移动。
用途：表现要素沿轨迹移动，如车辆轨迹播放、巡航等。
7. ol.featureAnimation.Shake
效果：要素快速左右或上下颤抖抖动。
用途：用于提示错误或需要注意的要素，类似“抖动警告”。
8. ol.featureAnimation.Show
效果：要素由小变大或由隐藏变显现，类似“出现”动画。
用途：强调要素的显示过程。
9. ol.featureAnimation.Slide
效果：要素从屏幕一侧滑入或滑出。
用途：表现要素的进入或退出动画，增加流畅感。
10. ol.featureAnimation.Teleport
效果：要素瞬间跳跃到另一个位置，快速“传送”效果。
用途：表现快速移动或“瞬移”，适合快速状态切换。
11. ol.featureAnimation.Throw
效果：要素像被抛掷一样运动，有加速和抛物线轨迹的感觉。
用途：增强要素动态感，表现抛掷、飞行等动作。
12. ol.featureAnimation.Zoom
效果：要素从小到大放大，或从大到小缩小。
用途：用于强调、聚焦，表现要素的放大过程。
13. ol.featureAnimation.ZoomOut
效果：与 Zoom 相反，要素由大变小逐渐消失。
用途：表现要素渐远、缩小、淡出的效果。
```



## 可直接copy + 效果图

### 地图初始化

使用vite初始化项目

如果要从本地引入资源，需要使用打包平台打包ol平台的代码

```
pnpm init
pnpm install vite -D
pnpm create vite
Select a framework： Vanilla  // 标准框架，用原生
```

获取ol资源

```
pnpm install ol
```

html

```html
<style>
  body {
    margin: 0;
  }
  #map {
    width: 100vw;
    height: 100vh;
  }
</style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

main.js

```js
import Map from 'ol/Map.js'; // 引入Map类
import TileLayer from 'ol/layer/Tile.js'; // 引入TileLayer类
import View from 'ol/View.js'; // 引入View类
import OSM from 'ol/source/OSM.js'; // 引入OSM类
import 'ol/ol.css'; // 引入OpenLayers的CSS样式

import { XYZ } from "ol/source" 

const map1 = new Map({
  target: "map",  // 地图容器的id属性值
  layers: [
    new TileLayer({
      // source: new OSM()
      source: new XYZ({
        url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"  // 图层的资源定位符，定位具体的服务提供者
      })
    })
  ],
  view: new View({
    projection: "EPSG:4326", // 设置地图投影
    center: [114.25, 30.59],  // 经纬度定位
    zoom: 8, // 缩放等级
  })
})
```

### 视图

main.js

```js
import Map from 'ol/Map.js'
import TileLayer from "ol/layer/Tile"
import View from 'ol/View.js'
import OSM from 'ol/source/OSM.js'
import 'ol/ol.css'

const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 8, 
})
const map1 = new Map({
  target: "map",
  layers: [
    new TileLayer({
      source: new OSM()
    })
  ],
  view: view,
})

const Upbtn = document.querySelector('.up')
Upbtn.addEventListener('click', () => {
  let [x,y] = map1.getView().getCenter() // 获取视图中心点
  y += 0.1 // 向上移动0.1度
  map1.getView().setCenter([x, y])  // 设置新的中心点
})
....
const goTobtn = document.querySelector('.goTo')
goTobtn.addEventListener('click', () => {
  view.animate(  // animate是View的方法，改变视图时使用动画过渡
    {center: [113.27, 23.13]},
    {zoom: 12},
    {duration: 2000},
  )
})
```



html

```html
 <body>
  <div id="app">
    <div id="map"></div>
    <div>
      <button class="up">上移</button>
      <button class="down">下移</button>
      <button class="left">左移</button>
      <button class="right">右移</button>
      <button class="goTo">去到广州</button>
    </div>
  </div>
  <script type="module" src="/src/main.js"></script>
</body>
```

css

```css
<style>
  body {
    margin: 0;
  }
  #map {
    width: 100vw;
    height: 100vh;
  }
  .up {
    position: absolute;
    top: 10px;
    left: 60px;
  }
  .down {
    position: absolute;
    top: 50px;
    left: 60px;
  }
  .left {
    position: absolute;
    top: 30px;
    left: 30px;
  }
  .right {
    position: absolute;
    top: 30px;
    left: 100px;
  }
  .goTo {
    position: absolute;
    top: 30px;
    left: 150px;
  }
</style>
```





### 图层和数据源

main.js

```js
import Map from 'ol/Map.js'
import TileLayer from 'ol/layer/Tile.js'  // 瓦片图层类
import View from 'ol/View.js'
import OSM from 'ol/source/OSM.js'  // OSM瓦片数据源类
import XYZ from 'ol/source/XYZ.js'  // 瓦片数据源类

const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 8, 
})
// OSM瓦片图层
const osmLayer = new TileLayer({
  source: new OSM()
})
// 高德瓦片图层
const gaodeLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"  // 图层的资源定位符，定位具体的服务提供者
  })
})
// 高德影像图层
const gaodeImageLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=6&x={x}&y={y}&z={z}"
  })
})
// 高德文字标注图层
const gaodeTextLayer = new TileLayer({
  source: new XYZ({
    url: "http://webst02.is.autonavi.com/appmaptile?x={x}&y={y}&z={z}&lang=zh_cn&size=1&scale=1&style=8"
  })
})
// 高德矢量图层
const gaodevVectorLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=7&x={x}&y={y}&z={z}"
  })
})

// 天地图影像图层  	天地图key 4a050b56e21976c2bb53fec757797dc1
const tiandituImgLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/img_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=img&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})
// 天地图矢量图层
const tiandituVectorLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/vec_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=vec&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})
// 天地图矢量注记图层
const tiandituTextLayer = new TileLayer({
  source: new XYZ ({
    url: "http://t0.tianditu.gov.cn/cva_w/wmts?SERVICE=WMTS&REQUEST=GetTile&VERSION=1.0.0&LAYER=cva&STYLE=default&TILEMATRIXSET=w&FORMAT=tiles&TILEMATRIX={z}&TILEROW={y}&TILECOL={x}&tk=4a050b56e21976c2bb53fec757797dc1"
  })
})
const map1 = new Map({
  target: "map",
  layers: [gaodeLayer,gaodeImageLayer,gaodeTextLayer, gaodevVectorLayer], // 图层添加要按照顺序，后面的会盖在前面的
  view: view,
})

// 修改图层层级关系
const SateBtn = document.querySelector('.satellite')
SateBtn.addEventListener('click', () => {
  map1.setLayers([gaodeImageLayer,gaodeTextLayer])  // 每次切换都会触发内部的“移除-添加”流程。每个 TileLayer 都要重新注册事件，重新渲染，可能有轻微的性能损耗

  //ol/layer/Group 下 setZIndex方法也能做  不会重新初始化图层对象，已有的瓦片缓存也不会丢失
  //ol/layer/Group 下 setVisible方法也能做  只改变显示层级，不涉及图层对象的增删，几乎没有性能损耗
    // satelliteLayer.setZIndex(99);
    // textLayer.setZIndex(100);
    // gaodeLayer.setZIndex(101);
    // gaodeLayer.setVisible(true)
})

const VecBtn = document.querySelector('.vector')
VecBtn.addEventListener('click', () => {
  map1.setLayers([gaodevVectorLayer])
  //ol/layer/Group 下 setZIndex方法也能做
  //ol/layer/Group 下 setVisible方法也能做
})
```

html

点击按钮能切换图层

```html
<body>
  <div id="app">
    <div id="map"></div>
    <div>
      <button class="satellite">切换为卫星图层</button>
      <button class="vector">切换为矢量图层</button>
    </div>
  </div>
  <script type="module" src="/src/图层和数据源.js"></script>
</body>
```

css

```css
<style>
  body {
    margin: 0;
  }
  #map {
    width: 100vw;
    height: 100vh;
  }
  .satellite {
    position: absolute;
    top: 30px;
    left: 300px;
  }
  .vector {
    position: absolute;
    top: 30px;
    left: 600px;
  }
</style>
```



### 静态图片图层

main.js

```js
import Map from 'ol/Map.js'
import TileLayer from 'ol/layer/Tile.js'
import View from 'ol/View.js'

// https://openlayers.org/en/latest/apidoc/module-ol_source_ImageStatic-Static.html
import Static from 'ol/source/ImageStatic.js'; // 新增静态图片数据源类
import ImageLayer from 'ol/layer/Image.js' // 新增静态图片图层类



// 静态图片图层
let center = [114.25, 30.59]
const imageExtent = [center[0]-0.5, center[1]-0.5, center[0]+0.5, center[1]+0.5]
const imageLayer = new ImageLayer({
  source: new Static({
    url: "../public/vite.svg",
    imageExtent: imageExtent  // 图片的地理范围  [minX, minY, maxX, maxY]
  })
})

const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 8, 
})
const map1 = new Map({
  target: "map",
  layers: [tiandituVectorLayer,imageLayer], // 图层添加要按照顺序，后面的会盖在前面的
  view: view,
})
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="app">
    <div id="map"></div>
  </div>
  <script type="module" src="/src/静态图片图层.js"></script>
</body>
```





<u>map 和图层 都从上面找就完了，和下面main.js代码拼起来就能用</u>



### 矢量图层

实例化VectorLayer类 生成矢量图层

main.js

```js
import Map from 'ol/Map.js'
import TileLayer from 'ol/layer/Tile.js'
import View from 'ol/View.js'

import XYZ from 'ol/source/XYZ.js'  // 瓦片数据源类

import VectorLayer from 'ol/layer/Vector.js'; // 新增矢量图层类
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import GeoJSON from 'ol/format/GeoJSON.js'; // 新增GeoJSON格式类

import Style from 'ol/style/Style.js';  // 新增样式类
import Fill from 'ol/style/Fill.js'; // 新增填充样式类
import Stroke from 'ol/style/Stroke.js' // 新增描边样式类

const view = new View({
  projection: "EPSG:4326", 
  center: [114.25, 30.59],  
  zoom: 4, 
})

const map1 = new Map({
  target: "map",
  layers: [], // 图层添加要按照顺序，后面的会盖在前面的
  view: view,
})

// 创建一个矢量图层
const ChinaVectorLayer = new VectorLayer({
  source: new VectorSource({
    url: "https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json",
    format: new GeoJSON(), // 指定数据格式
  }),
  style: new Style({
    fill: new Fill({ // 填充样式
      color: 'rgba(255, 0, 0, 0.5)' // 半透明红色
    }),
    stroke: new Stroke() // 描边样式
  })
})
map1.addLayer(ChinaVectorLayer)

// source中加载资源是异步操作，有时需要监听加载完毕后执行回调操作
ChinaVectorLayer.getSource().on('change', function(e) {
  const features = ChinaVectorLayer.getSource().getFeatures()
  if (ChinaVectorLayer.getSource().getState() === 'ready') {
    console.log('矢量数据加载完成，可以在这里执行后续操作');
    console.log(features.length);
  }
});
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/矢量图层.js"></script>
</body>
```

![image-20250905173024825](./assets/image-20250905173024825-1796173587062-1.png)





#### 要素绘制 Feature

实例化Feature类绘制要素

#### 点要素

在空的矢量图层中，在点击处添加点要素

每个点的样式添加Icon,并且在文本中显示坐标

main.js

```js
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import Feature from 'ol/Feature.js'; // Feature类
import Point from 'ol/geom/Point.js';


import Icon from 'ol/style/Icon.js';
import Text from 'ol/style/Text.js';

import Style from 'ol/style/Style.js'; // Style类 
import Fill from 'ol/style/Fill.js';


// 创建一个空矢量图层
const markerLayer = new VectorLayer({
  source: new VectorSource()
})
map1.addLayer(markerLayer)

map1.on("click", e => { // 监听点击事件
  // 定义一个Icon样式
  const style = new Style({
    image: new Icon({
      src: "/401位置.png",
      scale: 0.2, // 根据需要调整缩放比例
      anchor: [0.5, 1], // 锚点设置在图标底部中心 anchor[0]控制左右 anchor[1]控制上下
    }),
    text: new Text({  // 文本在样式类中，
      text: '点击位置',
      font: '10px Calibri,sans-serif',
      fill: new Fill({
        color: 'orange'
      })
    })
  })

  // 创建一个点要素
  const point = new Feature({
    geometry: new Point(e.coordinate)
  })

  point.setStyle(style); // 设置要素的样式

  // 将要素添加到矢量图层的源中
  markerLayer.getSource().addFeature(point);
})
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

![GIF 2025-09-05 17-25-58](./assets/GIF 2025-09-05 17-25-58-1796173607492-3.gif)





#### 线要素

正确构建 LineString 几何对象

将几何体包装成 Feature（要素）

将素放进数据源 VectorSource

```js
// 线要素绘制
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import LineString from 'ol/geom/LineString.js';
import Feature from 'ol/Feature.js'; // Feature类

import Style from 'ol/style/Style.js'; // Style类
import Stroke from 'ol/style/Stroke.js';
// 画一条从武汉到北京的线
const line = new Feature({ // 将几何体包装成 Feature（要素）
  geometry: new LineString([  // 正确构建 LineString 几何对象
    [114.31, 30.52], [116.40, 39.90]
  ])
});
const VectorLineLayer =  new VectorLayer({
  source: new VectorSource({ 
    features: [line]  // 将素放进数据源 VectorSource
  }),
  style: new Style({  // 为矢量图层中的矢量要素添加样式
    stroke: new Stroke({
      color: 'red',
      width: 2
    })
  })
})
map1.addLayer(VectorLineLayer)
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

![image-20250905172445059](./assets/image-20250905172445059-1796173641654-5.png)



##### 例子

html同上

监听地图点击事件，获取点击坐标

创建点要素，叠加样式（icon和文本）

创建矢量图层 VectorLayer 并添加要素

判断是否已点击两次，根据两点连线，绘制线要素

```js
// 点击两个点，画线,显示点经纬度，还有icon
import VectorLayer from 'ol/layer/Vector.js' // 新增矢量层类
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import LineString from 'ol/geom/LineString.js';
import Feature from 'ol/Feature.js'; // Feature类
import Point from 'ol/geom/Point.js';

import Style from 'ol/style/Style.js'; // Style类
import Stroke from 'ol/style/Stroke.js';
import Fill from 'ol/style/Fill.js';

import Icon from 'ol/style/Icon.js';
import Text from 'ol/style/Text.js';

let arr = []

map1.on("click", e => {
  let lastCoordinate = e.coordinate;
  e.coordinate[0] = e.coordinate[0].toFixed(2); // 保留两位小数
  e.coordinate[1] = e.coordinate[1].toFixed(2);
  arr.push(lastCoordinate);

  const point = new Feature({
    geometry: new Point(arr[arr.length - 1])
  })
  point.setStyle(new Style({
    image: new Icon({
      src: "/401位置.png",
      scale: 0.2 // 根据需要调整缩放比例
    }),
    text: new Text({
      text: `${arr[arr.length - 1]}`,  // 文本内容
      offsetY: 20, // 正值向下偏移
      fill: new Fill({
        color: 'orange'
      })
    })
  }))

  const VectorLineLayer =  new VectorLayer({
    source: new VectorSource({
      features: [point]
    }),
    style: new Style({
      stroke: new Stroke({
        color: 'red',
        width: 2
      })
    })
  })
  map1.addLayer(VectorLineLayer);

  if (arr.length >= 2) { // 点击两次及以上,收集到足够的数据后，用数组中的最后两个坐标画线
    const line = new Feature({
      geometry: new LineString([arr[arr.length - 2], arr[arr.length - 1]])
    })
    VectorLineLayer.getSource().addFeature(line);  // 将线要素添加到图层数据源中
  }

})
```

![GIF 2025-09-05 17-17-58](./assets/GIF 2025-09-05 17-17-58-1796173656837-7.gif)



#### 圆形要素

main.js

```js
// 在地图上创建圆形要素
import VectorLayer from 'ol/layer/Vector.js' // 新增矢量层类
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import Feature from 'ol/Feature.js'; // Feature类
import Circle from 'ol/geom/Circle.js';

const circleFeature = new Feature({
  geometry: new Circle(
    [114.25, 30.59], 5 // 圆心坐标，半径（单位：米）
  )
})
// 创建一个矢量图层来显示圆形要素
const circleFeatureLayer = new VectorLayer({
  source: new VectorSource({})
})
map1.addLayer(circleFeatureLayer) // 将圆形图层添加到地图上
circleFeatureLayer.getSource().addFeature(circleFeature) // 将圆形要素添加到图层的数据源中
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

<img src="./assets/image-20250905170808079-1796173665519-9.png" alt="image-20250905170808079" style="zoom:80%;" />

#### 多边形

在地图上绘制多边形 这里选三角形

main.js

```js
import VectorLayer from 'ol/layer/Vector.js' // 新增矢量层类
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import Feature from 'ol/Feature.js'; // Feature类
import Polygon from 'ol/geom/Polygon.js';
import Style from 'ol/style/Style.js'; // Style类
import Fill from 'ol/style/Fill.js';


const triangleFeature = new Feature({
  geometry: new Polygon([[
    [114.25, 35.59],
    [124.26, 25.60],
    [104.27, 25.59],
    [114.25, 35.59]  // 三角形最后要添加一个坐标，与第一个坐标闭合
  ]]),
  style: new Style({
    fill: new Fill({
      color: 'rgba(255, 0, 0, 0.5)' // 半透明红色填充
    })
  })
})
// 创建一个矢量图层来显示多边形要素
const triangleFeatureLayer = new VectorLayer({
  source: new VectorSource({})
})
map1.addLayer(triangleFeatureLayer)
triangleFeatureLayer.getSource().addFeature(triangleFeature) // 将多边形要素添加到图层的数据源中
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

<img src="./assets/image-20250905170622592-1796173683141-11.png" alt="image-20250905170622592" style="zoom:80%;" />



### 交互 & 覆盖物

#### 绘图交互 draw

创建用于存放绘制要素的矢量图层

通过 `map1.addLayer(drawLayer)` 把绘制图层添加到地图上。

创建并配置交互对象 new Draw

使用 `map1.addInteraction(draw)` 把绘制交互添加到地图。

main.js

```js
创建用于存放绘制要素的矢量图层


// 交互，在地图上draw 绘图交互
import Vector from 'ol/layer/Vector.js'; // 新增矢量层类
import VectorSource from 'ol/source/Vector.js'; // 新增矢量数据源类
import Style from 'ol/style/Style.js'; // Style类
import Stroke from 'ol/style/Stroke.js';

// 创建一个空矢量图层，用来放置交互绘制的要素
const drawLayer = new Vector({
  source: new VectorSource(),
  style: new Style({  // 设置图层中要素的样式
    stroke: new Stroke({
      color: 'blue',
      width: 2
    })
  })
})
map1.addLayer(drawLayer)

// 创建一个draw交互
import Draw from 'ol/interaction/Draw.js';
const draw = new Draw({
  type: 'LineString', // 交互绘制的类型 geom下的geometry对应的 'Point' | 'LineString' | 'Polygon' | 'Circle' | 'Box' | 'Sphere'
  source: drawLayer.getSource(), // 指定绘制的要素放置到哪个图层的数据源中
  //freehand: true, // 像画笔一样随意作画
})
map1.addInteraction(draw) // 添加交互到地图上
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

<img src="./assets/GIF 2025-09-05 17-03-39-1796173716666-13.gif" alt="GIF 2025-09-05 17-03-39" style="zoom:80%;" />



#### 选择交互 select+ 覆盖物

1. 加载省级GeoJSON矢量数据并显示在地图上
   - 创建矢量图层，指定GeoJSON数据源并添加到地图。
2. 添加选择交互并自定义选中样式
   - 创建Select交互，设置选中矢量要素(feature)样式为高亮填充和描边。
3. 将选择方式改为鼠标悬停
   - 设置Select的condition为`pointerMove`，实现悬停高亮而非点击。
4. 创建覆盖物（Overlay）用于展示选中要素信息
   - 使用Overlay关联自定义HTML元素，并添加到地图。
5. 监听交互事件，动态显示要素属性
   - 监听select事件，提取选中要素属性（如adcode、name、level），并在覆盖物中展示，同时根据选中状态更新覆盖物位置或隐藏。

main.js

```js
// 选择交互 + 覆盖物
// 定义一个矢量图层，设置要素为中国各省，GeoJSON格式
// import VectorLayer from 'ol/layer/Vector.js'
import VectorSource from 'ol/source/Vector'
import GeoJSON from 'ol/format/GeoJSON'
const ChinaVectorLayer = new VectorLayer({
  source: new VectorSource({
    url: "https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json",
    format: new GeoJSON(), // 指定数据格式
  })
})
map1.addLayer(ChinaVectorLayer)

// 创建一个select交互 
import Select from 'ol/interaction/Select.js'
const select = new Select() // 默认是点击选中
map1.addInteraction(select) // 添加交互到地图上

// 设置选中要素的样式
import { Fill, Stroke } from 'ol/style.js'
import Style from 'ol/style/Style.js'
const newStyle = new Style({
  fill: new Fill({
    color: 'rgba(33, 150, 243, 0.5)'
  }),
  stroke: new Stroke({
    color: 'rgba(13, 71, 161, 0.5)',
    width: 2
  })
})
select.style_ = newStyle // 设置选中要素的样式

import { pointerMove } from 'ol/events/condition.js' // 鼠标移动事件
select.condition_ = pointerMove // 设置为鼠标悬停选中

// 创建一个覆盖物overlay
import Overlay from 'ol/Overlay.js'
const overlay = new Overlay({ // 创建一个覆盖物
  element: document.querySelector('.overlay'), // 关联HTML中的div.overlay
})
map1.addOverlay(overlay) // 添加覆盖物到地图上

// 监听select交互的select事件
select.on('select', e => {
  // console.log(e)
  if (e.selected.length > 0) {
    let coordinate = e.selected[0].values_.center // 获取选中要素的中心经纬度
    overlay.setPosition(coordinate) // 设置覆盖物位置
    // 获取选中要素的信息
    let adcode = e.selected[0].values_.adcode
    let name = e.selected[0].values_.name
    let level = e.selected[0].values_.level
    // 设置覆盖物内容
    document.querySelector('.overlay').innerHTML =`
      <p>adcode:${adcode}</p>
      <p>name:${name}</p>
      <p>level:${level}</p>
    `
  } else {
    overlay.setPosition(undefined) // 取消覆盖物位置
  }
})
```

html

```html
  <style>
    body {
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
    .overlay {
      position: absolute;
      background-color: rgba(255, 255, 255, 0.8);
      border-radius: 10%;
      padding: 4px;
      box-shadow: 0px 1px 5px rgba(0, 0, 0, 0.3);
    }
    .overlay p {
      margin: 1px 5px;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <!-- openlayers 上的覆盖物-->
  <div class="overlay"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

![GIF 2025-09-05 16-59-22](./assets/GIF 2025-09-05 16-59-22-1796173892388-15.gif)



#### draw / select 测距功能实现

面积周长测量的实现

1. 创建并添加矢量图层
   - 使用 `VectorLayer` 和 `VectorSource` 加载 GeoJSON 矢量数据（中国行政区划边界）。
   - 添加到地图实例中。
2. 添加鼠标悬停的选择交互
   - 使用 `ol/interaction/Select` 并设置条件为 `pointerMove`（鼠标移动悬停触发）。
   - 将选择交互添加到地图。
3. 创建Overlay覆盖物用于显示测量结果
   - 使用 `ol/Overlay` 绑定页面上预定义的 DOM 元素（class为`.overlay`）。
   - 添加到地图。
4. 监听选择事件
   - 当用户鼠标悬停（选中）某个要素时，获取该要素的几何信息。
   - 调用 `getLength` 计算周长（单位：米），除以1000转为公里。
   - 调用 `getArea` 计算面积（单位：平方米），除以千万转成“万平方千米”。
   - 设置 Overlay 显示位置为要素中心，更新测量结果内容。
   - 当无要素选中时，隐藏 Overlay。



直线测距功能的实现

1. 创建矢量图层用于存储绘制内容
   - 新建空 `VectorLayer` 和 `VectorSource`，并指定样式（红色线条）。
   - 添加到地图。
2. 添加绘制交互
   - 使用 `ol/interaction/Draw`，类型为 `'LineString'`，并指定存入上面创建的 `VectorSource`。
   - 添加到地图。
3. 创建Overlay覆盖物用于显示测距结果
   - 使用 `ol/Overlay` 绑定页面上预定义 DOM 元素（class为`.overlay-draw`）。
   - 添加到地图。
4. 监听绘制结束事件
   - 绘制完成后触发 `drawend` 事件。
   - 使用 `getLength` 计算绘制线的长度（单位：米），除以1000转为公里。
   - 获取线的终点坐标，设置 Overlay 显示位置。
   - 更新测距结果的文字内容。
   - 删除之前绘制的要素，保证图层中只存在当前绘制的折线。



main.js

```js
// 新建一个地图实例
import Map from 'ol/Map.js';
import View from 'ol/View.js';
import TileLayer from 'ol/layer/Tile';

const map = new Map({
  target: 'map',
  layers:[],
  view: new View({
    center: [114.25, 30.59],
    zoom: 4,
    projection: 'EPSG:4326' // 墨卡托投影
  })
})

// 第三方图层
// 高德影像图层
import XYZ from 'ol/source/XYZ.js';
const gaodeImageLayer = new TileLayer({
  source: new XYZ({
    url: "http://wprd0{1-4}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&style=6&x={x}&y={y}&z={z}"
  })
})
map.addLayer(gaodeImageLayer);


import VectorLayer from 'ol/layer/Vector.js';
import VectorSource from 'ol/source/Vector.js'; // 矢量数据源
import GeoJSON from 'ol/format/GeoJSON.js'; // 数据格式
import Style from 'ol/style/Style';
// 自定义矢量图层
const VectorChinaLayer = new VectorLayer({
  source: new VectorSource({
    url: 'https://geo.datav.aliyun.com/areas_v3/bound/100000_full.json',
    format: new GeoJSON(), // 数据格式
  }),
})
map.addLayer(VectorChinaLayer);




// 添加鼠标悬停的select交互
import Select from 'ol/interaction/Select.js';
import { pointerMove } from 'ol/events/condition';
const select = new Select({
  condition: pointerMove,
})
map.addInteraction(select);

// 创建一个覆盖物 overlay
import Overlay from 'ol/Overlay.js';
const overlay = new Overlay({
  element: document.querySelector('.overlay')
})
map.addOverlay(overlay);

// 监听select事件 计算选中元素的周长和面积
import { getArea, getLength } from 'ol/sphere.js';
select.on('select', e => {
  // console.log(e)
  if (e.selected.length > 0) {
    // 获取选中要素的周长
    const feature = e.selected[0];
    const geometry = e.selected[0].values_.geometry // 等同于const geometry = feature.getGeometry();
    let length = getLength(geometry, { projection: 'EPSG:4326' });
    length = length/1000
    let area = getArea(geometry, { projection: 'EPSG:4326' })
    area = area/(1000*1000*10000)

    // 将结果显示在页面上
    overlay.setPosition(feature.values_.center); // 将overlay位置设置为要素的中心点
    document.querySelector('.overlay').innerHTML = `
      <p>周长：${length.toFixed(2)} 千米</p>
      <p>面积：${area.toFixed(2)} 万平方千米</p>
    `

  } else {
    overlay.setPosition(undefined); // 隐藏overlay
    
  }
})





// 绘制直线测距
// 配置draw对象 绘制的geom是LineString
import Draw from 'ol/interaction/Draw.js';
import Stroke from 'ol/style/Stroke';
// 创建一个空矢量图层，用来放置绘制的矢量几何元素
const drawLayer = new VectorLayer({
  source: new VectorSource(),
  style: new Style({
    stroke: new Stroke({
      color: 'red',
      width: 2
    })
  })
})
map.addLayer(drawLayer);
// 创建一个draw
const draw = new Draw({
  type: 'LineString',
  source: drawLayer.getSource(),
})
map.addInteraction(draw);
// 创建一个overlay 用来显示测量结果
const drawOverlay = new Overlay({
  element: document.querySelector('.overlay-draw')
})
map.addOverlay(drawOverlay)
// 监听draw的drawend事件
draw.on('drawend', e => {
  // console.log(e)
  
  // 计算线的长度
  let length = getLength(e.feature.getGeometry(), { projection: 'EPSG:4326' });
  length = length / 1000;

  // 获取绘制的几何对象末端端点位置
  const coordinates = e.feature.getGeometry().getCoordinates()[1];

  // 将结果显示到页面上
  drawOverlay.setPosition(coordinates)
  document.querySelector('.overlay-draw').innerHTML = `长度：${length.toFixed(2)} 千米`

  // 绘制完成后删除前面那个要素
  if (drawLayer.getSource().getFeatures().length > 0) { // 说明已经绘制过了
    drawLayer.getSource().removeFeature(drawLayer.getSource().getFeatures()[0]) // 删除第一个要素
  }
  
})



// 设置按钮切换交互
const btnSelect = document.querySelector('.btn-select');
const btnDraw = document.querySelector('.btn-draw');
btnSelect.addEventListener('click', () => {
  map.removeInteraction(draw); // 移除绘制交互
  map.addInteraction(select); // 添加悬停交互
  
  drawLayer.getSource().clear(); // 清空绘制图层要素

  // 切回悬停模式时主动清空测距 drawOverlay 位置与内容
  drawOverlay.setPosition(undefined); // 隐藏overlay

  document.querySelector('.overlay-draw').style.display = 'none'; // 隐藏测距结果
  document.querySelector('.overlay').style.display = 'block'; // 显示测量结果
})
btnDraw.addEventListener('click', () => {
  map.removeInteraction(select); // 移除悬停交互
  map.addInteraction(draw); // 添加绘制交互
  document.querySelector('.overlay').style.display = 'none'; // 隐藏测量结果
  document.querySelector('.overlay-draw').style.display = 'block'; // 显示测距结果
})

// 默认启动悬停交互
map.removeInteraction(draw); // 移除绘制交互

```

html

```html
<body>
  <div id="map"></div>
  <div class="overlay"></div>
  <div class="overlay-draw"></div>

  <button class="btn-select">切换为交互测距</button>
  <button class="btn-draw">切换为绘制直线测距</button>
  
  <script type="module" src="/src/main.js"></script>
</body>
```

css

```css
<style>
  #map {
    width: 100vw;
    height: 100vh;
  }
  .overlay, .overlay-draw {
    position: absolute;
    z-index: 1000;
    width: 200px;
    background-color: rgba(0, 0, 0, 0.5);
    color: white;
    border-radius: 8px;
    padding: 10px;
  }
  .btn-select,.btn-draw {
    position: absolute;
    z-index: 1000;
  }
  .btn-select {
    top: 20px;
    left: 200px;
  }
  .btn-draw {
    top: 60px;
    left: 200px;
  }
</style>
```

![GIF 2025-09-08 11-34-55](./assets/GIF 2025-09-08 11-34-55-1796173962982-17.gif)





### 热力图

- `Heatmap` 继承自 `BaseVectorLayer`
- `VectorLayer` 也继承自 `BaseVectorLayer`

热力图实现关键代码片段

```js
//创建20个武汉市景点的经纬度坐标
const points = [
  { name: "黄鹤楼", coords: [114.3162, 30.5278] },
  { name: "武汉博物馆", coords: [114.288, 30.547] },
  { name: "武汉大学", coords: [114.366, 30.538] },
  { name: "汉口里", coords: [114.294, 30.581] },
  { name: "武汉园博园", coords: [114.406, 30.485] },
  { name: "武汉长江大桥", coords: [114.284, 30.586] },
  { name: "江汉路步行街", coords: [114.287, 30.583] },
  { name: "武汉汉正街", coords: [114.273, 30.59] },
  { name: "东湖绿道", coords: [114.387, 30.532] },
  { name: "武汉科技馆", coords: [114.295, 30.55] },
  { name: "归元寺", coords: [114.304, 30.539] },
  { name: "武汉汉口北", coords: [114.296, 30.615] },
  { name: "武汉体育中心", coords: [114.323, 30.566] },
  { name: "武汉江滩", coords: [114.277, 30.546] },
  { name: "武汉植物园", coords: [114.395, 30.493] },
  { name: "武汉汉阳造", coords: [114.254, 30.541] },
  { name: "武汉儿童医院", coords: [114.313, 30.563] },
  { name: "黄鹤楼公园", coords: [114.354, 30.527] },
  { name: "武汉科学技术博物馆", coords: [114.298, 30.547] },
  { name: "武汉盛世华庭", coords: [114.36, 30.57] },
  { name: "武汉国际博览中心", coords: [114.359, 30.571] },
];


// 热力图
// points数组转换为点要素数组
import Feature from 'ol/Feature.js';
import Point from 'ol/geom/Point.js';
// 创建一个点要素数组
const pointFeatures = points.map(item => {
  const feature = new Feature({
    geometry: new Point(item.coords),
    name: item.name,
  })
  return feature;
})

// 创建热力图层
import Heatmap from 'ol/layer/Heatmap.js'; // 热力图图层
import VectorSource from 'ol/source/Vector.js'; // 矢量数据源
const heatmapLayer = new Heatmap({
  source: new VectorSource({
    features: pointFeatures
  })
})
map.addLayer(heatmapLayer);
```

![GIF 2025-09-08 20-41-53](./assets/GIF 2025-09-08 20-41-53-1796173984724-19.gif)





### 聚合图层

聚合图层仍然是矢量图层

实现步骤：

```
构造一组可被 OpenLayers 识别和聚合的点要素。

先用 VectorSource 把点放进去
再用 Cluster 包装这个 VectorSource，实现聚合
最终在 VectorLayer 上使用 Cluster，显示聚合结果
```



```js
//创建20个武汉市景点的经纬度坐标
const points = [
  { name: "黄鹤楼", coords: [114.3162, 30.5278] },
  { name: "武汉博物馆", coords: [114.288, 30.547] },
  { name: "武汉大学", coords: [114.366, 30.538] },
  { name: "汉口里", coords: [114.294, 30.581] },
  { name: "武汉园博园", coords: [114.406, 30.485] },
  { name: "武汉长江大桥", coords: [114.284, 30.586] },
  { name: "江汉路步行街", coords: [114.287, 30.583] },
  { name: "武汉汉正街", coords: [114.273, 30.59] },
  { name: "东湖绿道", coords: [114.387, 30.532] },
  { name: "武汉科技馆", coords: [114.295, 30.55] },
  { name: "归元寺", coords: [114.304, 30.539] },
  { name: "武汉汉口北", coords: [114.296, 30.615] },
  { name: "武汉体育中心", coords: [114.323, 30.566] },
  { name: "武汉江滩", coords: [114.277, 30.546] },
  { name: "武汉植物园", coords: [114.395, 30.493] },
  { name: "武汉汉阳造", coords: [114.254, 30.541] },
  { name: "武汉儿童医院", coords: [114.313, 30.563] },
  { name: "黄鹤楼公园", coords: [114.354, 30.527] },
  { name: "武汉科学技术博物馆", coords: [114.298, 30.547] },
  { name: "武汉盛世华庭", coords: [114.36, 30.57] },
  { name: "武汉国际博览中心", coords: [114.359, 30.571] },
];



// 聚合图层
// points数组转换为点要素数组
import Feature from 'ol/Feature.js';
import Point from 'ol/geom/Point.js';
// 创建一个点要素数组
const pointsFeatures = points.map(item => {
  const feature = new Feature({
    geometry: new Point(item.coords),
    name: item.name,
  })
  return feature;
})



// import TileLayer from 'ol/layer/Tile'; 聚合图层仍然是矢量图层
// https://openlayers.org/en/latest/apidoc/module-ol_source_Cluster-Cluster.html
import Cluster from 'ol/source/Cluster.js'; // 引入聚类矢量数据源
import VectorSource from 'ol/source/Vector'; // 引入矢量数据源 聚类矢量数据源的source需要一个矢量数据源 	VectorSource<FeatureType>
const clusterSource = new Cluster({  // 创建一个聚合矢量数据源
  source: new VectorSource({
    features: pointsFeatures
  }),
})



import VectorLayer from 'ol/layer/Vector.js'; // 矢量图层
import { Icon, Style } from 'ol/style.js'; // 样式
import CircleStyle from 'ol/style/Circle'; // 圆圈样式
import Fill from 'ol/style/Fill.js'; // 填充样式
import Text from 'ol/style/Text.js'; // 文字样式
// 创建一个聚合图层
const clusterLayer = new VectorLayer({
  source: clusterSource,
  style: function(features) { // features是一个数组，数组里是聚合后的点要素
    const size = features.values_.features.length; // 聚合后点要素的个数   相当于const size = features.get('features').length;
    // 如果没有聚合在一起，就显示要给置顶的Icon
    if (size === 1) {
      return new Style({
        image: new Icon({
          src: '/地点.png',
          scale: 0.2,
        })
      })
    } else { // 如果聚合在一起，就显示一个圆圈，圆圈里显示聚合的个数
      return new Style({
        image: new CircleStyle({ // 圆圈样式
          radius: 15,
          fill: new Fill({ color: '#3399CC' }),
        }),
        text: new Text({ // 文字样式
          text: size.toString(), // 聚合的个数
          // fill: new Fill({ color: '#fff' }),
        })
      })
    }
  }
})
map.addLayer(clusterLayer)
```

![GIF 2025-09-08 21-02-03](./assets/GIF 2025-09-08 21-02-03-1796174000600-21.gif)





#### 聚合+ol-ext实现聚合动画

仅仅把上面创建聚合图层的代码进行修改

原来代码

```js
// 创建一个聚合图层
const clusterLayer = new VectorLayer({
  source: clusterSource,
  style: function(features) { ... }
})
map.addLayer(clusterLayer)
```



改为动态聚合图层

1. 引入 AnimatedCluster
2. 用 AnimatedCluster 替换原来的 VectorLayer

```
可调参数:
    distance / minDistance: 控制聚合敏感度
    animationDuration: 动画时长
    animationMethod: 使用 ol/easing 的 easeOut / easeIn / linear 等
```

代码

```js
// 改为动态聚合图层
import AnimatedCluster from 'ol-ext/layer/AnimatedCluster.js'; // 引入动态聚合图层
import { easeOut } from 'ol/easing';
const clusterLayer = new AnimatedCluster({
  source: clusterSource,
  animationduration: 700, // 动画持续时间
  animationEasing: easeOut, // 动画缓动函数
  style: function(features) { ... }
})
map.addLayer(clusterLayer);
```

<img src="./assets/GIF 2025-09-08 21-52-39-1796174027071-23.gif" alt="GIF 2025-09-08 21-52-39" style="zoom:80%;" />





### 路径动画

当动画结束时，点击地图再次生成一遍动画

```js
const points = [
  { name: "黄鹤楼", coords: [114.3162, 30.5278] },
  { name: "武汉博物馆", coords: [114.288, 30.547] },
  { name: "武汉大学", coords: [114.366, 30.538] },
  { name: "汉口里", coords: [114.294, 30.581] },
  { name: "武汉园博园", coords: [114.406, 30.485] },
  { name: "武汉长江大桥", coords: [114.284, 30.586] },
  { name: "江汉路步行街", coords: [114.287, 30.583] },
  { name: "武汉汉正街", coords: [114.273, 30.59] },
  { name: "东湖绿道", coords: [114.387, 30.532] },
  { name: "武汉科技馆", coords: [114.295, 30.55] },
  { name: "归元寺", coords: [114.304, 30.539] },
  { name: "武汉汉口北", coords: [114.296, 30.615] },
  { name: "武汉体育中心", coords: [114.323, 30.566] },
  { name: "武汉江滩", coords: [114.277, 30.546] },
  { name: "武汉植物园", coords: [114.395, 30.493] },
  { name: "武汉汉阳造", coords: [114.254, 30.541] },
  { name: "武汉儿童医院", coords: [114.313, 30.563] },
  { name: "黄鹤楼公园", coords: [114.354, 30.527] },
  { name: "武汉科学技术博物馆", coords: [114.298, 30.547] },
  { name: "武汉盛世华庭", coords: [114.36, 30.57] },
  { name: "武汉国际博览中心", coords: [114.359, 30.571] },
];





// 实现路径动画效果
import Feature from 'ol/Feature.js'
import { LineString } from 'ol/geom';
// 创建一个线要素
const lineFeature = new Feature({  
  geometry: new LineString(points.map(item => item.coords))
})

import VectorLayer from 'ol/layer/Vector';
import VectorSource from 'ol/source/Vector';
import { Stroke, Style } from 'ol/style.js';
// 创建一个矢量图层，显示这条线
const lineLayer = new VectorLayer({
  source: new VectorSource({
    features: [lineFeature]
  }),
  style: new Style({
    stroke: new Stroke({
      color: 'blue',
      width: 2,
    })
  })
})
map.addLayer(lineLayer)

// 在线段端点创建一个点元素，让其从线段一端运动到另一端
import Point from 'ol/geom/Point.js';
import Icon from 'ol/style/Icon.js';
const pointFeatures = new Feature({
  geometry: new Point(points[0].coords),
})
// 给pointFeatures设置样式
pointFeatures.setStyle(new Style({
  image: new Icon({
    src: '/地点.png',
    scale: 0.1,
  })
}))
lineLayer.getSource().addFeature(pointFeatures) // 将点要素添加到线图层上

// 监听地图点击事件 点击时，让该点从线段一端运动到另一端
import Path from 'ol-ext/featureanimation/Path.js'; // 引入路径动画函数
let animating = false; // 定义一个变量，表示是否正在执行动画

map.on('click', e => {
  console.log('点击了地图')
  if (animating) return // 如果正在执行动画，就返回
  animating = true // 设置为正在执行动画
    
    
   
  // 触发路径动画
  lineLayer.animateFeature(
    pointFeatures,
    new Path({
      path: lineFeature.getGeometry(), // 让点沿着这条线运动
      duration: 4000, // 动画持续时间 毫秒
      // repeat: true, // 是否重复
      // reverse: true, // 是否反向
      // easing: easeOut, // 动画缓动函数
      // speed: 1, // 速度 每毫秒移动多少个单位的地图坐标
    }),
  )
    
    
  
  lineLayer.on('animationend', e => { // 监听动画结束事件
    if (e.feature === pointFeatures) {
      animating = false;
      console.log('动画结束了');
    }
  });
})
```

实现机制

```js
1.animateFeature 方法的作用
    这是 ol-ext 扩展库中为 VectorLayer 添加的动画接口。
    作用是：在给定的图层上，对指定的要素（feature）应用某种动画效果。

2.实现路径动画的关键是调用了 lineLayer.animateFeature 方法

3.调用 lineLayer.animateFeature(pointFeatures, pathAnimation)：

4.Path 动画对象
Path 是 ol-ext/featureanimation/Path.js 中定义的动画类。
    它接收一个 path 参数（这里是线要素的几何 LineString），控制点要素沿这条路径运动。
    主要参数：
        path: 运动轨迹，这里是多段线的几何对象。
        duration: 动画持续时间（毫秒）。
        其它参数如 repeat（是否循环）、reverse（是否反向运动）、easing（缓动函数）等可用于控制动画效果。
```

实现效果

![GIF 2025-09-08 22-11-27](./assets/GIF 2025-09-08 22-11-27-1796174051111-25.gif)



