# UE 自动曝光项目开发环境记录

> 项目：RealToUE_Calibration  
> 记录日期：2026-12-01  
> 记录状态：基础环境信息已确认；实际构建所选 Windows SDK 与部分工具链精确版本待核实。

## 1. Unreal Engine

| 项目 | 已确认信息 |
|---|---|
| Unreal Engine | UE 5.9.0 |
| Build 标识 | `5.9.0-60738873+++UE5+Release-5.9` |
| 渲染管线 | Deferred Rendering |
| RHI | D3D12（UE 控制台确认：`Running on the D3D12 RHI`） |
| 工程开发方式 | C++ 项目主体，Blueprint 辅助 |
| 引擎版本策略 | 当前锁定 UE 5.9.0，不在本阶段随意升级 |

## 2. 操作系统与开发工具

| 项目 | 已确认信息 | 备注 |
|---|---|---|
| 操作系统 | Windows 11 专业版 25H2 | |
| OS Build | `10.0.26200.9974` | |
| 架构 | x86_64 | |
| IDE / 编辑器 | Visual Studio Code 1.148.0 | |
| Visual Studio | Visual Studio 2022 | 完整产品版本号待补 |
| MSVC | MSVC v143，C++ x64/x86 Build Tools 已安装 | 工具集完整版本号待补 |

## 3. Windows SDK

通过以下目录检查确认存在两个 SDK Include 目录：

- `C:\\Program Files (x86)\\Windows Kits\\10\\Include\\10.0.26100.0`
- `C:\\Program Files (x86)\\Windows Kits\\10\\Include\\10.0.28000.0`

通过 Windows 卸载注册表项进一步确认两个 Windows Software Development Kit 安装项：

| SDK 标识 | 安装项 DisplayName | DisplayVersion | Include 目录 |
|---|---|---|---|
| 26100 | Windows Software Development Kit - Windows 10.0.26100.9457 | `10.1.26100.9457` | `10.0.26100.0` |
| 28000 | Windows Software Development Kit - Windows 10.0.28000.2957 | `10.1.28000.2957` | `10.0.28000.0` |

说明：

1. Include 目录名与安装项登记的版本号采用不同的版本表示形式，均按命令实际输出记录，不将二者混为同一个字段。
2. 注册表查询结果显示两个 SDK 的 Desktop Headers、Desktop Libs、Desktop Tools、Extension SDK 等组件分别存在；部分组件版本交错，不能据此假定每个 SDK 组件集合完全一致。
3. 当前确认的是两个 SDK 安装项及其 Include 目录存在。
4. **尚未确认 UE 5.9 实际生成项目或编译时选用的 Windows SDK 版本。** 不在本记录中擅自指定目标 SDK，也不据此推断构建环境已经使用其中某个版本。
5. 后续在检查 UE 项目生成配置、编译日志或实际编译器命令行后，再记录实际选用版本。

## 4. GPU 与图形驱动

| 项目 | 已确认信息 |
|---|---|
| GPU | NVIDIA GeForce RTX 4070 SUPER |
| CUDA 核心数 | 7168 |
| NVIDIA 驱动版本 | 610.88 |
| 驱动类型 | DCH |

## 5. 环境验证状态

| 检查项 | 状态 | 依据 / 待办 |
|---|---|---|
| UE 5.9.0 启动 | 已确认 | 用户已正常启动 UE |
| D3D12 RHI | 已确认 | UE 控制台输出 |
| Windows 版本 | 已确认 | Windows 系统信息 |
| Visual Studio 2022 / MSVC v143 | 已确认（版本粒度有限） | 用户提供的已安装组件信息 |
| Windows SDK 26100 | 已确认安装 | Include 目录与注册表安装项 |
| Windows SDK 28000 | 已确认安装 | Include 目录与注册表安装项 |
| UE 实际选用的 Windows SDK | 待核实 | 需要检查项目生成设置或实际编译记录 |
| MSVC 工具集完整版本 | 待核实 | 需要读取实际工具集目录或编译器版本 |
| Visual Studio 2022 完整版本号 | 待核实 | 需要从 Visual Studio About / Installer 获取 |

## 6. 后续环境核验建议

在进入 UE C++ 工程编译验证时，补充记录：

- UE 项目生成器 / UnrealBuildTool 实际采用的 Windows SDK 版本。
- 实际调用的 MSVC 编译器版本（例如 `cl.exe` 版本）及工具集目录。
- 首次成功编译日志中的编译器与 SDK 路径。

在上述信息得到实测前，不把“已安装”写成“当前构建正在使用”。

## 7. 记录变更

- 2026-12-01：建立环境基线记录；登记 UE 5.9.0、Windows 11 25H2、VS Code、Visual Studio 2022、MSVC v143、Windows SDK 26100 / 28000、RTX 4070 SUPER、NVIDIA 驱动及 D3D12 RHI 信息。
