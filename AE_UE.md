好，我按你的目标来定：

**目标：1 年内，完成可投递作品集，拿到偏 Unreal Engine Lighting TA / Rendering TA / 初级 Rendering Engineer 的面试机会。**

默认你的基础：

* 会一点 C/C++（你这块本来就不错）
* 熟悉 PC 和显卡基本概念
* 正在学 UE
* 能接受每周投入 **12~18 小时**

如果某周时间不够，可以把周期拉长，但顺序尽量别变。

---

# 全年路线总览

全年拆成 4 个阶段：

```text
Phase 1（Week 1–12）
数学 + 图形学基础

Phase 2（Week 13–24）
Shader + PBR + 渲染管线

Phase 3（Week 25–40）
UE 光照 / 后期 / 色彩科学

Phase 4（Week 41–52）
作品集项目开发 + 求职准备
```

---

# PHASE 1 — 数学 + 图形学基础（Week 1–12）

目标：

```text
建立图形学语言体系
```

---

# Week 1

## 内容

向量基础：

* Dot Product
* Cross Product
* Normalize
* Length

重点：

a\cdot b=|a||b|\cos\theta

---

## UE练习

用蓝图：

实现：

```text
Vector Dot Debug Visualization
```

例如：

角色朝向与光方向夹角可视化。

---

---

# Week 2

矩阵基础：

* 变换矩阵
* Rotation
* Translation
* Scale

重点：

MVP=Projection\cdot View\cdot Model

---

# Week 3

齐次坐标：

```text
local → world → view → clip → screen
```

理解渲染空间变换。

---

# Week 4

线性插值：

Lerp(a,b,t)=a+t(b-a)

在 Shader 里非常常见。

---

# Week 5

三角函数：

* sin
* cos
* atan2

用于：

* procedural animation
* wave shader
* wind effect

---

# Week 6

微积分轻量入门：

理解：

* derivative
* gradient

不用刷数学题。

只要理解：

```text
变化率是什么
```

---

# Week 7

图形学总览：

学习：

* Rasterization
* Ray Tracing
* Path Tracing

搞清楚区别。

---

# Week 8

GPU Pipeline 总览：

```text
CPU
→ Draw Call
→ Vertex Shader
→ Rasterizer
→ Pixel Shader
→ Frame Buffer
```

---

# Week 9

纹理系统：

* UV
* Mipmap
* Filtering
* Sampling

---

# Week 10

法线贴图：

理解：

* Tangent Space
* World Space Normal

---

# Week 11

Render Target

学习：

* Scene Capture
* Buffer Visualization

---

# Week 12

阶段小项目：

做一个：

### Mini Shader Playground

包含：

* UV动画
* Fresnel
* Emissive
* Panner

---

# PHASE 2 — Shader + PBR（Week 13–24）

这是最关键阶段。

---

# Week 13–14

HLSL入门。

语法：

```cpp
float3
float4
lerp
saturate
clamp
normalize
```

---

# Week 15

Lambert Diffuse

L_d=max(0,N\cdot L)

---

# Week 16

Blinn-Phong

---

# Week 17–18

Cook-Torrance BRDF

核心理解：

```text
roughness
metallic
specular
```

---

# Week 19

GGX

---

# Week 20

IBL：

Image Based Lighting

HDRI Lighting。

---

# Week 21

Reflection Probe

---

# Week 22

SSR / Screen Space Reflection

---

# Week 23

Deferred Rendering

理解：

```text
GBuffer
Albedo
Normal
Roughness
Depth
```

---

# Week 24

阶段项目：

做：

### PBR Material Study Scene

内容：

* 金属
* 木材
* 石材
* 陶瓷

4种材质球展示。

---

# PHASE 3 — Lighting + Color Science + Post Process（Week 25–40）

这是和你目标最贴近的一段。

---

# Week 25–26

UE Lighting：

* Directional Light
* Point Light
* Rect Light
* Sky Light

---

# Week 27

Lumen：

理解：

* GI
* Reflection
* Bounce Light

---

# Week 28

Exposure

---

# Week 29

HDR Pipeline

---

# Week 30

Gamma Workflow

重点：

```text
sRGB → Linear → Display
```

---

# Week 31

Tone Mapping

---

# Week 32

ACES

---

# Week 33

Color Temperature

---

# Week 34

Color Grading

LUT制作。

---

# Week 35

Bloom

Lens Dirt

---

# Week 36

Depth of Field

---

# Week 37

Volumetric Fog

---

# Week 38

Atmosphere & Sky

---

# Week 39

Movie Render Queue

---

# Week 40

阶段项目：

做：

### Cinematic Lighting Breakdown Scene

要求：

```text
白天版本
黄昏版本
夜景版本
```

三套灯光。

---

# PHASE 4 — 作品集（Week 41–52）

---

# 项目 1（Week 41–44）

## Lighting Showcase

目标：

电影级灯光表现。

推荐：

室内场景：

* hallway
* apartment
* sci-fi corridor

---

# 项目 2（Week 45–48）

## Material LookDev Project

做材质展示：

* Gold
* Rusted Metal
* Fabric
* Skin

---

# 项目 3（Week 49–51）

## Technical Breakdown Project

这是面试杀手项目。

做完整 Breakdown：

包括：

* Shader Graph
* Lighting setup
* Exposure
* ACES pipeline
* GPU profiler截图
* Optimization思路

---

# Week 52

整理作品集。

推荐结构：

---

## Portfolio

### Project 01 — Cinematic Lighting

6~8张图

---

### Project 02 — Material Study

材质球转台视频

---

### Project 03 — Technical Breakdown

节点图 + 技术说明

---

### Project 04 — UE Experiment Lab

展示：

* Fog
* GI
* Tonemapping
* Exposure tests

---

# 一周时间建议

如果工作日也学：

推荐：

```text
周二：理论（2h）
周三：实践（2h）
周四：Shader练习（2h）
周六：项目制作（4~6h）
周日：复盘（2h）
```

---

# 每周输出习惯（很重要）

建议建立一个：

### Rendering Journal

记录：

```text
本周学了什么
遇到什么坑
怎么解决
截图
节点图
参数记录
```

到年底：

这会直接变成作品集素材。

---

如果你愿意，我下一步可以直接给你拆：

## 第1个月详细执行表（精确到每天学什么）
