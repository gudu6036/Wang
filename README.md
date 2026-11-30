# RealToUE_Calibration

**真实图片指导 UE 自动曝光** —— 项目规划 V1.0 的 P0 基线交付物。

本仓库用于建立「真实手机 RAW/DNG → UE5.9 场景约束 → Histogram AE → 线性 EXR 采集 → 匹配评估」的可追溯、可重复、可解释实验链路。

> 当前阶段：**P0（项目基线与环境锁定）**
> UE C++ 工程尚未创建，本仓库先提供文档、配置模板和数据规范。
> 规划原文见 `真实图片指导 UE 自动曝光.docx`。

---

## 目录结构

```text
RealToUE_Calibration/
├─ Config/
│  ├─ UE_Project.json            # 工程基线：引擎版本、路径、ID 规范
│  ├─ Exposure_Default.json      # 首轮固定的 Histogram AE 参数
│  ├─ Experiment.schema.json     # 实验配置 JSON Schema
│  └─ Experiments/               # AE01–AE06、REP 实验配置
├─ Documentation/
│  ├─ Architecture.md            # 六层架构与数据流
│  ├─ Exposure_Control.md        # AE 控制、收敛与采集语义
│  ├─ API_Verification.md        # UE5.9 API/字段核验表（M1 门禁）
│  ├─ Experiment_Protocol.md     # 实验步骤、记录字段、验收标准
│  ├─ Data_Naming.md             # run_id / 文件命名 / 目录规范
│  ├─ Constraint_Spec_V1.md      # 约束规范 V1 骨架（M4 填写）
│  └─ Risk_Register.md           # 风险登记与应对
├─ Dataset/
│  ├─ Reference/                 # 只读 DNG 原件
│  ├─ UE_Output/                 # EXR 等 UE 输出
│  ├─ Metadata/                  # metadata / raw_statistics / reference_profile
│  └─ Reports/                   # 实验报告
└─ Tools/Python/                 # 后续 Python 工具链（P0 暂不实现）
```

---

## P0 验收清单

- [ ] 创建 UE5.9 Blank C++ Project（Deferred Rendering），记录**精确构建号**
- [x] 建立 Git 仓库与基础目录
- [x] 定义 `run_id / scene_id / reference_id / frame_id`
- [x] 定义 JSON 实验配置与日志字段
- [x] 提供 `UE_Project.json`、`Exposure_Default.json`、实验模板
- [x] 提供 `Experiment.schema.json`，全部实验配置已通过 schema 校验
- [x] 提供 `API_Verification.md` 核验表
- [x] 提供数据命名规范
- [ ] 建立可重复启动的基础关卡（依赖 UE 工程）
- [ ] 每次启动记录引擎版本、配置摘要和唯一 run_id（依赖 UE 工程）

> 勾选项为本仓库已提供的文档/配置；未勾选项需要在安装 UE5.9 后完成。

---

## 环境基线

| 项目 | 当前选择 |
|---|---|
| 引擎 | UE5.9，实验期间锁定具体构建号 |
| 渲染路径 | Deferred Rendering |
| 开发环境 | Windows 原生 |
| 自动曝光 | UE 原生 Histogram Auto Exposure |
| 工程语言 | UE C++ + Python（解析/统计/报告） |
| 参考数据 | 单一手机型号 RAW/DNG |
| 图像输出 | 线性 HDR/EXR，并记录捕获阶段 |

---

## 使用方式

1. 安装并锁定 UE5.9 构建号后，把精确版本写入 `Config/UE_Project.json` 的
   `engine.exact_build`。
2. 在 M1 阶段逐项填写 `Documentation/API_Verification.md`，未核验字段保持
   `unverified`，不得臆造 getter。
3. 以 `Config/Experiments/AE01_Baseline.json` 为模板执行基线实验。
4. 所有输出按 `Documentation/Data_Naming.md` 命名并归档到 `Dataset/`。

---

## 明确不做

- 不研究噪声/降噪、Tone Mapping、显示风格调色
- 不把 SA-LUT、相机 ISP、RAW→JPEG 完整链路并入本项目
- 不把 EXIF ISO/快门直接写入 UE Histogram AE 并宣称复现手机 AE
- 不把 DNG RAW 数值解释为绝对辐照度
- 单图约束体系未验证前不扩大批量场景
