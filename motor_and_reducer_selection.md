- [选型参数计算](#1-选型参数计算)

# 1 选型参数计算

参考

- [才不是青铜的知乎回答](https://www.zhihu.com/question/307238057/answer/1640331755)
- [麦克纳姆轮介绍](https://www.zhihu.com/tardis/zm/art/633722104?source_id=1003)

**已知条件**

小车及载重质量M=70**（kg）**

重力常数**g=9.8N/kg**

滚动阻力系数 **f=0.2（参考：**[**麦克纳姆轮介绍**](https://www.zhihu.com/tardis/zm/art/633722104?source_id=1003)**）**

小车行驶速度 **v（km/h）**

车轮半径 **r=0.0762（m）**

小车迎风面积**A（㎡）**

空气阻力系数**C**

空气密度**ρ=1.225kg/m³**

减速器减速比 **i**

机械传动效率**μ**

**计算**

电机扭矩**T（N·m）**

电机转速 **n（RPM）**

电机功率**P（kW）**

## 1.1 计算电机总扭矩

$$T=(m\times g\times f+\frac{C\times A\times v^2}{21.15})\times r\div i \div \mu$$

空气阻力可以忽略，只计算轮子阻力。

先计算除电机自带减速器外无减速器的情况，即$i$、$\mu$均为1.

可得

$$T=70\times 9.8\times 0.2\times 0.0762=10.45(N\cdot m)$$

## 1.2 计算电机转速

$$n=\frac{v\times 1000/60}{2\times \pi\times r}\times i=\frac{v\times i}{0.377\times r}$$

还是按$i=1$进行计算：（速度也按$v=1m/s$进行计算，如有需要可以直接翻倍）

$$n=\frac{3.6}{0.377\times 0.0762}=125.3(rpm)$$

## 1.3 计算电机功率

$$P=\frac{T\times n}{9549}=\frac{10.45\times 125.3}{9549}=0.137(kW)$$

## 1.4 选用参数总结

扭矩及功率除以4，留有30%的冗余，将电机选型参数定为：

$$额定扭矩不小于3.4N\cdot m，额定转矩下转速不小于125rpm，额定功率不小于0.0445kW$$

# 2 现有底盘电机、减速器和轮子方案



## 2.1 现有电机方案

GM6020空心轴内径18mm，外径22mm

连接件输出轴直径10mm

联轴器10mm-12mm

## 2.2 现用减速器型号及参数

型号：LGU75-5SLD

减速比：1/5

最大输出扭矩：1236N·cm（12N·m）

输出轴：1.2cm（0.012m）

扭矩-转速曲线：

<img width="339" alt="LGU75-5SLD减速器扭矩-转速曲线" src="https://github.com/tinkerfuroc/tk23_ws/assets/46160376/ce6ed068-c551-441b-ae99-188c0c683dc4">

http://www.gootran.com/cn/new/matex-planetary-gear-powers-a-small-mobility.html

<img width="651" alt="Mutex行星齿轮说明" src="https://github.com/tinkerfuroc/tk23_ws/assets/46160376/044f67e5-2ad5-4946-b351-adaa4b2729c6">

## 2.3 轮子

大轮直径：152.4mm，宽：44mm

<img width="485" alt="RM麦轮" src="https://github.com/tinkerfuroc/tk23_ws/assets/46160376/1ce0c8af-9495-4ce6-a126-644966b55751">

# 3 电机对比表格

|                | 额定转矩（最大持续）[N·m] | 最大瞬时扭矩[N·m] | 额定转矩下最大转速[rpm] | 最大转速[rpm] | 功率（kW） | 备注           |
| -------------- | ------------------------- | ----------------- | ----------------------- | ------------- | ---------- | -------------- |
| M3508          | 3                         |                   | 469                     |               |            | 曾用           |
| GM6020         | 1.2                       |                   | 132                     |               |            | 现用           |
| **Cyber Gear** | **4**                     | **12**            | **240**                 | **296**       | **0.162**  | **可尝试使用** |
| Unitree A1     |                           | 33.5              |                         | 401           |            |                |

## 3.1 电机计划采用方案

先前的方案需要考虑减速比及损耗，因此需要留出更多的冗余量。

小米CyberGear已满足需求，因此考虑先测试这款电机不用减速器直连的效果。
