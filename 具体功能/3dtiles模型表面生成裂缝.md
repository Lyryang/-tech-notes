



### 效果

<img src="./assets/image-20261215113334849.png" alt="image-20261215113334849" style="zoom: 50%;" />

<img src="./assets/image-20261215113545796.png" alt="image-20261215113545796" style="zoom:50%;" />







### 裂纹三角面绘制

程序先生成一串点，连成裂纹的中心线

![image-20261215113826754](./assets/image-20261215113826754.png)

再沿中心线两侧生成边点

![image-20261215113834533](./assets/image-20261215113834533.png)

把相邻的边点连成三角面

![image-20261215113856760](./assets/image-20261215113856760.png)

Cesium 里看到的细黑缝，就是这条有实际宽度的几何带。



裂缝形状

孤立单缝只画一条。平行多缝画三条，两侧各偏移主缝长度的约 15%。交叉裂缝群让两条主缝交成约 60°，再加一到两条短支。鱼鳞纹把 5–7 条弧线错开叠放。短支的数量和弧线的细节用固定种子生成，同一条记录用相同参数重载时，形态会复现。

![image-20261215134432544](./assets/image-20261215134432544.png)

![image-20261215134448596](./assets/image-20261215134448596.png)

![image-20261215134458131](./assets/image-20261215134458131.png)







### 定位到钢轨位置

同一个踏面点，怎么定位到轨腰或轨底？

踏面点确定里程，把钢轨想象成在踏面点处切一刀，获取一个截面。程序让垂直于线路方向切面与 BIM 钢轨的三角网络相交，得到这一里程处的实际轮廓。沿着里程增大方向看过去，就是图中的左和右。

![image-20261215140606075](./assets/image-20261215140606075.png)

![image-20261215140632725](./assets/image-20261215140632725.png)

![image-20261215140706210](./assets/image-20261215140706210.png)







### 裂纹三角面的代码实现

假设已经选定了病害生成的点位，并确定好了踏面的截面

<img src="./assets/image-20261215160308002.png" alt="image-20261215160308002" style="zoom:33%;" />

<img src="./assets/image-20261215160105825.png" alt="image-20261215160105825" style="zoom:50%;" />



#### 局部坐标系 + 附近三角网

Cesium 里点中钢轨。程序把这根钢轨GLB的三角面，换算到以点击点为原点的局部坐标：x＝沿钢轨走向，y＝向上，z＝横跨轨头。后面所有计算都发生在这块几毫米~几十毫米的小网格上，不涉及里程、线路线形。

这里的三角网是后续所有落点的地面，裂纹顶点100%取自三角面上的点

<img src="./assets/image-20261216095333149.png" alt="image-20261216095333149" style="zoom: 67%;" />

```
局部点 = inverse(构件矩阵) × 世界点
只保留  min(tri.x) ≤ extent 且 max(tri.x) ≥ −extent 的三角形
```

```js
// component.js → target
target.positions = [ax,ay,az, bx,by,bz, cx,cy,cz,  ...]  // 每 9 个数 = 1 个三角形
target.upLocal   = [0,1,0]                                // “上”在局部系里的方向
// 原点 (0,0,0) = 你点选的踏面点（图中黄点）
```





#### 纸面：在 (x,q) 平面上画中心线

以单缝为例，先在一张与up轴垂直的“纸面”上画：97 个点，沿单缝的直线形状 (u,v) 走一遍，再旋转 θ、放大到裂纹长度 L。这里只有二维坐标，θ 来自用户填的“角度”（模板里是 30°/45°/60°，不是写死的 36.2°）。

这里以第30个采样点为例

<img src="./assets/image-20261216101519695.png" alt="image-20261216101519695" style="zoom:67%;" />

相当于再轨面上方悬一张纸，橙色线只是要去哪的地址列表，此时还没有y。

![image-20261216101558696](./assets/image-20261216101558696.png)

数学

```
[x]   [cx]       [cosθ  −sinθ] [u]
[q] = [cy] + L · [sinθ   cosθ] · [v]

波浪型: v(t) = 0.11·sin(4πt)·sin(πt)
```

伪代码

```js
const [u,v] = shapePoints(shape)[i]      // 97 点: 直线 u=t-0.5, v=0, i = 采样点 i
const x = cx + L*(u*cosθ - v*sinθ)
const q = cy + L*(u*sinθ + v*cosθ)       // (x,q) = (沿轨, 横向)
```





#### 落点：把 (x,q) 变成轨面上的 3D 点 hit(x,q)

程序用平面 X=x（橙色半透明面）去切三角网：每个被切到的三角形得到一条线段，合起来就是“x处的断面”。再在断面里找q落在哪条线段，线性插值得到高度y。x和q都不变，只补出y。

<img src="./assets/image-20261216134339250.png" alt="image-20261216134339250" style="zoom:67%;" />

<img src="./assets/image-20261216104120741.png" alt="image-20261216104120741" style="zoom:67%;" />

数学：

```
t = (x − Aₓ)/(Bₓ − Aₓ)         P = A + t(B − A)
y(q) = y_a + (y_b − y_a)·(q − z_a)/(z_b − z_a)
```

```js
cuts = sliceTriangle(tri, x)         // 平面 X=x 切三角形 → 线段 (a,b)
// 交点: P = A + (x−A.x)/(B.x−A.x) · (B−A)
seg  = 断面中 [z_min, z_max] 包含 q 的线段
y    = seg.a.y + (seg.b.y−seg.a.y)·(q−seg.a.z)/(seg.b.z−seg.a.z)
return { point:[x,y,q], normal: 三角形法线 }
```

 

X=x 这一刀所对应的断面，在断面上找出q落在哪条线上。

虚线 = 从纸上的点 "落" 到轨面；红线 = 贴合轨面的 3D 折线。轨面在这里有弧度（横向凸）和小凹凸，所以折线是随面起伏的。同时记下每点所在三角形的法线 n，后面用。

```
点 30: (x,q) = (-3.977, -3.977)
切平面 X=-3.977 → 28 条线段
落点 P = (-3.977, -0.223, -3.977)
法线 n = (0.025, 0.995, -0.101)
```

<img src="./assets/image-20261216104614637.png" alt="image-20261216104614637" style="zoom:67%;" />

<img src="./assets/image-20261216105626157.png" alt="image-20261216105626157" style="zoom:67%;" />

<img src="./assets/image-20261216112326656.png" alt="image-20261216112326656" style="zoom:67%;" />





#### 校正：让”贴在面上量出来“的长度、角度等于输入

纸上画的长度，贴到起伏曲面上就边长了（弧长≠平面长）；角度也会歪，所以让程序循环最多 24 轮：：量出 3D 折线实际长度和首尾弦的角度，差多少就调多少（调 scale 和 angle），直到误差小于 0.5 µm 和 0.025°。

```
length = Σ‖Pᵢ − Pᵢ₋₁‖   // length 是弧线长度
scaleₙ₊₁ = scaleₙ · L_target / length
angleₙ₊₁ = angleₙ + (θ_target − θ_measured)
```

```js
for (pass = 0; pass < 24; pass++) {
  pts  = layout(angle, scale)         // 纸面点
  hits = pts.map(hit)                 // 落到轨面
  length = Σ |hits[i] − hits[i−1]|    // 3D 折线长
  angleErr = target − atan2(chord·transverse, chord·along)
  if (|length − target| ≤ 0.5µm && |angleErr| ≤ 0.025°) break
  angle += angleErr;  scale *= targetLen / length
}
```

<img src="./assets/image-20261216133734790.png" alt="image-20261216133734790" style="zoom:67%;" />



```
目标弧长 30 mm，目标角 45°
第0轮 angle=45.000° scale=30.0000 实测长=30.0822 mm 误差=82.24 µm
第1轮 angle=44.997° scale=29.9180 实测长=29.9992 mm 误差=-0.78 µm
第2轮 angle=44.997° scale=29.9188 实测长=30.0000 mm 误差=0.01 µm
→ 3 轮收敛
```

<img src="./assets/image-20261216133842862.png" alt="image-20261216133842862" style="zoom:67%;" />





#### 宽度：给每个点找左右两个边点

每个中心点要生成左右边点。先算当地走向 (dx,dq)，取与它垂直的方向，在**纸面上**左右各走一段 offset，再各自 hit() 回到轨面；测两点的**3D 距离**，小了就加大 offset、大了就减小（二分，22 轮）直到等于期望开口。

期望开口由半宽曲线决定：两头 0，中间 = 设定宽度。



数学

```
n̂ = (−dq, dx)/‖(dx,dq)‖         左 = (x,q) − o·s·n̂,  右 = (x,q) + o·(1−s)·n̂
width(o) = ‖P_L − P_R‖  → 二分求 width(o) = desired
```

代码

```js
halfW(t) = W/2 · sin(πt)^0.7 · (0.9 + 0.1·cos 12πt)
desired  = |t−0.5| ≤ 0.025 ? W : 2·halfW(t)
for (22 轮二分) {
  a = hit(x − dq·o·s,     q + dx·o·s)        // 左边点（各自落到轨面）
  b = hit(x + dq·o·(1−s), q − dx·o·(1−s))    // 右边点
  width = |a − b|   // 3D 距离
  width < desired ? low = o : high = o;  o = (low+high)/2
}
```



青/粉两条线就是裂纹的左右边缘，都精确贴在轨面上。两端 desired=0，左右点重合成一个尖点，所以裂纹两头是尖的。

<img src="./assets/image-20261216135508965.png" alt="image-20261216135508965" style="zoom:67%;" />

<img src="./assets/image-20261216135521009.png" alt="image-20261216135521009" style="zoom:67%;" />







#### 三角面：4 个边点 → 2 个三角形 → GLB

每个采样点贡献 2 个顶点（左、右）。

<img src="./assets/image-20261216140635768.png" alt="image-20261216140635768" style="zoom:67%;" />

相邻两对顶点围成一格，沿对角线拆成 2 个三角形，只写索引。

<img src="./assets/image-20261216141640947.png" alt="image-20261216141640947" style="zoom:67%;" />

<img src="./assets/image-20261216141700205.png" alt="image-20261216141700205" style="zoom:67%;" />

顶点沿所在面法线抬高 0.025 mm 防止和钢轨面重叠闪烁；最后用 GLTFExporter 导出成 GLB，当作一个半透明贴片叠到 Cesium 中的钢轨上，颜色是近黑色 0x171918。

<img src="./assets/image-20261216141731788.png" alt="image-20261216141731788" style="zoom:67%;" />

```
每格: (2i−2, 2i−1, 2i) 和 (2i−1, 2i+1, 2i)
共 97 个采样点 → 96 格 → 192 个三角形 / 条裂纹
```

代码

```js
positions.push(edgeL + n·0.025mm, edgeR + n·0.025mm)   // 顶点 2i, 2i+1
if (i) { 
    const n = 2*i;
  	indices.push(n−2, n−1, n,   n−1, n+1, n) 
}           // 格 4 个顶点拆成 2 个三角形，红、蓝高亮并标出索引，如 [58,59,60] 和 [59,61,60]
mesh = new Mesh(BufferGeometry(positions, indices), MeshBasicMaterial({color:0x171918}))
→ GLTFExporter → GLB → Cesium 叠加
```

