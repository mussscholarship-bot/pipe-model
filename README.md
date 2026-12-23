# 管网模型工作台

把供水管网 GIS 数据修复成可计算的 EPANET 模型，并分析压力、关管影响、消防流量、水龄和改造方案。

在线使用：https://mussscholarship-bot.github.io/pipe-model/

也可以下载 `index.html`，直接用浏览器打开。管网文件只在本机处理，不会上传；只有显示底图时才需要联网。

模型未经实测校核时，结果只适合初步分析，不能直接用于设计或调度决策。

## 数据与软件来源

- Turangi 供水管线：[Taupō District Council](https://www.arcgis.com/home/item.html?id=0845aaa0661e49fe9f126ed63505b111)，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，有改动。水库水头和用水量为假设值，结果不代表当地实际供水情况。
- 高程：Copernicus DEM GLO-90。
- Net3：EPANET 官方示例管网（美国环境保护署）。
- 底图：OpenFreeMap、OpenMapTiles、OpenStreetMap；卫星图为 EOX Sentinel-2 cloudless 2016。
- 第三方软件许可见 `THIRD_PARTY_LICENSES.txt`。
