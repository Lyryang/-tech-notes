















# mapbox

```
我感觉mapbox和openlayers很不一样，虽然同样是通过面向对象的方式写的
比如通过new mapboxgl.Map创建一个地图，有个container用来指定地图容器，projection，zoom指定投影和缩放等级，当projection: 'globe'时，又能增加三维视角，所以又有了方向角，比如bearing，但式没有像openlayers有专门的view类
mapbox的图层很奇怪，好像把图层或者数据源(说内容或许更加贴切)全部塞进了map对象的style属性里了，比如直接用网站给的url地址就能直接加载处一个融合了非常多图层的"style",同样的，通过setStyle可以设置地图的内容，通过getCenter获取中心点，不断调整中心点可以让地球自转，
mapbox加载第三方数据要做style属性里定义就很明显了，在style属性值的sources属性值里添加一个对象，对象属性之一就是数据源名称，数据源名称里又来个对象，要通过type定义类型，tiles:放栅格瓦片URL地址，然后style居然是在style中定义的，和source平级，不过source要放到layers中的source属性中才行


但是后面添加Geojson1数据的时候，又能直接在地图上通过addSource添加数据源，addLayer方法添加图层，前面添加的数据源同时放到addLayer图层对象参数的source属性中，图层对象又通过paint设置可见属性，通过layout设置布局属性，mapbox好像并不区分栅格或者矢量图层，好像是根据使用的数据源不同来区分，
比如type: 'raster'，使用的数据源是个图片type: 'image'， 
type: 'fill'type: 'line'填充和描边图层使用的是geojson数据，,，这里打点添加Icon还需要先在地图上通过loadImage方法把图片加载出来，然后layout中才能使用，也对应了专门的 type: 'symbol',符号图层，

数据源的类型也有好多，目前就看到 type: 'geojson'type: 'image',数据源里面还有个data属性，对应属性值对象中也有类型，目前就看见一个type: 'FeatureCollection', // 要素集合，能用getSource('pointMark').pointMarkSource._data方法获取data属性。能往里面的features属性数组中添加要素，这样就能在地图上显示很多要素，不过比openlayers麻烦多了，

而且mapbox要素设置很坑，只能给整个图层设置，必须通过setPaintProperty创建表达式，才能在交互的时候更改样式
感觉在mapbox里面，style和layer并没有什么严格的层级关系，当然，source还是在layer里面的
```























## 安装

```
pnpm install --save mapbox-gl

pnpm install @turf/turf
turf.js中转 点线面 通常对应的是 一维 二维 三维 数组

 没法给单个要素设置样式，只能给整个图层设置，可以通过表达式在交互的时候更改样式  Mapbox GL jS文档详见Styling layers with expressions
 
 
绘图插件
用于 Mapbox GL JS 地图的交互式绘图插件。
https://www.npmjs.com/package/@mapbox/mapbox-gl-draw
pnpm install @mapbox/mapbox-gl-draw

官网文档
https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-draw/
pnpm install @mapbox/mapbox-gl-directions   //根据绘图控件猜的，npm没有给安装途径

导航插件
安装https://github.com/mapbox/mapbox-gl-directions
https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-directions/



L7安装
pnpm install --save @antv/l7
https://l7.antv.antgroup.com/tutorial/quickstart
```

后来也找到了在node_modules文件夹中的这个位置

![image-20250912103736000](C:./Typora图片/image-20250912103736000.png)





## mapbox设计（style）

- OpenLayers：是一个“对象树”，`new Map({ view, layers, ... })`，每一层是一个 class。
- Mapbox GL：核心是**Style 规范（JSON）**，`mapboxgl.Map` 更多是在style运行时，存放它的容器。
- 比如`map.style` 下有 `sources` / `layers` / `sprite` / `glyphs` 等。



设计层面：

在 Mapbox GL 里，style 本质上就是一份符合 Mapbox Style Specification 的 JSON。

它就像一个“地图配置文件”，里面定义了 sources、layers、sprite、glyphs 等。

可以把这份 JSON 当成普通对象传给 `mapboxgl.Map` 的 `style` 参数，Mapbox 的渲染引擎会根据这份配置去创建数据源和图层并渲染出来。

所以 style 更像是 `package.json` 一类的配置，而不是一个类实例。



**Style 就是一份严格按规范写的 JSON 对象**，比如（极简版）：

```json
{
  "version": 8,
  "sources": {
    "china": {
      "type": "geojson",
      "data": "https://geo.datav.aliyun.com/areas/bound/100000_full.json"
    }
  },
  "layers": [
    {
      "id": "china-fill",
      "type": "fill",
      "source": "china",
      "paint": {
        "fill-color": "rgba(144, 164, 174, 0.3)"
      }
    }
  ]
}
```

这就是 **一个普通的 JS 对象 / JSON**，没有什么“类实例”的概念。



可以写成普通对象赋值给一个`mapboxgl.Map`的`style`属性：

```ts
const styleObj = {
  version: 8,
  sources: { ... },
  layers: [ ... ],
};

const map = new mapboxgl.Map({
  container: 'map',
  style: styleObj,          // 直接把对象丢进来
  center: [114.27, 30.59],
  zoom: 4,
});
```



也可以写成一个json字符串，通过`JSON.parse()`进行解析：

```ts
const styleJson = '{ "version": 8, "sources": {...}, "layers": [...] }';
const styleObj = JSON.parse(styleJson);

new mapboxgl.Map({ container: 'map', style: styleObj });
```



通常用的是官方给的url链接：

```ts
style: 'mapbox://styles/mapbox/streets-v12'
```

这是 **“Style URL”**，Mapbox 会从云端拉一份 JSON 回来，这个 JSON 其实长得就像上面的结构，只是更复杂。



也可以在外部写一份JSON数据，当成本地对象传进去：

```ts
import myStyle from './my-style.json';

new mapboxgl.Map({
  container: 'map',
  style: myStyle, // 就是一份 JSON 对象
});
```



## mapbox结构图

```text
mapboxgl.Map
  ├─ container / center / zoom / bearing / projection ...
  ├─ style (Style JSON + 运行时接口)
  │   ├─ sources  (数据源定义)
  │   ├─ layers   (展示这些数据源的画法)
  │   ├─ sprite / glyphs / light / fog / transition...
  ├─ events
  ├─ images (运行时注册图标)
  └─ controls (addControl 添加的控件)
```



1. 基础骨架：`mapboxgl.Map` + style 切换 + 视图控制
2. 数据 & 图层：GeoJSON / Raster / ImageSource + 各类 Layer（fill/line/circle/symbol/raster）
3. 事件 & 交互：点击要素高亮、Marker、Popup
4. 绘图 & 测量：Mapbox Draw + Turf 面积/长度
5. 常用特效：自转、flyTo/easeTo/rotateTo、根据表达式动态改样式



## `mapboxgl.Map` + style 切换 + 视图控制

### 概述

- **`mapboxgl.Map`**：地图实例，是一切的入口。
- **`style`**：一整套“地图配置文件”（底图、数据源、图层、样式）。
- **视图参数**：`center / zoom / bearing / pitch / projection` 控制地图“怎么被看到”。
- 运行时可以：
  - 用 `setStyle` 换整套底图；
  - 用 `flyTo/easeTo/...` 做视图动画。

### 最小初始化模板



main.ts / main.js

```ts
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

mapboxgl.accessToken = '你的 Mapbox Token';

const map = new mapboxgl.Map({
  container: 'map',                                // 绑定的 DOM 容器 id
  style: 'mapbox://styles/mapbox/streets-v12',     // 内置样式 URL 或自定义样式 URL
  center: [114.27, 30.59],                         // 初始中心 [lng, lat]
  zoom: 4,                                         // 初始缩放等级
  bearing: 0,                                      // 旋转角度（0 正北朝上）
  pitch: 0,                                        // 俯仰角（0=俯视，越大越倾斜）
  projection: 'mercator',                          // 'mercator' 或 'globe'
  attributionControl: false,                       // 关闭右下角 attribution
});
```

index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Mapbox 基础示例</title>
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
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

> - Mapbox 的 `center` 永远是 `[lng, lat]`（经度在前）；
> - `style` 可以是 URL（云端配置）或一个 JSON 对象（本地配置）。

------

### style 

- 可以看成一份 **“地图配置 JSON”**：描述数据源（sources）、图层（layers）、样式（paint/layout）等。

- 既可以写成 JS 对象直接传入：

  ```ts
  const myStyle = {
    version: 8,
    sources: { ... },
    layers: [ ... ],
  };
  
  new mapboxgl.Map({ container: 'map', style: myStyle });
  ```

- 也可以用 Mapbox Studio 在网页上配置好，发布成一个 URL：

  ```ts
  style: 'mapbox://styles/yourname/xxxxxxx'
  ```

本质都是在喂给 `mapboxgl.Map` 一份 style 对象。

------

### 切换样式（自定义 + 内置样式）

给一个下拉框，切换不同底图（自定义 / streets / satellite 等）。

main.ts / main.js

```ts
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

mapboxgl.accessToken = '你的 Mapbox Token';

const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/chanter743/clygtwp1400yx01pre5vego7p', // 初始用你的自定义样式
  center: [114.27, 30.59],
  zoom: 2,
  projection: 'globe',
  bearing: 0,
});

// 下拉框切换地图样式
const styleSelector = document.querySelector('#style-selector') as HTMLSelectElement;

styleSelector.addEventListener('change', (e) => {
  const value = (e.target as HTMLSelectElement).value;
  map.setStyle(value); // 整套 style 替换
});

// 样式加载完成后再设置雾效（globe 下好看）
map.on('style.load', () => {
  map.setFog({});
});
```



index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Mapbox 样式切换</title>
    <style>
      body {
        margin: 0;
      }
      #map {
        height: 100vh;
        width: 100vw;
      }
      #style-selector {
        position: absolute;
        top: 10px;
        left: 10px;
        padding: 5px;
        border: none;
        border-radius: 3px;
        z-index: 1;
        background-color: white;
      }
      #style-selector:focus {
        outline: none;
      }
    </style>
  </head>
  <body>
    <div id="map"></div>

    <select id="style-selector">
      <option value="mapbox://styles/chanter743/clygtwp1400yx01pre5vego7p">
        自定义样式
      </option>
      <option value="mapbox://styles/mapbox/standard">标准</option>
      <option value="mapbox://styles/mapbox/streets-v12">街道</option>
      <option value="mapbox://styles/mapbox/outdoors-v12">户外</option>
      <option value="mapbox://styles/mapbox/light-v11">明亮</option>
      <option value="mapbox://styles/mapbox/dark-v11">黑暗</option>
      <option value="mapbox://styles/mapbox/satellite-v9">卫星</option>
      <option value="mapbox://styles/mapbox/satellite-streets-v12">
        卫星街道
      </option>
      <option value="mapbox://styles/mapbox/navigation-day-v1">导航白天</option>
      <option value="mapbox://styles/mapbox/navigation-night-v1">导航夜间</option>
    </select>

    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

> - `map.setStyle(newStyleUrlOrObject)` 会重新加载整套样式；
> - 需要在 `style.load` 事件后再访问新样式的 layers/sources 或者设置 fog/light。

<img src="C:./Typora图片/image-20250911192949951.png" alt="image-20250911192949951" style="zoom: 33%;" />

------

### 视图控制：flyTo / easeTo / jumpTo / panTo / rotateTo

 flyTo：飞行效果（曲线 / 高度变化）

```ts
map.on('click', () => {
  map.flyTo({
    center: [112.93, 28.23], // 目标中心点
    zoom: 13,                // 目标缩放等级
    speed: 0.2,              // 0~1 越小越慢
    pitch: 80,               // 俯仰角 0~85
    // curve, easing 等也可以自定义
  });
});
```

特点：有类似飞机飞行的曲线感，适合“飞到某个城市”这类动效。

------

easeTo：平滑移动（直线感）

```ts
map.on('click', (evt) => {
  map.easeTo({
    center: evt.lngLat,    // 鼠标点击位置
    duration: 3000,        // 毫秒
    zoom: 10,
  });
});
```

特点：平滑、直观，不像 flyTo 那么“戏剧化”。

------

jumpTo：立即跳过去（无动画）

```ts
map.jumpTo({
  center: [120, 30],
  zoom: 8,
});
```

适合：程序初始化时/用户手动输入坐标时，直接跳转。

------

panTo：类似 easeTo 的平移（老 API 写法）

```ts
map.on('click', (evt) => {
  map.panTo(evt.lngLat, { duration: 2000 });
});
```

你知道有这个就行，新代码更推荐 `easeTo`。

------

rotateTo：旋转视角

```ts
map.on('click', () => {
  map.rotateTo(180, { duration: 2000 });  // 顺时针旋转到 180°
});
```

常搭配 `pitch` 产生“旋转看城市”的 3D 效果。

------

自转地球示例（巩固“如何持续更新视图中心”）

```ts
let rotate = true; // 是否自转

function rotateGlobe() {
  // 当正在缩放时先暂停
  if (map.isZooming()) {
    rotate = false;
  } else {
    rotate = true;
  }

  if (rotate) {
    const center = map.getCenter();
    center.lng -= 0.1;            // 每帧减小一点经度 → 地球向左转

    if (center.lng < -180) {
      center.lng = 180;           // 经度循环
    }

    map.setCenter(center);        // 更新地图中心
  }

  requestAnimationFrame(rotateGlobe); // 下一帧继续
}

// 启动自转
rotateGlobe();
```

> - `map.getCenter()` / `map.setCenter()` 的用法；
> - 如何用 `requestAnimationFrame` 做基于帧的视图更新。

<img src="C:./Typora图片/GIF 2025-09-11 19-31-53.gif" alt="GIF 2025-09-11 19-31-53" style="zoom:50%;" />

------

小结

1. 最小地图初始化模板：`new mapboxgl.Map({ container, style, center, zoom, projection })`。
2. style = 一整套地图配置 JSON，可以是 URL，也可以是 JS 对象。
3. `setStyle` 切换底图，`style.load` 事件后再操作新样式。
4. 视图动画 API：
   - flyTo → 炫酷飞行；
   - easeTo / panTo → 平滑移动；
   - jumpTo → 无动画跳转；
   - rotateTo → 旋转；
   - setMaxBounds → 限制视图范围。
5. 自转：`getCenter/setCenter` 和动画循环。



## 数据 & 图层：GeoJSON / Raster / ImageSource + 各类 Layer

### 概述

在 Mapbox 里，**数据与图层永远成对出现**：

- **Source（数据源）**：数据从哪来？（GeoJSON、Raster 瓦片、Image、矢量瓦片等）
- **Layer（图层）**：把这个数据“画成”什么？（fill 面、line 线、circle 点、symbol 图标+文字、raster 栅格…）



```ts
map.addSource('source-id', { ...sourceConfig });
map.addLayer({
  id: 'layer-id',
  type: 'fill' | 'line' | 'circle' | 'symbol' | 'raster',
  source: 'source-id',
  paint: { ... },
  layout: { ... },
  filter: [ ... ],
});
```

> - OL 的 `VectorSource` ≈ Mapbox 的 `geojson` source
> - OL 的 `VectorLayer` ≈ Mapbox 的 `fill/line/circle/symbol` layer

------

###  Raster 瓦片当底图（高德）

- **Source**: `type: 'raster'` + `tiles: ['http://xxx/{z}/{x}/{y}.png']`
- **Layer**: `type: 'raster'`

```ts
const gaodeMap = new mapboxgl.Map({
  container: 'map',
  style: {
    version: 8,
    glyphs: 'mapbox://fonts/mapbox/{fontstack}/{range}.pbf',
    sources: {
      gaode: {
        type: 'raster',
        tiles: [
          'http://webrd01.is.autonavi.com/appmaptile?' +
            'lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}',
        ],
        tileSize: 256,
        attribution: '高德地图',
      },
    },
    layers: [
      {
        id: 'gaode',
        type: 'raster',
        source: 'gaode',
      },
    ],
  },
  center: [114.27, 30.59],
  zoom: 8,
  projection: 'mercator',
});
```

> 第三方瓦片（XYZ/WMTS）塞进 Mapbox，当成“基底图层”

------

### GeoJSON 数据：填充 + 描边（中国边界）

- **Source**: `type: 'geojson'`, `data: url 或对象`
- Layer:
  - fill → 面填充
  - line → 边界线



```ts
gaodeMap.on('load', () => {
  // 1. 数据源：GeoJSON
  gaodeMap.addSource('china', {
    type: 'geojson',
    data: 'https://geo.datav.aliyun.com/areas/bound/100000_full.json',
  });

  // 2. 填充图层
  gaodeMap.addLayer({
    id: 'china-fill',
    type: 'fill',
    source: 'china',
    paint: {
      'fill-color': 'rgba(144, 164, 174, 0.3)',
    },
  });

  // 3. 描边图层
  gaodeMap.addLayer({
    id: 'china-outline',
    type: 'line',
    source: 'china',
    paint: {
      'line-color': 'rgb(30, 136, 229)',
      'line-width': 2,
    },
  });
});
```

> 加载任何 GeoJSON 面数据的通用模式：
> 省、市、街道边界；行政区、多边形区域等。

<img src="C:./Typora图片/image-20250911194820820.png" alt="image-20250911194820820" style="zoom:50%;" />

------

###  静态图片叠加（ImageSource + raster 图层）

- **Source**: `type: 'image'` + 四个角坐标；
- **Layer**: `type: 'raster'`。



```ts
gaodeMap.on('load', () => {
  gaodeMap.addSource('imageSource', {
    type: 'image',
    url: '/明代地图.jpg',
    coordinates: [
      [73.675379, 53.458804],   // 左上
      [135.026311, 53.458804],  // 右上
      [135.026311, 18.197700],  // 右下
      [73.675379, 18.197700],   // 左下
    ],
  });

  gaodeMap.addLayer({
    id: 'imageLayer',
    type: 'raster',
    source: 'imageSource',
  });
});
```

> 对应 OL 中的 ImageStatic。
> 适合叠加历史地图、专题图、切好的 PNG 之类。

<img src="C:./Typora图片/image-20250911195142331.png" alt="image-20250911195142331" style="zoom: 33%;" />

------

### 点击地图添加点 + 图标 + 文字（symbol 图层）

1. `addSource` 创建一个空的 GeoJSON FeatureCollection；
2. `loadImage + addImage` 注册图标；
3. `addLayer(type: 'symbol')` 使用 `icon-image + text-field`；
4. `map.on('click')` + Turf 生成 point Feature，更新 `source.setData()`。



数据源 + 图片 + symbol 图层

```ts
gaodeMap.on('load', () => {
  // 1. 空数据源存点
  gaodeMap.addSource('pointMark', {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: [],
    },
  });

  // 2. 加载图标 + 注册
  gaodeMap.loadImage('/位置.png', (err, img) => {
    if (err || !img) {
      console.error('图片加载失败', err);
      return;
    }
    if (!gaodeMap.hasImage('position-icon')) {
      gaodeMap.addImage('position-icon', img);
    }

    // 3. symbol 图层：图标 + 文字
    gaodeMap.addLayer({
      id: 'pointMarkLayer',
      type: 'symbol',
      source: 'pointMark',
      layout: {
        'icon-image': 'position-icon',
        'icon-size': 0.2,
        'icon-allow-overlap': true,

        // 文字标签来自属性 name
        'text-field': ['get', 'name'],
        'text-font': ['DIN Offc Pro Medium', 'Arial Unicode MS Bold'],
        'text-size': 12,
        'text-offset': [0, 1.5],
      },
    });
  });
});
```

urf 生成点 Feature + 更新数据源

```ts
import * as turf from '@turf/turf';

gaodeMap.on('click', (e) => {
  const lngLat = e.lngLat;

  // 1. 生成 Turf 点要素
  const pointFeature = turf.point(
    [lngLat.lng, lngLat.lat],
    { name: '点' + Math.random().toString().slice(2, 5) }
  );

  // 2. 更新数据源
  const source = gaodeMap.getSource('pointMark') as any;
  const data = source._data;          // 当前 FeatureCollection
  data.features.push(pointFeature);
  source.setData(data);               // 通知地图更新
});
```



“在 Mapbox 里没有单独的 Feature 对象，用 Turf 生成 GeoJSON 的 Feature，再通过 `setData` 更新整份 GeoJSON 数据。”

![GIF 2025-09-11 20-00-41](C:./Typora图片/GIF 2025-09-11 20-00-41.gif)

------

### 线：Turf lineString + line 图层

- Turf 提供便捷的 `lineString` 生成 GeoJSON；
- Mapbox 用 `line` 图层画出来。

```ts
import { lineString } from '@turf/turf';

gaodeMap.on('style.load', () => {
  const lineCoordinates = [
    [116.3912757, 39.9056454], // 北京
    [121.473701, 31.230416],   // 上海
    [114.305393, 30.593099],   // 武汉
  ];

  const lineFeature = lineString(lineCoordinates, { name: '连接线' });

  gaodeMap.addSource('lineSource', {
    type: 'geojson',
    data: lineFeature,
  });

  gaodeMap.addLayer({
    id: 'lineLayer',
    type: 'line',
    source: 'lineSource',
    paint: {
      'line-color': '#ff0000',
      'line-width': 5,
      'line-opacity': 0.8,
    },
    layout: {
      'line-join': 'round',
      'line-cap': 'round',
    },
  });
});
```

> 如果你之后做“路径播放/OD 连线”之类的，这就是基础模板。

<img src="C:./Typora图片/image-20250911200617625.png" alt="image-20250911200617625" style="zoom:50%;" />

------

### 面：Turf polygon + fill 图层

- 多边形坐标必须首尾闭合；
- `polygon([[ring1], [ring2?], ...])`；
- `fill` 图层画填充，`line` 图层画边界。



```ts
import { polygon } from '@turf/turf';

gaodeMap.on('style.load', () => {
  const triangleCoordinates = [
    [
      [116.3912757, 39.9056454], // 北京
      [121.473701, 31.230416],   // 上海
      [114.305393, 30.593099],   // 武汉
      [116.3912757, 39.9056454], // 闭合
    ],
  ];

  const triangleFeature = polygon(triangleCoordinates, { name: '三角形' });

  gaodeMap.addSource('triangleSource', {
    type: 'geojson',
    data: triangleFeature,
  });

  gaodeMap.addLayer({
    id: 'triangleLayer',
    type: 'fill',
    source: 'triangleSource',
    paint: {
      'fill-color': 'rgba(255, 0, 0, 0.5)',
      'fill-outline-color': '#ff0000',
      'fill-opacity': 0.8,
    },
  });
});
```

<img src="C:./Typora图片/image-20250911200838917.png" alt="image-20250911200838917" style="zoom:50%;" />

------

### 小结

表单

| Source 类型 | Layer 类型 | 效果                   | 示例场景               |
| ----------- | ---------- | ---------------------- | ---------------------- |
| `raster`    | `raster`   | 瓦片栅格底图           | 高德/天地图/卫星       |
| `image`     | `raster`   | 静态图片覆盖到地理范围 | 历史地图、专题图       |
| `geojson`   | `fill`     | 多边形填充             | 行政区、湖泊、区域高亮 |
| `geojson`   | `line`     | 折线/边界线            | 路网、边界线、轨迹     |
| `geojson`   | `circle`   | 圆点                   | 简单散点图             |
| `geojson`   | `symbol`   | 图标 + 文本            | POI 标注、点名称       |

> - raster + raster、image + raster；
> - geojson + fill / line / symbol；



## 事件 & 交互：点击要素高亮、Marker、Popup

### 概述

- Mapbox 所有常用交互基本都绕不开 3 类东西：
  1. 地图事件：`map.on('click', ...)`，`map.on('mousemove', ...)` 等。
  2. 图层要素事件：`map.on('click', layerId, handler)`，只在点击某个 layer 的要素时触发。
  3. UI 元素：
     - Marker：在某个点上画一个 DOM/默认图钉；
     - Popup：在某点弹出一个信息框。

------

### 点击图层要素高亮（`setPaintProperty` + 表达式）

- 使用阿里湖北 GeoJSON 作为 `source`；
- 使用 `fill` 图层画省内区域；
- 使用 `map.on('click', 'layer-id', handler)` 拿到被点击 Feature 的属性；
- 用 `setPaintProperty` + 表达式（`case` / `==` / `get`）让被点击区域变色。



```ts
gaodeMap.on('style.load', () => {
  // 1. 添加湖北省 GeoJSON 源
  gaodeMap.addSource('HubeiProvince', {
    type: 'geojson',
    data: 'https://geo.datav.aliyun.com/areas_v3/bound/420000_full.json',
  });

  // 2. 填充图层
  gaodeMap.addLayer({
    id: 'HubeiProvinceFillLayer',
    type: 'fill',
    source: 'HubeiProvince',
    paint: {
      'fill-color': 'rgb(236, 239, 241)',
      'fill-opacity': 0.5,
    },
  });

  // 3. 描边线图层（可选）
  gaodeMap.addLayer({
    id: 'HubeiProvinceLineLayer',
    type: 'line',
    source: 'HubeiProvince',
    paint: {
      'line-color': 'rgb(33, 150, 243)',
      'line-width': 1,
    },
  });

  // 4. 点击填充图层要素 → 高亮该要素
  gaodeMap.on('click', 'HubeiProvinceFillLayer', (e) => {
    const feature = e.features?.[0];
    if (!feature) return;

    const clickedName = feature.properties?.name;
    if (!clickedName) return;

    // 设置 paint 表达式：如果 name == 被点击的名称 → 橙色，否则灰色
    gaodeMap.setPaintProperty('HubeiProvinceFillLayer', 'fill-color', [
      'case',
      ['==', ['get', 'name'], clickedName], // 条件：当前要素的 name == 点击的 name
      'rgb(255, 87, 34)',                    // 条件为真 → 橙色
      'rgb(236, 239, 241)',                  // 否则 → 默认灰色
    ]);
  });
});
```

拿到的 `name` 就是 GeoJSON 里每个 Feature 的 `properties.name`

> - `map.on('click', 'layer-id', handler)`：只在点击该图层的要素时触发，并在 `e.features` 中给你命中的 Feature；
> - `setPaintProperty(layer, property, expression)`：用 Mapbox 表达式动态控制样式，真正体现数据驱动渲染。

<img src="C:./Typora图片/GIF 2025-09-11 20-32-21.gif" alt="GIF 2025-09-11 20-32-21" style="zoom:50%;" />

------

### Marker：点击地图添加可拖拽标记点

- Marker 是一个“地图上的 DOM/图钉容器”，不走 style/sources/layers 体系；
- 适合“交互较重、数量不太多”的标记（比如一个当前位置标记、若干个兴趣点编辑）。



```ts
function createMarker(lngLat: mapboxgl.LngLatLike) {
  const marker = new mapboxgl.Marker({
    color: 'red',
    draggable: true,       // 允许拖拽
  })
    .setLngLat(lngLat)
    .addTo(map);           // 添加到地图
}

// 在点击处添加 Marker
map.on('click', (e) => {
  const lngLat = e.lngLat;
  createMarker(lngLat);
});
```

> - Marker 属于“UI 控件层”，不需要 addSource/addLayer；
> - 如果你只是想在某个点画几个“少量交互很重”的点，用 Marker 更简单；
> - 如果是海量点（几百几千），还是应该用 GeoJSON + `circle/symbol` 图层。

------

### Popup：点击地图弹出信息框

- Popup 是在某个位置“挂一个 HTML 小卡片”；
- 默认点击地图会关闭现有 popup，可以用 `closeOnClick: false` 改行为；
- 常搭配 Marker 或 layer click 使用。



```ts
function createPopup(lngLat: mapboxgl.LngLatLike, html: string) {
  const popup = new mapboxgl.Popup({
    closeOnClick: false,    // 点击地图时不自动关闭
  })
    .setLngLat(lngLat)
    .setHTML(html)
    .addTo(map);
}

map.on('click', (e) => {
  const lngLat = e.lngLat;
  const html = `
    <h3>这里是你点击的位置</h3>
    <p>经度: ${lngLat.lng.toFixed(4)}<br>
       纬度: ${lngLat.lat.toFixed(4)}</p>
  `;
  createPopup(lngLat, html);
});
```

> - Popup 和 Marker 一样，是 UI 层的东西；
> - 适合用来显示“具体一条记录的详细信息”。

------

### 点击某要素 → Popup 显示属性信息（组合用法）



点击省/市/点要素 → 在该要素上弹出一个 Popup 显示属性。

假设你已经有一个 `china` GeoJSON + 填充图层



```ts
gaodeMap.on('load', () => {
  // ... 此处省略 addSource('china') + addLayer('china-fill') ...

  gaodeMap.on('click', 'china-fill', (e) => {
    const feature = e.features?.[0];
    if (!feature) return;

    const { name, adcode, level } = feature.properties || {};
    const coordinates = e.lngLat; // 或者根据 feature 中心点

    const html = `
      <h4>${name ?? '未知地区'}</h4>
      <p>adcode: ${adcode ?? '-'}<br>level: ${level ?? '-'}</p>
    `;

    new mapboxgl.Popup({ closeOnClick: true })
      .setLngLat(coordinates)
      .setHTML(html)
      .addTo(gaodeMap);
  });
});
```

> - 使用 `map.on('click', 'layer-id', ...)` 限定点击某图层要素；
> - `e.features[0].properties` 拿属性，`e.lngLat` 或要素几何中心当位置；
> - Popup 是瞬时创建的，用完由用户关闭。

------

### 修改官方底图的图层样式（setPaintProperty）

1. 使用官方样式 `mapbox://styles/mapbox/streets-v12`；
2. `map.getStyle().layers` 打印查看内部图层 id；
3. 用 `setPaintProperty` 修改某个图层的 paint 属性。



```ts
const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/mapbox/streets-v12',
  center: [114.27, 30.59],
  zoom: 2,
  projection: 'globe',
});

map.on('click', () => {
  const style = map.getStyle();
  console.log('当前 style:', style);
  console.log('所有图层:', style.layers);

  // 根据 layers 中的 id 修改样式
  map.setPaintProperty('water', 'fill-color', 'rgb(76, 175, 80)');      // 水体变绿
  map.setPaintProperty('land', 'background-color', 'rgb(33, 150, 243)'); // 陆地变蓝
  map.setPaintProperty('road-primary', 'line-color', '#0000ff');        // 主干道变蓝
});
```

> - 官方样式是“自定义样式”的基础，可以用来改色、隐藏图层；
> - `getStyle().layers` 是调试时的好帮手，快速找 layer id。

<img src="C:./Typora图片/image-20250911193659939.png" alt="image-20250911193659939" style="zoom:67%;" />

<img src="C:./Typora图片/image-20250911194048530.png" alt="image-20250911194048530" style="zoom: 50%;" />

------

### 小结

几种模式：

1. **点击某 layer 要素 → 高亮**
   - `map.on('click', 'layer-id', handler)` 拿到 `e.features[0]`；
   - `setPaintProperty` + 表达式（`case / get / ==`）做数据驱动样式。
2. **点击地图 → Marker**
   - `new mapboxgl.Marker({ draggable }).setLngLat(lngLat).addTo(map)`。
3. **点击地图/要素 → Popup**
   - `new mapboxgl.Popup().setLngLat(...).setHTML(...).addTo(map)`。
4. **修改内置底图样式**
   - `getStyle().layers` 看 layer id；
   - `setPaintProperty(id, paintName, valueOrExpression)` 改颜色/宽度/透明度等。



## 绘图 & 测量：Mapbox Draw + Turf 面积/长度

### 概述

- **Mapbox Draw**：给 Mapbox 地图加一个“绘图工具条”（点、线、面），用户可以交互式画几何。
- **Turf.js**：对 GeoJSON 做空间计算（长度、面积、缓冲区等）。
- 典型流程：
  1. 把 Mapbox Draw 控件加到地图上；
  2. 监听 `draw.create / draw.update / draw.delete` 等事件；
  3. 用 `draw.getAll()` 拿到用户画出来的 GeoJSON；
  4. 把这个 GeoJSON 丢给 Turf：`turf.area` / `turf.length` 等完成测量。

------

### 安装 & 引入



```bash
pnpm install @mapbox/mapbox-gl-draw
pnpm install @turf/turf
```



在代码里：

```ts
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

import MapboxDraw from '@mapbox/mapbox-gl-draw';
import '@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css';

import * as turf from '@turf/turf';
```



------

### 绘制多边形 + 计算面积（你已经实现的典型用法）

- 在地图右上角加一个绘图工具条；
- 用户画多边形；
- 下方弹出框显示该多边形的面积（平方米）。

#### main.ts / main.js



```ts
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

import MapboxDraw from '@mapbox/mapbox-gl-draw';
import '@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css';

import * as turf from '@turf/turf';

mapboxgl.accessToken = '你的 Mapbox Token';

const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/mapbox/streets-v12',
  center: [114.27, 30.59],
  zoom: 4,
});

// 1. 初始化绘图控件：只开启 polygon 和 删除
const draw = new MapboxDraw({
  displayControlsDefault: false, // 不显示默认所有按钮
  controls: {
    polygon: true,
    trash: true,
  },
  // defaultMode: 'draw_polygon', // 如需默认进入画多边形模式
});

// 2. 把控件加到地图上
map.addControl(draw, 'top-right');

// 3. 注册事件：创建 / 更新 / 删除 时都重新计算面积
map.on('draw.create', updateArea);
map.on('draw.update', updateArea);
map.on('draw.delete', updateArea);

function updateArea() {
  const data = draw.getAll(); // GeoJSON FeatureCollection
  const box = document.querySelector('.calculation-box') as HTMLElement;
  if (!box) return;

  if (data.features.length > 0) {
    // 这里直接对整个 FeatureCollection 计算面积（多个多边形也能算）
    const area = turf.area(data);              // 返回值单位：平方米
    const rounded = Math.round(area * 100) / 100;
    box.innerHTML = `<p><strong>面积: </strong>${rounded} m²</p>`;
  } else {
    box.innerHTML = '<p>请绘制一个多边形</p>';
  }
}
```



#### index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>Mapbox Draw 面积测量</title>
    <style>
      body {
        margin: 0;
      }
      #map {
        width: 100vw;
        height: 100vh;
      }
      .calculation-box {
        position: absolute;
        left: 10px;
        bottom: 10px;
        width: 200px;
        background: white;
        padding: 10px;
        border-radius: 5px;
        font-size: 12px;
        box-shadow: 0 1px 4px rgba(0, 0, 0, 0.3);
      }
    </style>
  </head>
  <body>
    <div id="map"></div>
    <div class="calculation-box">请绘制一个多边形</div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

> - `draw.getAll()` 拿到的是标准的 GeoJSON FeatureCollection；
> - `turf.area(geojson)` 直接对整个 FeatureCollection 计算面积，单位是 m²。

<img src="C:./Typora图片/GIF 2025-09-12 15-25-36.gif" alt="GIF 2025-09-12 15-25-36" style="zoom:67%;" />

------

### 使用 Draw 绘制线条 + 计算长度（直线测距）

- 工具条里有“画线”和“删除”按钮；
- 用户画一条或多条线；
- 底部显示总长度（千米）。



```ts
import mapboxgl from 'mapbox-gl';
import 'mapbox-gl/dist/mapbox-gl.css';

import MapboxDraw from '@mapbox/mapbox-gl-draw';
import '@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css';

import * as turf from '@turf/turf';

mapboxgl.accessToken = '你的 Mapbox Token';

const map = new mapboxgl.Map({
  container: 'map',
  style: 'mapbox://styles/mapbox/streets-v12',
  center: [114.27, 30.59],
  zoom: 4,
});

// 1. 开启 line_string 控件
const draw = new MapboxDraw({
  displayControlsDefault: false,
  controls: {
    line_string: true,
    trash: true,
  },
});

map.addControl(draw, 'top-right');

// 2. 监听创建 / 更新 / 删除线段事件
map.on('draw.create', updateLength);
map.on('draw.update', updateLength);
map.on('draw.delete', updateLength);

function updateLength() {
  const data = draw.getAll();
  const box = document.querySelector('.calculation-box') as HTMLElement;
  if (!box) return;

  if (data.features.length > 0) {
    // 可选：只计算 lineString 几何
    const lineFeatures = data.features.filter(
      (f) => f.geometry && f.geometry.type === 'LineString'
    );

    let total = 0;
    lineFeatures.forEach((f) => {
      // Turf.length 默认单位是千米
      total += turf.length(f, { units: 'kilometers' });
    });

    const rounded = Math.round(total * 100) / 100;
    box.innerHTML = `<p><strong>总长度: </strong>${rounded} km</p>`;
  } else {
    box.innerHTML = '<p>请绘制一条或多条线段</p>';
  }
}
```

> - `turf.length(geojson, { units: 'kilometers' })` 默认就是算大圆距离，适合测距；
> - 若想单位是 m，可用 `{ units: 'meters' }`。

------

### 同一个 Draw 控件既能画线又能画面

这样配置：

```ts
const draw = new MapboxDraw({
  displayControlsDefault: false,
  controls: {
    polygon: true,
    line_string: true,
    trash: true,
  },
});
```

然后在 refresh 时根据 geometry type 区分处理，比如：

在下面这三个时刻调用下面这个函数：

- `draw.create`：用户新画完一个几何；
- `draw.update`：用户拖动/修改了一个几何；
- `draw.delete`：用户删掉了某个几何。

```ts
function updateMeasure() {
  const data = draw.getAll();
  const box = document.querySelector('.calculation-box') as HTMLElement;
  if (!box) return;

  let totalArea = 0;
  let totalLength = 0;

  data.features.forEach((f) => {
    if (!f.geometry) return;

    if (f.geometry.type === 'Polygon' || f.geometry.type === 'MultiPolygon') {
      totalArea += turf.area(f); // m²
    }

    if (f.geometry.type === 'LineString' || f.geometry.type === 'MultiLineString') {
      totalLength += turf.length(f, { units: 'kilometers' }); // km
    }
  });

  box.innerHTML = `
    <p><strong>总面积: </strong>${(totalArea / 1e6).toFixed(2)} km²</p>
    <p><strong>总长度: </strong>${totalLength.toFixed(2)} km</p>
  `;
}
```

> 这段可以作为“高级用法”：一个面板同时统计当前所有绘制图形的长度 + 面积。

------

### 和“手写 GeoJSON + Turf” 的对比

不靠 Draw，而是维护一个 GeoJSON：

- 点击地图 → 用 Turf `point()` 把坐标变成 Feature；
- 存入 FeatureCollection；
- `source.setData(...)` 让地图更新；
- 对这份 FeatureCollection 用 Turf 做计算。

Mapbox Draw ：

1. **画图 UI**：画线、拖动、编辑、删除，不用自己写交互。
2. **数据结构**：内部用户画的东西维护成一份 GeoJSON FeatureCollection。
3. **事件**：用 `draw.create` / `draw.update` / `draw.delete` 通知“数据变了”。

只需要做：

- `draw.getAll()` 拿到数据；
- 从中挑你感兴趣的几何类型；
- 扔给 Turf 计算长度/面积/缓冲等。

------

### 小结

1. Mapbox Draw 是什么
   - 控件层，帮你在地图上画点/线/面。
   - 不负责计算，只负责“让你有 GeoJSON”。
2. 学会用 `draw.getAll()` + Turf 做计算
   - 面积：`turf.area(geojson)` → m²；
   - 长度：`turf.length(geojson, { units: 'kilometers' })` → km。
3. 两个完整模板
   - “画多边形 + 面积显示”模板；
   - “画折线 + 总长度显示”模板。

“用户交互 → Draw 控件 → GeoJSON → Turf 计算 → 更新 UI”



## 插件plugins

#### 绘图插件

```
官方演示地址：https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-draw/

https://www.npmjs.com/package/@mapbox/mapbox-gl-draw
pnpm install @mapbox/mapbox-gl-draw
```

直接使用

```
const draw = new MapboxDraw() // 初始化绘图控件
map.addControl(draw,'top-left') // 添加绘图控件
```



绘制多边形并显示面积

```js
import MapboxDraw from '@mapbox/mapbox-gl-draw';
import '@mapbox/mapbox-gl-draw/dist/mapbox-gl-draw.css'; // 引入绘图控件样式 不然控件上的图标显示不出来

import * as turf from '@turf/turf'; // 引入turf.js 用于计算面积
// 使用mapbox-gl-draw 绘制多边形，并在绘制完成后使用Turf.js计算面积
const draw = new MapboxDraw({
  displayControlsDefault: false, // 不显示默认的绘图控件
  controls: { // 只显示绘制多边形和删除功能
    polygon: true,
    trash: true
  },
  // defaultMode: 'draw_polygon' // 默认进入绘制多边形模式
})
map.addControl(draw, 'top-right'); // 添加绘图控件
map.on('draw.create', updateArea); // 监听绘制完成事件
map.on('draw.delete', updateArea); // 监听删除事件
map.on('draw.update', updateArea); // 监听更新事件
function updateArea(e) {
  const data = draw.getAll() // 获取所有绘制的要素
  const answer = document.querySelector('.calculation-box'); // 获取显示面积的容器
  if (data.features.length > 0) {
    const area = turf.area(data)
    const rounded_area = Math.round(area * 100) / 100 // 四舍五入保留两位小数
    answer.innerHTML = `<p><strong>面积:</strong> ${rounded_area} 平方米</p>`;
  } else {
    answer.innerHTML = '';
  }
}
```

html

```html
  <style>
    body{
      margin: 0;
    }
    #map {
      width: 100vw;
      height: 100vh;
    }
    .calculation-box {
      position: absolute;
      left: 10px;
      bottom: 10px;
      width: 200px;
      background: white;
      padding: 10px;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <div id="map"></div>
  <div class="calculation-box"></div>
  <script type="module" src="/src/main.js"></script>
</body>
```

<img src="C:./Typora图片/GIF 2025-09-12 15-25-36.gif" alt="GIF 2025-09-12 15-25-36" style="zoom:67%;" />



#### 导航插件

安装

```
导航插件
安装https://github.com/mapbox/mapbox-gl-directions
pnpm install @mapbox/mapbox-gl-directions   //根据绘图控件猜的，npm没有给安装途径
演示地址：https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-directions/
```

main.js

```js
// 通过导航插件添加导航功能
import NavigationControl from '@mapbox/mapbox-gl-directions/dist/mapbox-gl-directions.js'; // 引入导航控件
import '@mapbox/mapbox-gl-directions/dist/mapbox-gl-directions.css'; // 引入导航控件样式
map.addControl(
  new NavigationControl({
    accessToken: mapboxgl.accessToken
  }),
  'top-left'
)
// 测试地点 San Francisco to Los Angeles
```

<img src="C:./Typora图片/GIF 2025-09-12 15-26-54.gif" alt="GIF 2025-09-12 15-26-54" style="zoom:67%;" />



# AntvG2

```
安装
pnpm install @antv/g2
```



## AntV G2 API 常用

创建chart实例

```
new Chart(params?: ChartCfg): View
```

- 创建一个 Chart 图表对象。
- `params` 为可选配置，类型为 `ChartCfg`。

常用ChartCfg 配置项

| 属性      | 类型                   | 默认值       | 说明                                                         |
| --------- | ---------------------- | ------------ | ------------------------------------------------------------ |
| container | `string                | HTMLElement` | 必填                                                         |
| width     | `number`               | 640          | 图表宽度                                                     |
| height    | `number`               | 480          | 图表高度                                                     |
| autoFit   | `boolean`              | false        | 是否自动适应容器宽高，true 时自动取容器宽高；用户设置的 height 优先 |
| clip      | `boolean`              | false        | 是否裁剪超出绘制区域的图形，true 时超出部分被隐藏            |
| inset     | `number`               | 0            | 图表的呼吸范围宽度，影响裁剪区域大小                         |
| padding   | `'auto'                | number`      | 'auto'                                                       |
| margin    | `number`               | 16           | 图表外边距，类似 CSS 盒模型                                  |
| depth     | `number`               | 0            | 图表深度，主要用于 3D 图表                                   |
| renderer  | Canvas \| SVG \| WebGL | Canvas 默认  | 指定渲染引擎，默认 Canvas，使用 SVG 或 WebGL 需额外引入对应包 |
| theme     | string \| object       | -            | 主题，可使用内置主题如 'classic'，也支持注册自定义主题       |





## 图表布局

### 布局概念

| 名称         | 说明                             |
| ------------ | -------------------------------- |
| View Area    | 视图区域，包含绘制区域和外边距   |
| Plot Area    | 绘制区域，绘制图形的主要区域     |
| Main Area    | 主区域                           |
| Content Area | 内容区域，主区域内的可视内容部分 |

![Snipaste_2025-09-15_10-02-57](C:./Typora图片/Snipaste_2025-09-15_10-02-57.png)

### 布局配置项

```js
View Area（width × height + margin）
 └── Main Area（内边距 padding）
      └── Content Area（呼吸范围 inset）
           └── Plot Area（绘制图形区域）

width 和 height 是 View Area 的尺寸。
Content Area 的宽高 = View Area 宽高 - 外边距 - 内边距 - 呼吸范围 等多层减去的空间。
```

| 配置项名 | 说明                                                         | 与视图区域关系                                               |
| -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| padding  | 图表内边距，包裹绘制区域（Plot Area），类似 CSS 盒模型的内边距 | 控制**Plot Area（绘制区域）\**与\**Main Area**之间的间距，内边距 |
| margin   | 图表外边距，包裹整个图表（View Area外侧）                    | 控制**View Area（视图区域）**的外边距                        |
| inset    | 图表呼吸范围，绘制图形时的边界缓冲                           | 控制**Content Area（内容区域）**与绘制图形边缘之间的缓冲区   |
| width    | 图表宽度                                                     | 控制**View Area**的宽度                                      |
| height   | 图表高度                                                     | 控制**View Area**的高度                                      |
| autoFit  | 是否自适应容器宽高                                           | 控制**View Area**是否随容器大小自动调整                      |

配置项使用示例

```js
import { Chart } from '@antv/g2';

// 创建图表实例
const chart = new Chart({
  container: 'container', // DOM id
  width: 700,             // View Area 宽度
  height: 500,            // View Area 高度
  margin: 20,             // View Area 外边距
  padding: 40,            // 内边距，包裹绘制区域
  inset: 10,              // 呼吸范围缓冲区
  autoFit: false,         // 不自适应容器大小
});

chart.data([
  { genre: 'Sports', sold: 275 },
  { genre: 'Strategy', sold: 115 },
  { genre: 'Action', sold: 120 },
  { genre: 'Shooter', sold: 350 },
  { genre: 'Other', sold: 150 },
]);

// 创建柱状图 Geometry
chart.interval().position('genre*sold').color('genre');

chart.render();

```





## 坐标轴（Axis）

[坐标轴（Axis） | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/component/axis#label)

### 坐标轴构成

![Snipaste_2025-09-16_10-25-30](C:./Typora图片/Snipaste_2025-09-16_10-25-30.png)

![Snipaste_2025-09-16_10-25-35](C:./Typora图片/Snipaste_2025-09-16_10-25-35.png)



### 配置项

每个坐标轴由 标题（title）、轴线（line）、刻度（tick）、刻度值（label）以及网格线（grid）组成。

| 属性     | 描述                           | 类型                                                         | 默认值                  | 必选 |
| :------- | :----------------------------- | :----------------------------------------------------------- | :---------------------- | :--- |
| title    | 设置坐标轴的标题文本及其样式   | [title](https://g2.antv.antgroup.com/manual/component/axis#title) | -                       |      |
| line     | 设置坐标轴线的显示及其样式     | [line](https://g2.antv.antgroup.com/manual/component/axis#line) | -                       |      |
| tick     | 设置坐标轴刻度线的显示及其样式 | [tick](https://g2.antv.antgroup.com/manual/component/axis#tick) | -                       |      |
| label    | 设置坐标轴刻度值的显示及其样式 | [label](https://g2.antv.antgroup.com/manual/component/axis#label) | -                       |      |
| grid     | 设置坐标轴网格线的显示及其样式 | [grid](https://g2.antv.antgroup.com/manual/component/axis#grid) | -                       |      |
| animate  | 设置坐标轴动画效果             | `boolean` \| [animate](https://g2.antv.antgroup.com/manual/component/axis#animate) | -                       |      |
| position | 设置坐标轴的位置               | `left` | `right` | `top` | `bottom`                          | `x: bottom` | `y: left` |      |

每个配置项具体方法可以去网页查找







### title

#### 声明式配置	

适合配置驱动、一次性定义图表属性	

配置集中，适合自动化生成或封装复用，便于维护和理解

```js
const chart = new Chart({
  container: 'container',
  width: 600,
  height: 400,
  axis: {
    y: {
      title: 'Frequency',
      titleSpacing: 30,
      // 其他轴标题配置...
    },
    x: {
      title: 'Letter',
      titleSpacing: 20,
      // 其他轴标题配置...
    },
  },
});
```

配置项含义

```js
const options = {
  // 配置坐标轴
  axis: {
    // 配置 y 轴
    y: {
      // 这部分是轴标题的配置
      title: 'Frequency', // 设置 y 轴标题
      titleSpacing: 30, // 设置 y 轴标题与轴线之间的间距
      titlePosition: 'left', // 设置 y 轴标题位置
      titleFill: 'steelblue', // 设置 y 轴标题的颜色
      titleFontSize: 16, // 设置 y 轴标题字体大小
      titleFontWeight: 'bold', // 设置 y 轴标题字体粗细
      titleFontFamily: 'Arial', // 设置 y 轴标题字体
      titleTextAlign: 'center', // 设置 y 轴标题水平对齐方式
      titleTextBaseline: 'middle', // 设置 y 轴标题垂直基线
      titleOpacity: 0.9, // 设置 y 轴标题整体透明度
      titleStroke: '#333', // 设置 y 轴标题描边颜色
      titleLineWidth: 1, // 设置 y 轴标题描边宽度
      titleShadowColor: 'rgba(0,0,0,0.3)', // 设置 y 轴标题阴影颜色
      titleShadowBlur: 3, // 设置 y 轴标题阴影模糊度
      titleShadowOffsetX: 2, // 设置 y 轴标题阴影水平偏移
      titleShadowOffsetY: 2, // 设置 y 轴标题阴影垂直偏移
      titleDx: 5, // 设置 y 轴标题水平偏移量
      titleDy: 0, // 设置 y 轴标题垂直偏移量
      titleCursor: 'pointer', // 设置 y 轴标题鼠标样式
    },
    // 配置 x 轴
    x: {
      // 这部分是轴标题的配置
      title: 'Letter', // 设置 x 轴标题
      titleSpacing: 20, // 设置 x 轴标题与轴线之间的间距
      titlePosition: 'bottom', // 设置 x 轴标题位置
      titleFontSize: 14, // 设置 x 轴标题字体大小
      titleFontWeight: 'normal', // 设置 x 轴标题字体粗细
      titleFill: '#666', // 设置 x 轴标题颜色
      titleTextAlign: 'center', // 设置 x 轴标题水平对齐方式
      titleOpacity: 1, // 设置 x 轴标题透明度
      titleLineHeight: 1.2, // 设置 x 轴标题行高
      titleFillOpacity: 0.8, // 设置 x 轴标题填充透明度
    },
  },
};


const chart = new Chart({
  container: 'container',
  width: 600,
  height: 400,
  ...options, // 这里把 axis 直接展开进去
})

chart.render();
```



#### 命令式API调用

Imperative API

灵活，可动态改动，业务逻辑控制方便	

配置分散，逻辑和样式混杂，代码量可能更多

```js
const chart = new Chart({
  container: 'container',
  width: 600,
  height: 400,
});

chart.data([
  { genre: 'Sports', sold: 275 },
  { genre: 'Strategy', sold: 115 },
  // ...
]);

chart.interval().position('genre*sold');

// 通过 API 分别调用配置坐标轴
chart.axis('genre', {
  title: {
    text: '游戏类型',
    spacing: 15,
    style: {
      fontSize: 14,
      fontWeight: 'bold',
      fill: '#333',
      textAlign: 'center',
    },
    position: 'center',
    offset: 20,
  },
});

chart.axis('sold', {
  title: {
    text: '销量',
    style: {
      fontSize: 14,
      fontWeight: 'bold',
      fill: '#333',
    },
    position: 'center',
  },
});

chart.render();
```



### Legend

作用：图例是图表的辅助元素，主要用颜色、大小、形状和透明度四种非空间视觉通道（color、opacity、size、shape）区分数据类型，并支持数据筛选。

G2 根据数据字段与视觉通道的映射关系，自动生成相应的图例

| 通道    | 说明                   |
| ------- | ---------------------- |
| color   | 根据不同颜色生成图例   |
| opacity | 根据不同透明度生成图例 |
| size    | 根据不同大小生成图例   |
| shape   | 根据不同形状生成图例   |



#### 图例显示

隐藏所有图例

```js
const chart = new G2.Chart({
  container: 'container',
  width: 600,
  height: 400,
  legend: false, // 隐藏所有图例
});
```

只隐藏 color 通道的图例

```js
const chart = new G2.Chart({
  container: 'container',
  width: 600,
  height: 400,
  legend: {
    color: false,  // 隐藏 color 通道图例
  },
});
```

通过对象传入图例配置（legendOption）

```js
jsconst chart = new G2.Chart({
  container: 'container',
  width: 600,
  height: 400,
  legend: {
    color: {}, // 显示 color 通道图例，默认配置
    size: {},  // 显示 size 通道图例，默认配置
  },
});
```



#### 方向 位置 布局

在线布局示例

[图例（Legend） | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/component/legend)

图例方向（orientation）

- `horizontal`（默认）或 `vertical`

```js
legend: {
  color: {
    orientation: 'vertical', // 设置图例为垂直方向
  },
},
```

------

图例位置（position）

- 可选值 `"top"` | `"right"` | `"bottom"` | `"left"`
- 默认值 `"top"`

```js
jslegend: {
  color: {
    position: 'bottom', // 图例显示在底部
  },
},
```

------

图例布局配置（layout）

- 通过 `layout` 属性细化对齐方式
- 支持的属性：`justifyContent`, `alignItems`

```js
jslegend: {
  color: {
    position: 'top',
    layout: {
      justifyContent: 'center',  // 主轴（水平方向）居中对齐
      alignItems: 'center',      // 交叉轴（垂直方向）居中对齐
    },
  },
},
```



## 比例尺（Scale）

### 柱状图带宽band

[band | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/core/scale/band#自定义柱宽)



## 图形类别

### 面积图

[area | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/core/mark/area#shape)



## 编码（encode)

[v4 升级 v5 指南 | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/whats-new/migration-from-g2v4#编码encode)

## 代码片段参考

### 基础图表示例

```js
tsimport { Chart } from '@antv/g2';

const chart = new Chart({
  container: 'container',
  width: 640,
  height: 480,
});

chart
  .data([
    { year: '1991', value: 3 },
    { year: '1992', value: 4 },
    { year: '1993', value: 3.5 },
    // ...
  ])
  .encode('x', 'year')
  .encode('y', 'value')
  .scale('x', { range: [0, 1] })
  .scale('y', { domainMin: 6, nice: true });

chart.line().label({
  text: 'value',
  style: { dx: -10, dy: -12 },
});

chart.point().style('fill', 'white').tooltip(false);

chart.render();
```

### 开启裁剪 (clip)

```js
tsconst chart = new Chart({
  container: 'container',
  clip: true,
  inset: 20, // 调整呼吸范围，防止裁剪过严
});
```



### 主题定制

```js
import { Light, register, Chart } from '@antv/g2';

// 自定义主题
function CustomTheme() {
  const light = Light();
  return {
    ...light,
    category20: [
      '#FFC0CB', '#A2F5E8', '#D4B0FF', '#FFF3A3', // ...
    ],
  };
}

// 注册主题
register('theme.custom', CustomTheme);

const chart = new Chart({
  container: 'container',
  theme: { type: 'custom' },
});

chart.options({
  type: 'interval',
  data: { type: 'fetch', value: 'url_to_data.csv' },
  encode: { x: 'letter', y: 'frequency', color: 'letter' },
  axis: { y: { labelFormatter: '.0%' } },
});
chart.render();
```



### 渲染器配置

- 默认内置 Canvas 渲染器。
- 如需使用 SVG 或 WebGL，需要引入对应的渲染器包：

```js
import { Chart } from '@antv/g2';
import { Renderer as SVGRenderer } from '@antv/g-svg';
import { Renderer as WebGLRenderer } from '@antv/g-webgl';

const chart = new Chart({
  container: 'container',
  renderer: new SVGRenderer(), // 或 new WebGLRenderer()
});
```



待总结笔记

```
你这段代码里，legend 配置写在了 interval() 图形实例的链式调用里，但 G2 目前的图例配置是作用于整个图表（chart.legend()），而不是单个图形（interval.legend()）。

因此，interval().legend({...}) 不会生效，需要改为：

js
chart.legend('color', {
  position: 'right',
  layout: 'vertical', // 或 orientation: 'vertical' 视版本而定
});


链式调用，作用chart和interval()区别




```



### 设置不同宽度的柱子







## 待整理笔记

链接： [数据标签（Label） | G2 一套简明和渐进式的可视化语法](https://g2.antv.antgroup.com/manual/component/label#position)

![image-20251217110457757](C:./Typora图片/image-20251217110457757.png)











































# AntvL7

```
map.off  移除地图事件监听

通过L7 sence异步切换mapbox地图样式时，判断样式是否加载完成：

// 如果地图样式未加载完成，则不执行后续代码
if (typeof map.value.isStyleLoaded === 'function' && !map.value.isStyleLoaded()) return
前一个条件用于确定方法是否存在，后面确定是否加载完成

L7教程：https://l7.antv.antgroup.com/tutorial/develop
城市建筑图层：https://l7.antv.antgroup.com/api/other/city_building
路径图层：https://l7.antv.antgroup.com/tutorial/line/path
符号图：https://l7.antv.antgroup.com/tutorial/point/symbol

API文档：https://l7.antv.antgroup.com/api/scene



L7绘制功能
文档：https://l7draw.antv.vision/docs/draw/point
安装：pnpm install -S @antv/l7-draw



L7图层监听事件  以click为例
https://l7.antv.antgroup.com/api/base_layer/base#click
layer.on('dblclick', (e) => console.log(e));
e中包含图层中点击要素的各种信息，详细示例如下,可以通过解构赋值获取



L7信息框
https://l7.antv.antgroup.com/api/component/popup
import { Scene, Popup } from '@antv/l7';
```



e中图层要素信息

```json
{
    "x": 518,
    "y": 194,
    "type": "click",
    "lngLat": {
        "lng": 114.25148936477905,
        "lat": 30.531874256553778
    },
    "featureId": 2,
    "feature": {
        "type": "Feature",
        "properties": {
            "name": "杨泗港长江大桥",
            "info": "武汉长江大桥（Wuhan Yangtze River Bridge），是中国湖北省武汉市境内连接汉阳区与武昌区的过江通道，位于长江水道之上，是中华人民共和国成立后修建的第一座公铁两用的长江大桥，也是武汉市重要的历史标志性建筑之一，素有“万里长江第一桥”美誉。 [1]武汉长江大桥于1955年9月1日动工兴建；于1957年7月1日完成主桥合龙工程；于1957年10月15日通车运营。 [2]武汉长江大桥西起楚琴立交，上跨长江水道，东至中山路；线路全长1670.4米，主桥全长1155.5米；上层桥面为双向四车道城市主干道，设计速度100千米/小时，下层为双线铁轨，设计速度160千米/小时；总投资额为1.38亿人民币。"
        },
        "geometry": {
            "type": "LineString",
            "coordinates": [
                [
                    114.24937652148543,
                    30.515165749100262
                ],
                [
                    114.2654836706024,
                    30.503896031541657
                ]
            ]
        }
    },
    "target": {
        "isTrusted": true
    }
}
```





地图控件位置

![image-20250915204505995](C:./Typora图片/image-20250915204505995.png)



popup

```js
import { Scene, Popup } from '@antv/l7';
const scene = new Scene({...})
const popup = new Popup({})
scene.addPopup(popup)
// 设置弹窗内容
popup.setLngLat(lngLat)
popup.setHTML(`<p style="font-size: 12px;">${info}</p>`)
popup.setTitle(name)
```





















# truf.js

```
pnpm install @turf/turf






面和面计算交集 turf.intersect(poly1, poly2);
https://fenxianglu.cn/turfjs/category/transformation/intersect.html

点面求交 --> 判断点是否在多边形内
https://fenxianglu.cn/turfjs/category/booleans/booleanPointInPolygon.html

返回在多边形内的点 pointsWithinPolygon
https://fenxianglu.cn/turfjs/category/joins/pointsWithinPolygon.html
```



```
turf.js中转 点线面 通常对应的是 一维 二维 三维 数组

turf.point([lon, lat]) → 传 1 层坐标
turf.lineString([[lon, lat], ...]) → 2 层
turf.polygon([ ring1, ring2?, ring3? ]) → 3 层（每个 ring 是点数组）,ring举例：[[lon, lat], [lon, lat], [lon, lat], [lon, lat]]


turf.polygon 函数的作用是用来创建一个 GeoJSON 格式的多边形 (Polygon) 对象。
var polygon = turf.polygon([
  [
    [lng1, lat1],
    [lng2, lat2],
    [lng3, lat3],
    [lng1, lat1]  // 注意多边形首尾坐标要闭合，即首尾一致
  ]
]);


创建点
turf.point([-122.676207, 45.52345])


turf.polygon / turf.lineString 仅仅是创建“标准 GeoJSON Feature”，不是 turf 特有的“私有数据类型”——它们就是普通的 GeoJSON 对象，turf 的函数把这些对象当参数进行空间计算。
```







# 
