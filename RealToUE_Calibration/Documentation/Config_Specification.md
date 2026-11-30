# Config 配置规范（Config Specification）

> 项目：RealToUE_Calibration  
> 文档版本：V1.1  
> 状态：配置结构与工程约定已明确；实验数值和 UE 实际行为仍按验证结果逐项确认  
> 适用环境：Unreal Engine 5.9.0，Deferred Rendering，D3D12，Windows 11 x86_64  
> 配置组织：分层 JSON  
> 配置管理：Python 生成、校验、组合和管理 JSON  
> 第一阶段场景：基础自动曝光（AE）测试场景

---

## 1. 目的与范围

本规范定义项目配置文件的组织方式、字段语义、配置组合规则、Python 管理流程和校验要求。目标是让每次 UE 实验都能由一组可追溯的配置确定，并能还原该次运行实际生效的参数。

本规范只确定配置系统的结构和行为，不代表实验参数已经确定。所有尚未由用户确认或尚未通过 UE5.9 实测的数值，均保持未配置状态；不得为了让 JSON 看起来完整而填入猜测值。

### 1.1 已确认的设计决策

| 项目 | 决策 |
|---|---|
| 配置格式 | JSON |
| 文件组织 | 分层 JSON，按职责拆分 |
| 配置管理 | Python 负责生成、校验、组合和管理 JSON |
| 人工编辑 | 允许人工编辑 JSON，但必须经过同一套校验 |
| 第一阶段场景 | 基础 AE 测试场景 |
| UE 核心执行 | C++ 读取最终运行配置并应用到 UE |
| 配置追溯 | 每次运行保存完整的生效配置快照 |

### 1.2 本阶段不纳入配置范围

- 室内/室外人像场景库。
- 大规模随机场景生成与自动搜索。
- 手机相机完整 AE 算法复刻。
- 未经验证的 UE 内部曝光字段。
- 与第一阶段基础 AE 验证无关的复杂材质、后期和灯光参数。

---

## 2. 配置系统总体结构

### 2.1 建议目录

在仓库现有 `Config/` 目录下采用以下结构：

```text
Config/
├── Project.json
├── Scene/
│   └── AE_Basic_Scene.json
├── Camera/
│   └── Camera_Default.json
├── Lighting/
│   └── Lighting_Default.json
├── Exposure/
│   └── Histogram_AE.json
├── Capture/
│   └── Capture_Default.json
├── Experiments/
│   ├── AE01_Baseline.json
│   ├── AE02_Light_025.json
│   ├── AE03_Light_050.json
│   ├── AE04_Light_200.json
│   ├── AE05_Light_400.json
│   └── AE06_Light_Combination.json
└── Schemas/
    ├── common.schema.json
    ├── project.schema.json
    ├── scene.schema.json
    ├── camera.schema.json
    ├── lighting.schema.json
    ├── exposure.schema.json
    ├── capture.schema.json
    └── experiment.schema.json
```

说明：

- `Project.json` 保存项目级环境基线。
- `Scene/`、`Camera/`、`Lighting/`、`Exposure/`、`Capture/` 保存可复用的基础配置。
- `Experiments/` 只描述一次实验引用哪些基础配置，以及本实验改变什么变量。
- `Schemas/` 保存 JSON Schema。Schema 是字段结构与类型约束，不是实验参数文件。
- 上述文件是目标组织结构，不表示本次文档提交会自动创建这些 JSON 文件。

### 2.2 配置组合关系

Python 根据实验文件中的配置引用，读取各层配置并组合为一次运行的最终配置：

```text
Project
  └── Experiment
        ├── Scene
        ├── Camera
        ├── Lighting
        ├── Exposure
        └── Capture
              ↓
       Python 加载与校验
              ↓
       Resolved Config（完整生效配置）
              ↓
       UE C++ 读取并应用
              ↓
       Config Snapshot + Runtime Logs + EXR
```

配置文件之间通过明确的配置 ID 或相对路径关联，不依赖文件扫描顺序，也不依赖“目录中恰好只有一个 JSON 文件”。

---

## 3. 通用字段与数据约定

### 3.1 通用元信息

每个独立配置文件均应包含：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| schema_version | string | 是 | 对应配置结构版本，例如配置 schema 的版本号 |
| config_id | string | 是 | 配置唯一标识，在同类配置中唯一 |
| config_name | string | 是 | 便于阅读的名称 |
| description | string | 否 | 配置用途与注意事项 |
| config_version | string | 是 | 该配置内容的版本 |
| status | string | 是 | draft、validated 或 approved |
| created_at | string | 否 | ISO 8601 时间 |
| notes | string | 否 | 变更说明或验证备注 |

状态含义：

- `draft`：草稿，允许字段尚未确认；不得直接启动正式实验。
- `validated`：通过结构、类型、引用和约束校验；不等于实验参数已获得物理正确性验证。
- `approved`：用户确认可用于指定实验阶段。该状态不能由 Python 自动推断或擅自提升。

### 3.2 命名与单位

- 字段名统一使用英文 `snake_case`。
- 场景世界坐标长度统一使用厘米（cm），与 UE 世界坐标单位保持一致；Python、JSON 和 UE C++ 之间不进行隐式米/厘米换算。传感器尺寸、焦距等光学参数仍使用其行业单位（例如 mm），字段名或说明必须明确单位。
- 角度使用度（degree）。
- 时间使用秒（s）；帧数使用整数（frames）。
- 百分比字段使用 0–100 的数值，并在字段名或说明中明确 percent。
- EV100 使用曝光值单位，不得与曝光补偿的 UI 显示格式混淆。
- 灯光强度必须同时记录数值和单位；不同 Light Type 的单位不可互换。
- 分辨率使用整数像素。
- 色彩值必须声明色彩基色/色域、传递函数和数值范围；不能只写一个 RGB 三元组而不说明其含义。
- 文档与 JSON 配置文件统一使用 UTF-8 编码；字段命名使用英文 `snake_case`，显示名称和说明可使用中文。

#### 3.3.1 颜色数据表达

颜色相关字段至少应能区分以下概念：

- `primaries` / `color_gamut`：颜色基色或色域；本项目处理方向为 Rec.709。
- `transfer_function`：传递函数，例如 `linear`、`sRGB` 或经验证采用的其他编码。不能仅因色域为 Rec.709 就自动推断传递函数。
- `is_linear`：当前数值是否处于线性光域；若字段与 `transfer_function` 可推导关系不一致，校验失败。
- `value_range`：数值范围及数据类型，例如浮点 HDR 或归一化整数范围。

RAW/DNG 解码后的数据、UE 捕获数据和后续分析数据应分别记录其实际色彩语义。统一到 Rec.709 的处理方向不意味着可以跳过白平衡、相机色彩变换或传递函数转换的定义。

## 3.3 未确定值的表达

- 对尚未确定的可选字段，使用 `null` 或暂不提供该字段，具体由 Schema 约束。
- 不允许用 `0`、`-1` 或空字符串冒充“尚未确定”。
- 必填且启动实验所需的参数若为 null，Python 应阻止该实验进入可执行状态。
- 对 UE 当前构建中尚未验证可读取的运行时状态，记录在 Runtime/Observation 数据中为 unavailable/null，不得将估算值填入内部状态字段。

### 3.5 配置文件与生效快照的区别

源配置文件用于复用和维护；生效快照用于审计单次运行。

每次实验开始前，Python 必须生成完整的 Resolved Config，至少包含：

- 所有被引用配置的完整展开内容；
- 实验级覆盖值；
- 最终采用的单位和枚举值；
- 配置文件版本；
- 配置文件内容哈希；
- Schema 版本；
- 生成时间；
- 对应的 experiment_id 和 run_id。

运行过程中不得直接修改该次运行的快照。需要调整参数时，应生成新配置版本或新实验配置。

---

## 3.4 已明确的工程约定与实验基线

以下约定作为 V1.1 的配置规范基线，不需要在每个实验文件中重复声明：

| 项目 | 约定 | 说明 |
|---|---|---|
| 配置编码 | UTF-8 | JSON 和项目文档统一编码 |
| 字段命名 | 英文 `snake_case` | 人类可读名称可使用中文 |
| 场景长度 | cm | 与 UE 世界坐标单位一致；光学参数保留行业单位并明确标注 |
| 角度 | degree | 姿态角统一使用度 |
| 时间 | s | 帧数使用整数 frames |
| 图像尺寸 | pixel | 分辨率使用整数像素 |
| 色彩基色/色域 | Rec.709 | 作为统一处理方向；不等同于传递函数 |
| 配置快照 | 每次运行生成不可变快照 | 记录来源、版本、哈希和解析结果 |
| 实验文件 | 只声明基线引用和实验差异 | 不复制基础配置，不因无关规范修订而整体重写 |

灯光强度不设置跨 Light Type 的统一单位。每种灯光必须依据 UE 对应属性的实际语义记录 `intensity` 与 `intensity_unit`；单位及映射在实现时以 UE5.9 当前构建的属性定义和实测为准。

### 自动曝光首轮对比基线

- 使用 UE 原生 Histogram Metering。
- 首轮不启用 Metering Mask。
- AE01–AE06 使用同一份基础 Exposure Config；对比期间 Histogram Low/High、Min/Max EV100、Exposure Compensation、Speed Up/Down 保持不变。
- AE01–AE06 的设计变量是照明条件/光源组合。除实验明确声明的照明差异外，场景、相机、曝光和捕获配置保持一致。
- Exposure Compensation 建议以 `0 EV` 作为首轮中性基线候选，但在用户明确确认并写入基础 Exposure Config 前，不视为已批准数值。
- Histogram Low/High、Min/Max EV100、Speed Up/Down、收敛阈值等具体数值仍待用户确认或 UE5.9 实测；本规范不预填猜测值。

### 实验文件的稳定性与变更规则

1. 实验文件只保存配置引用、实验 ID、重复次数、受控变量、改变变量、必要的局部 override 和验收判据。
2. AE02–AE05 的灯光倍率是相对基础 Lighting Config 中指定灯光的派生操作；保留基准强度，并同时记录倍率和解析后的强度。
3. 修改共享基线时，优先更新对应基础配置及其版本，不批量重写 AE01–AE06。
4. 只有当实验变量定义、配置引用或验收逻辑本身发生变化时，才修改对应实验文件；每次修改记录原因。
5. 历史 run 的 Resolved Config 不受源配置后续修改影响。

## 4. 各层配置字段

## 4.1 Project Config：项目基线

文件：`Config/Project.json`

| 字段 | 类型 | 必填 | 说明 |
|---|---|---:|---|
| project_id | string | 是 | 项目标识 |
| project_name | string | 是 | 项目名称 |
| ue_version | string | 是 | UE 版本 |
| ue_build | string | 是 | 完整 UE 构建标识 |
| rendering_pipeline | string | 是 | 渲染路径，例如 deferred |
| rhi | string | 是 | 图形 RHI，例如 D3D12 |
| platform | string | 是 | 目标平台 |
| config_schema_version | string | 是 | 当前配置 Schema 版本 |
| python_version | string/null | 否 | 实际运行时 Python 版本 |
| raw_tool | object/null | 否 | RAW 工具名称、版本或 Git commit |
| color_pipeline | object | 是 | 项目统一色彩处理约定，必须分别描述 primaries/gamut、transfer_function、数据是否为线性值及各处理阶段 |

注意：

- UE 版本和构建标识应与实际运行环境核对，不允许 Python 自动把版本号改成“当前最新版”。
- Python 版本和 Raw-Alchemy 版本在安装环境确定后再锁定。
- `color_pipeline` 至少要分别描述参考数据、UE 输出和分析阶段的色彩基色/色域、传递函数及线性状态。当前统一处理方向采用 Rec.709 基色/色域；不得把“Rec.709”作为一个含糊字段同时代表基色和传递函数。线性 Rec.709 primaries 与 sRGB/Rec.709 OETF 等编码必须区分，具体转换链路按实际输入/输出阶段确定并记录。

## 4.2 Scene Config：基础测试场景

文件：`Config/Scene/AE_Basic_Scene.json`

第一阶段只配置可控、可复现的基础曝光场景，不建立人像场景库。

建议场景组成：

| 对象 | 用途 | 配置关注点 |
|---|---|---|
| 18% 灰参考物 | 观察中灰区域响应 | 材质反射属性、尺寸、位置、朝向 |
| 白色参考球 | 观察高亮区域 | 材质、位置、尺寸 |
| 黑色参考球 | 观察暗部区域 | 材质、位置、尺寸 |
| 漫反射地面 | 提供稳定背景与空间参照 | 材质、尺寸、位置 |
| 背景/环境 | 控制画面背景亮度 | 材质、颜色、环境设置 |
| Directional Light | 基础方向光 | 强度、颜色、方向 |
| Rect Light | 局部光源 | 强度、颜色、位置、尺寸、方向 |
| Cine Camera | 固定观察视角 | 引用 Camera Config |

Scene Config 字段建议：

| 字段 | 类型 | 说明 |
|---|---|---|
| scene_id | string | 场景唯一标识 |
| scene_type | string | 第一阶段固定为基础 AE 测试类型 |
| map_asset | string | UE Map 资产路径；创建后填写 |
| objects | array | 场景对象定义或 UE 资产引用 |
| reference_targets | array | 灰卡、白球、黑球等参考目标 |
| background | object | 背景配置 |
| environment | object | 环境配置 |
| material_parameters | object/array | 受控材质参数 |
| fixed_geometry | boolean | 是否固定几何结构 |
| notes | string | 场景说明 |

对象定义应优先引用 UE 资产或稳定的对象 ID。不要在配置中重复保存完整材质节点图或蓝图逻辑。

## 4.3 Camera Config：相机

文件：`Config/Camera/Camera_Default.json`

| 字段 | 类型 | 说明 |
|---|---|---|
| camera_id | string | 相机唯一标识 |
| camera_type | string | CineCamera 或项目确认的相机类型 |
| location | object | 位置，包含 x/y/z 与单位 |
| rotation | object | 姿态，包含 pitch/yaw/roll 与角度单位 |
| focal_length_mm | number | 焦距，mm |
| sensor_width_mm | number | 传感器宽度，mm |
| sensor_height_mm | number | 传感器高度，mm |
| aperture_f_number | number/null | 光圈参数；只有实际链路需要且验证后才配置 |
| focus_distance | number/null | 对焦距离及单位 |
| resolution_x | integer | 水平分辨率 |
| resolution_y | integer | 垂直分辨率 |
| projection_mode | string | 投影模式 |
| notes | string | 说明 |

相机参数应区分“用于确定构图/视场的参数”和“用于物理相机曝光的参数”。第一阶段验证 Histogram AE 时，不得把未经验证的光圈/快门/ISO 字段当作 Histogram AE 的直接控制参数。

## 4.4 Lighting Config：灯光

文件：`Config/Lighting/Lighting_Default.json`

灯光配置应支持多盏灯，但每盏灯必须有稳定 ID。

| 字段 | 类型 | 说明 |
|---|---|---|
| lighting_id | string | 灯光组唯一标识 |
| lights | array | 灯光列表 |
| light_id | string | 单盏灯唯一标识 |
| light_type | string | Directional、Point、Spot、Rect 等 |
| enabled | boolean | 是否启用 |
| intensity | number | 强度数值 |
| intensity_unit | string | 对应 Light Type 的强度单位 |
| color | object | 颜色数值及色彩空间 |
| temperature_kelvin | number/null | 色温；启用时需定义与颜色参数的优先关系 |
| location | object/null | 位置及单位 |
| rotation | object/null | 方向及角度单位 |
| attenuation_radius | number/null | 衰减半径及单位，适用于相关灯光类型 |
| source_width | number/null | 光源宽度及单位，适用于 Rect Light |
| source_height | number/null | 光源高度及单位，适用于 Rect Light |
| notes | string | 说明 |

约束：

- 不同 Light Type 的强度单位必须分别校验。
- 不适用的字段使用 null 或省略，不得将无意义字段传给 UE。
- 色温与 RGB/Linear Color 同时存在时，必须在实现规范中确定优先级；在优先级确定前，不允许两者同时作为有效控制输入。
- 实验配置对灯光强度做倍率变化时，倍率必须作用于明确的基准灯光参数，不得覆盖或丢失原始基线。

## 4.5 Exposure Config：自动曝光

文件：`Config/Exposure/Histogram_AE.json`

第一阶段使用 UE 原生 Histogram Metering / Histogram Auto Exposure。

| 字段 | 类型 | 说明 |
|---|---|---|
| exposure_config_id | string | 曝光配置唯一标识 |
| metering_mode | string | Histogram |
| histogram_low_percent | number | 直方图低端裁剪百分比 |
| histogram_high_percent | number | 直方图高端裁剪百分比 |
| min_ev100 | number | 自动曝光下限 |
| max_ev100 | number | 自动曝光上限 |
| exposure_compensation | number | 曝光补偿 |
| speed_up | number | 变亮方向的适应速度参数，最终映射需核对 UE5.9 |
| speed_down | number | 变暗方向的适应速度参数，最终映射需核对 UE5.9 |
| metering_mask | object/null | 第一阶段暂不启用 |
| adaptation | object | 收敛观察配置 |

`adaptation` 建议字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| enabled | boolean | 是否启用收敛判定 |
| observation_source | string | 公开 API、引擎只读扩展或黑盒输出响应 |
| consecutive_frames | integer | 连续满足稳定条件的帧数 |
| threshold | number | 稳定变化阈值 |
| threshold_unit | string | 阈值对应的量纲/观测量 |
| max_wait_time_sec | number | 最大等待时间 |
| sample_interval_frames | integer | 观测采样间隔 |

约束：

1. Histogram Low/High、Min/Max EV100、Exposure Compensation、Speed Up/Down 在同一轮对比实验中保持固定，除非实验目标明确要求研究该参数。
2. 第一阶段不启用 Metering Mask。
3. Histogram AE 的具体数值由用户确认后填写；本规范不提供猜测默认值。Exposure Compensation 的 0 EV 仅作为首轮中性基线候选，须经用户明确批准后才能写入实际 Exposure Config。
4. 字段到 UE5.9 属性/API 的映射必须通过当前引擎头文件、源码或编译运行验证。未经验证的字段映射不能标记为 approved。
5. `observation_source` 必须标明真实来源。若采用黑盒响应测量，输出字段应命名为 estimated_output_response 等，不得伪装为 Target EV100 或 Actual EV100。
6. `threshold` 必须与观测量匹配；不能在未说明单位的情况下比较 EV、亮度比值和像素差。

## 4.6 Capture Config：图像捕获

文件：`Config/Capture/Capture_Default.json`

| 字段 | 类型 | 说明 |
|---|---|---|
| capture_config_id | string | 捕获配置唯一标识 |
| output_format | string | 第一阶段主要使用 EXR |
| capture_stage | string | 实际捕获阶段，完成 UE 接口验证后填写 |
| resolution_x | integer | 输出宽度 |
| resolution_y | integer | 输出高度 |
| capture_interval_frames | integer | 捕获间隔 |
| capture_count | integer | 捕获数量 |
| warmup_frames | integer | 捕获前预热帧数 |
| save_exposure_data | boolean | 是否保存曝光观测数据 |
| save_runtime_log | boolean | 是否保存运行日志 |
| save_config_snapshot | boolean | 是否保存生效配置快照 |
| output_directory | string | 输出根目录或相对路径 |
| color_space | string | 输出色彩空间 |
| transfer_function | string | 输出传递函数 |
| includes_pre_exposure | boolean/null | 是否包含 Pre-Exposure，验证前保持 null |
| post_process_applied | object | Tonemapping/Color Grading 等处理状态 |

约束：

- EXR 格式不等于 Scene Linear；必须记录捕获阶段。
- `includes_pre_exposure` 在完成 M1 验证前不得猜测填写 true/false。
- 捕获阶段、Pre-Exposure 和后处理状态必须在 Runtime 元数据中记录实际值。
- 分辨率应与 Camera Config 一致；若允许覆盖，必须明确最终以哪一层为准。第一阶段建议由 Camera Config 作为唯一分辨率来源，Capture Config 只声明捕获行为。

## 4.7 Experiment Config：实验定义

文件：`Config/Experiments/AExx_*.json`

Experiment Config 不重复粘贴整套场景参数，而是引用各层配置，并描述实验变量。

| 字段 | 类型 | 说明 |
|---|---|---|
| experiment_id | string | 实验唯一标识，例如 AE01 |
| experiment_name | string | 实验名称 |
| description | string | 实验目的 |
| status | string | draft、validated 或 approved |
| repeat_count | integer | 重复次数 |
| project_config | string | Project 配置引用 |
| scene_config | string | Scene 配置引用 |
| camera_config | string | Camera 配置引用 |
| lighting_config | string | Lighting 配置引用 |
| exposure_config | string | Exposure 配置引用 |
| capture_config | string | Capture 配置引用 |
| controlled_variables | array | 本实验固定的变量 |
| changed_variables | array | 本实验主动改变的变量 |
| overrides | object | 仅允许覆盖明确列出的字段 |
| acceptance_criteria | object | 实验成功/失败判据 |
| notes | string | 备注 |

第一阶段实验矩阵：

| ID | 实验名称 | 改变因素 | 保持固定 |
|---|---|---|---|
| AE01 | Baseline | 基准条件 | 所有基础配置 |
| AE02 | Light 0.25x | 基准灯光强度倍率 0.25 | 场景、相机、AE、捕获 |
| AE03 | Light 0.50x | 基准灯光强度倍率 0.50 | 场景、相机、AE、捕获 |
| AE04 | Light 2.00x | 基准灯光强度倍率 2.00 | 场景、相机、AE、捕获 |
| AE05 | Light 4.00x | 基准灯光强度倍率 4.00 | 场景、相机、AE、捕获 |
| AE06 | Light Combination | 光源组合方式 | 相机、AE、捕获及其他非研究变量 |

以上倍率是既定实验矩阵中的变量定义，不代表基准灯光强度数值已经确定。AE06 的具体灯光组合应在基础场景搭建并确认后再定义。

---

## 5. 配置引用、覆盖与合并规则

为避免不同文件之间产生隐式冲突，Python 配置管理器必须执行固定合并规则。

### 5.1 加载顺序

1. 读取 Project Config。
2. 读取 Experiment Config。
3. 根据实验引用读取 Scene、Camera、Lighting、Exposure、Capture Config。
4. 检查所有引用存在且类型正确。
5. 按配置层级组合。
6. 应用 Experiment Config 中明确声明的 overrides。
7. 执行完整配置校验。
8. 生成不可变的 Resolved Config 快照。
9. 校验通过且状态满足启动条件后，才允许将配置交给 UE。

### 5.2 覆盖规则

- 默认情况下，基础配置只允许被实验文件中显式声明的 overrides 覆盖。
- 不允许通过任意深度的无约束字典合并静默覆盖字段。
- 每个 override 必须记录目标字段、原始值、新值和覆盖理由。
- 对不允许覆盖的字段（例如 UE 构建标识、Schema 版本、观测数据来源等）直接报错。
- 对同一参数出现多处定义且没有明确优先级的情况，校验失败，不采用“最后写入者获胜”。
- 灯光倍率属于派生操作：保留基准 intensity，另记录 multiplier 和 resolved_intensity，不能只保存计算后的结果。

### 5.3 实验隔离

- 每个 run_id 使用独立的最终配置快照和输出目录。
- 运行中的配置不得被后续实验修改。
- 重复实验使用同一份生效配置，除 run_id、时间戳等运行身份字段外，实验参数应一致。
- 实验重复次数由 Experiment Config 定义；重复运行之间的差异应能被明确识别。

---

## 6. Python Config Manager 设计

建议在 `Tools/Python/` 下建立配置管理工具。初期保持轻量，不需要 GUI，也不需要数据库。

### 6.1 建议职责划分

| 组件 | 职责 |
|---|---|
| ConfigLoader | 读取 JSON，检查文件是否存在、编码和 JSON 语法 |
| ConfigResolver | 根据 Experiment 引用加载并组合各层配置 |
| ConfigValidator | 执行 JSON Schema、引用关系和跨文件约束校验 |
| ConfigGenerator | 按模板生成新配置文件，避免手工复制遗漏字段 |
| ConfigSnapshot | 输出完整生效配置、哈希和来源信息 |
| ConfigCLI | 提供命令行入口，供用户检查、生成和解析配置 |

建议初始文件：

```text
Tools/Python/
└── config_manager/
    ├── __init__.py
    ├── cli.py
    ├── loader.py
    ├── resolver.py
    ├── validator.py
    ├── generator.py
    ├── snapshot.py
    └── requirements.txt
```

这是建议的逻辑拆分；实现时可以先合并为少量文件，不要求一开始就建立所有模块。

### 6.2 命令行行为

第一阶段至少支持：

| 命令行为 | 作用 |
|---|---|
| validate | 校验指定配置或整个配置目录 |
| resolve | 根据 experiment_id 生成完整生效配置 |
| generate | 从模板生成指定类型的新配置 |
| show | 打印最终生效配置，便于人工检查 |
| snapshot | 将最终配置写入指定 run 目录并计算哈希 |

命令行接口的具体参数格式在实现时确定，不在本规范中锁定。

### 6.3 校验分层

**第一级：JSON 语法校验**
- 文件可读、UTF-8 编码有效。
- JSON 语法正确。
- 不允许重复键导致解析结果不确定。

**第二级：Schema 校验**
- 必填字段存在。
- 字段类型正确。
- 枚举值合法。
- 数值范围、数组长度和对象结构符合定义。
- 不允许未声明字段悄悄进入生效配置；确需扩展时先更新 Schema。

**第三级：跨文件语义校验**
- Experiment 引用的配置文件存在。
- 引用的配置类型与字段相符。
- Camera 与 Capture 分辨率一致。
- 灯光字段与 Light Type 匹配。
- Histogram Low Percent 小于 High Percent。
- Min EV100 不大于 Max EV100。
- 收敛阈值具有明确单位和对应观测源。
- 实验 overrides 只涉及白名单字段。
- 所有正式实验所需字段均已填写且状态已获批准。

**第四级：UE 运行前校验**
- UE 版本和构建标识匹配。
- 必需资产路径存在或能被 UE 解析。
- 参数能够映射到当前 UE5.9 接口。
- 捕获设置与当前已验证的捕获路径兼容。
- 不支持或未验证的字段不得静默忽略。

### 6.4 失败策略

- 校验失败时返回非零退出码，并指出文件、字段路径、错误原因。
- 不自动修复、不静默填默认值、不自动删除未知字段。
- 只有明确标记为可选的字段才能缺省。
- 任何无法映射到 UE 的配置项都应报错或明确记录为未应用，不能假装已经生效。

---

## 7. 配置状态与实验启动门槛

配置状态分为三个层面，不能混为一谈：

| 状态 | 含义 | 是否允许正式运行 |
|---|---|---|
| draft | 字段或数值仍在设计/确认中 | 否 |
| validated | 结构、引用、类型和约束校验通过 | 仍需确认批准状态 |
| approved | 用户确认该配置可用于目标实验 | 是，且需通过运行前校验 |

Schema 校验通过只说明配置结构正确，不代表物理参数合理，也不代表 UE 已正确应用。

启动正式实验前，必须同时满足：
1. Experiment Config 状态为 approved。
2. 所有引用配置均存在且已通过校验。
3. 必填实验参数没有 null 或缺失。
4. UE 版本/构建与 Project Config 一致。
5. UE 运行前校验通过。
6. 已生成并保存 Resolved Config 快照。

---

## 8. 配置快照与运行数据关联

每次运行目录至少保存：

```text
<run_id>/
├── Config/
│   ├── Resolved_Config.json
│   └── Source_Config_Manifest.json
├── Runtime/
│   ├── Runtime.json
│   └── Exposure.csv
├── Capture/
│   └── *.exr
└── Evaluation/
```

`Source_Config_Manifest.json` 至少记录：
- 源配置文件相对路径；
- config_id；
- config_version；
- 文件 SHA-256；
- Schema 版本；
- 配置解析时间。

`Resolved_Config.json` 是该次运行的唯一配置事实来源。若源文件后来被修改，不能据此改变历史运行的配置解释。

---

## 9. 第一阶段实施顺序

配置系统按以下顺序逐步落地，不要求一次性实现所有能力：

| 顺序 | 工作项 | 验收结果 |
|---|---|---|
| 1 | 确认字段与目录规范 | 本文档完成并经用户确认 |
| 2 | 建立 Schema | 各配置文件有明确字段、类型和约束 |
| 3 | 建立 Project/Scene/Camera/Lighting/Exposure/Capture 模板 | 可生成基础配置草稿，未确认值保持空缺 |
| 4 | 建立 Experiment 模板 | AE01–AE06 能引用基础配置并表达变量差异 |
| 5 | 实现 Python Loader/Validator | 能定位语法、Schema 和跨文件错误 |
| 6 | 实现 Resolver/Snapshot | 能生成可追溯的完整生效配置 |
| 7 | UE C++ 接入 | 能读取配置并报告实际应用结果 |
| 8 | 首次端到端验证 | 一次实验能关联配置快照、运行日志和 EXR |

第一阶段先验证基础 AE 场景，不提前扩展室内/室外人像用例。

---

## 10. 当前待确认与待验证事项

以下内容不能由文档作者擅自决定：

1. Histogram Low/High Percent 的具体数值。
2. Min/Max EV100 的具体数值。
3. Exposure Compensation 是否正式采用 0 EV 作为首轮中性基线；确认前只记录为候选，不写入实际配置。
4. Speed Up / Speed Down 的具体数值及其在 UE5.9 中的准确映射。
5. 收敛判定的连续帧数、阈值、阈值单位和最大等待时间。
6. 基础场景最终尺寸、参考球/灰卡材质参数和位置。
7. 相机分辨率、焦距、传感器尺寸及最终机位。
8. Directional/Rect Light 的基准强度、颜色、位置和单位。
9. UE EXR 捕获接口、捕获阶段和 Pre-Exposure 语义。
10. Python 版本、Schema 校验库版本及 Raw-Alchemy 版本锁定方式。

待这些项目经用户确认或实测后，再填入具体 JSON。结构规范本身不构成对实验数值的批准。

---

## 11. 本规范验收标准

- [ ] 采用分层 JSON，配置按职责拆分。
- [ ] 实验文件通过引用组合基础配置，不复制整套配置。
- [ ] Python 能加载、校验、解析和生成配置快照。
- [ ] 所有字段均有类型、单位、必填规则或缺省规则。
- [ ] 对未确认值不自动填入猜测默认值。
- [ ] 对覆盖、派生值和来源有完整记录。
- [ ] 每次运行保存 Resolved Config 和源配置清单。
- [ ] UE 运行前能验证版本、资产和参数映射。
- [ ] 第一阶段范围保持为基础 AE 测试场景。

---

## 变更记录

| 版本 | 内容 |
|---|---|
| V1.0 | 根据用户确认，确定分层 JSON、Python 生成/校验/管理 JSON、第一阶段仅基础 AE 场景；定义配置目录、字段结构、合并规则、校验层级和快照要求。 |
| V1.1 | 明确 UTF-8、snake_case、场景长度 cm、角度/时间/分辨率单位；区分 Rec.709 基色/色域与传递函数；明确按 Light Type 记录灯光强度单位；固定 AE01–AE06 共用曝光基线和实验文件仅描述差异的维护规则。未创建或重写任何实验 JSON 文件。 |
