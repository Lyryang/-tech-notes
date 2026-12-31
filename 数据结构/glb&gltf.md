### 总图

glb = 一份目录（JSON） + 一整块连续字节（BIN）

glb文件也是gltf的单文件二进制打包。

![image-20261228105527065](./assets/image-20261228105527065.png)





### glb文件本体

五段字节

![image-20261228165324015](./assets/image-20261228165324015.png)

底部显示的是字节翻译、后实际显示的字符：glTF········



Header

```
前 4 字节 67 6C 54 46 = ASCII "glTF"（魔数）；接着版本号 02 00 00 00 = 2；最后是整个文件长度 = 744。

67 6C 54 46 02 00 00 00 E8 02 00 00
glTF···
```



JSON段头

```
4 字节长度 = 620，4 字节类型 4A 53 4F 4E = "JSON"。

6C 02 00 00 4A 53 4F 4E
l···JSON
```



JSON数据

```
字节翻译过来的内容就是 JSON chunk 全文

7B 22 61 73 73 65 74 22 3A 7B 22 76 65 72 73 69 6F 6E 22 3A 22 32 2E 30 22 7D 2C 22 73 63 65 6E 65 22 3A 30 2C 22 73 63 65 6E 65 73 22 3A 5B 7B 22 6E 6F 64 65 73 22 3A 5B 30 5D 7D 5D 2C 22 6E …
{"asset":{"version":"2.0"},"scene":0,"scenes":[{"nodes":[0]}],"n
```



BIN 段头

```
4 字节长度 = 96，4 字节类型 42 49 4E 00 = "BIN\0"。

60 00 00 00 42 49 4E 00
`···BIN·
```



BIN 数据

```
96 字节原始数字，没有任何分隔符和字段名。必须靠 JSON 里的 accessor / bufferView 才读得懂。

00 00 80 BF 00 00 00 00 00 00 80 BF 00 00 80 3F 00 00 00 00 00 00 80 BF 00 00 80 3F 00 00 00 00 00 00 80 3F 00 00 80 BF 00 00 00 00 00 00 80 3F 00 00 00 00 00 00 C0 3F 00 00 00 00 03 00 02 00 …
···············?···········?·······?···········?·······?········
```





### BIN数据

这里选中 t0 面：v4、v3、v2。

v2顶点 xyz 对应了24到35字节的数据，v3顶点的 xyz 对应了36到47字节的数据，v4顶点的 xyz 对应了48到59字节的数据



![image-20261228172857073](./assets/image-20261228172857073.png)





### JSON + BIN → 形状

glb 里几乎所有关系都是**“数组下标引用”**：`"mesh": 0` 就是 `meshes[0]`。

从左至右高亮的模块都是选中高亮三角形时，所查找的路径

![image-20261228173837792](./assets/image-20261228173837792.png)



JSON chunk 全文

```json
{
  "asset": {
    "version": "2.0"
  },
  "scene": 0,
  "scenes": [
    {"nodes": [0]}
  ],
  "nodes": [
    {"name": "roofs", "children": [1, 2]},
    {"name": "roof_A", "mesh": 0, "translation": [-1.5, 0, 0]},
    {"name": "roof_B", "mesh": 0, "translation": [1.5, 0, 0]}
  ],
  "meshes": [
    {"primitives": [{"attributes": {"POSITION": 0}, "indices": 1}]}
  ],
  "accessors": [
    {
      "bufferView": 0,
      "componentType": 5126,
      "count": 5,
      "type": "VEC3",
      "min": [-1, 0, -1],
      "max": [1, 1.5, 1]
    },
    {"bufferView": 1, "componentType": 5123, "count": 18, "type": "SCALAR"}
  ],
  "bufferViews": [
    {"buffer": 0, "byteOffset": 0, "byteLength": 60, "target": 34962},
    {"buffer": 0, "byteOffset": 60, "byteLength": 36, "target": 34963}
  ],
  "buffers": [
    {"byteLength": 96}
  ]
}
```





#### 1、顺着下标找

从入口开始。`"scene": 0` 的意思是：默认显示 `scenes[0]`。

<img src="./assets/image-20261228201523486.png" alt="image-20261228201523486" style="zoom: 67%;" />

`scenes[0].nodes = [0]`：这个场景的根是 `nodes[0]`。

<img src="./assets/image-20261228201545239.png" alt="image-20261228201545239" style="zoom: 67%;" />

`nodes[0]` 叫 roofs，没有 `mesh`，自己不画东西，只有两个孩子 `[1, 2]`。

<img src="./assets/image-20261228201724528.png" alt="image-20261228201724528" style="zoom: 67%;" />

`nodes[1]`（roof_A）写着 `"mesh": 0`：这里要画 `meshes[0]`。`translation` 先记下，最后才用。

<img src="./assets/image-20261228201852307.png" alt="image-20261228201852307" style="zoom:67%;" />

`meshes[0]` 给出两张“取货单”：顶点坐标看 `accessors[0]`，连接顺序看 `accessors[1]`。

<img src="./assets/image-20261228201931374.png" alt="image-20261228201931374" style="zoom:67%;" />





#### 2、读顶点 → 描点

取顶点。说明书写着：共 `5` 个，每个是 `VEC3`（3 个数），每个数是 `float32`。字节在 `bufferViews[0]`。

<img src="./assets/image-20261228202044812.png" alt="image-20261228202044812" style="zoom:67%;" />

`bufferViews[0]`：从 `buffers[0]`（就是 BIN）的第 `0` 字节起，切 `60` 字节。

<img src="./assets/image-20261228202114305.png" alt="image-20261228202114305" style="zoom:67%;" />

切下 12 字节，得到顶点 **v0 = (-1.0, 0.0, -1.0)**，在空间里描一个点。

12是通过两个字段算出来的：

```json
"type": "VEC3"          → 一个元素由 3 个数组成
"componentType": 5126   → 每个数是 float32，占 4 字节
                          3 × 4 = 12 字节
```

<img src="./assets/image-20261228202613482.png" alt="image-20261228202613482" style="zoom:67%;" />

切下 12 字节，得到顶点 **v1 = (1.0, 0.0, -1.0)**，在空间里描一个点。

切下 12 字节，得到顶点 **v2 = (1.0, 0.0, 1.0)**，在空间里描一个点。

切下 12 字节，得到顶点 **v3 = (-1.0, 0.0, 1.0)**，在空间里描一个点。

切下 12 字节，得到顶点 **v4 = (0.0, 1.5, 0.0)**，在空间里描一个点。

5 个点齐了，但现在只是散点，还不知道谁和谁相连。

<img src="./assets/image-20261228202723861.png" alt="image-20261228202723861" style="zoom:67%;" />





#### 3、读索引 → 连面

再取连接顺序。共 `18` 个，每个是 `SCALAR`（1 个数），类型 `uint16`。这些数不是坐标，是顶点编号。

<img src="./assets/image-20261228202832258.png" alt="image-20261228202832258" style="zoom:67%;" />

`bufferViews[1]`：从 BIN 第 `60` 字节起，切 `36` 字节。

<img src="./assets/image-20261228202912750.png" alt="image-20261228202912750" style="zoom:67%;" />

读出 3 个编号 **[3, 2, 4]**：把 v3、v2、v4 连成第 1 个三角形。

> 规范规定 `mode` 默认为 **4（TRIANGLES）**，也就是**每 3 个编号组成一个独立的三角形**。所以 18 个编号 ÷ 3 = 6 个三角形。

<img src="./assets/image-20261228203843563.png" alt="image-20261228203843563" style="zoom:67%;" />

读出 3 个编号 **[2, 1, 4]**：把 v2、v1、v4 连成第 2 个三角形。

读出 3 个编号 **[1, 0, 4]**：把 v1、v0、v4 连成第 3 个三角形。

读出 3 个编号 **[0, 3, 4]**：把 v0、v3、v4 连成第 4 个三角形。

出 3 个编号 **[0, 1, 2]**：把 v0、v1、v2 连成第 5 个三角形。

读出 3 个编号 **[0, 2, 3]**：把 v0、v2、v3 连成第 6 个三角形。

<img src="./assets/image-20261228203937791.png" alt="image-20261228203937791" style="zoom:67%;" />





#### 4、按节点摆放

形状读完了，现在摆放。回到 roof_A，把每个顶点加上它的 `translation`。

> 世界坐标 = 顶点坐标 + translation
> 例：塔尖 v4 (0.0, 1.5, 0.0) + (-1.5, 0.0, 0.0) = (-1.5, 1.5, 0.0)
> BIN 里的数字没有改。

<img src="./assets/image-20261228204054473.png" alt="image-20261228204054473" style="zoom:67%;" />

roof_B 也写着 `"mesh": 0`：同一份点和面，换个 `translation` 再画一次。**读取完成。**

<img src="./assets/image-20261228204126263.png" alt="image-20261228204126263" style="zoom:67%;" />



JSON chunk 全文对应

```json
{
  "asset": {
    "version": "2.0"
  },
  "scene": 0,  
  "scenes": [
    {"nodes": [0]}
  ],
  "nodes": [
    {"name": "roofs", "children": [1, 2]},  
    {"name": "roof_A", "mesh": 0, "translation": [-1.5, 0, 0]}, 
    {"name": "roof_B", "mesh": 0, "translation": [1.5, 0, 0]}
  ],
  "meshes": [
    {"primitives": [{"attributes": {"POSITION": 0}, "indices": 1}]} 
  ],
  "accessors": [
    {
      "bufferView": 0,
      "componentType": 5126,
      "count": 5,
      "type": "VEC3",
      "min": [-1, 0, -1],
      "max": [1, 1.5, 1]
    },
    {"bufferView": 1, "componentType": 5123, "count": 18, "type": "SCALAR"}
  ],
  "bufferViews": [
    {"buffer": 0, "byteOffset": 0, "byteLength": 60, "target": 34962},
    {"buffer": 0, "byteOffset": 60, "byteLength": 36, "target": 34963}
  ],
  "buffers": [
    {"byteLength": 96}
  ]
}
```

