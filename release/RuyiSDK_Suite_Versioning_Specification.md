# RuyiSDK 版本规范文档
> - 版本：V1.0.0
> - 生效范围：RuyiSDK 顶层套件版本管理、发布、生态交付
> - 说明：本规范定义 **RuyiSDK 顶层聚合版本**，不替代各个独立组件原生版本（ruyi CLI、GCC、LLVM、IDE 插件、板卡包等继续保留自有版本号,推荐使用语义版本号SemVer 独立演进）；

## 1 背景说明
RuyiSDK 包含工具链、包管理器、IDE 插件、IDE等多个独立组件和工具，各组件原有版本号分散，对外对齐、板卡预装、生态认证、汇报材料口径难以统一。
引入顶层 RuyiSDK 版本，用于标识**一组经过集成验证、配套交付的组件基线集合**，统一对外标识，支撑厂商合作、版本追溯、自动化监控与周报汇总。

### 顶层 RuyiSDK 版本策略
顶层 RuyiSDK 版本采用【 **顶层 CalVer（日历版本） + 组件分策略版本（上游沿用上游版本 / 自研组件推荐 SemVer） + BOM 基线绑定** 】的三层模型。


### 组件版本策略

组件分为两类，版本规则区分处理：

1. **上游基础软件（GCC、LLVM、QEMU 等）**
直接沿用上游原生版本号规则，不强制改成 SemVer；BOM 中如实记录上游发布版本、tag、commit。

2. **RuyiSDK 自研工具 / 组件（ruyi-cli、ruyi-imager、VSCode 插件等）**
推荐采用 **SemVer 语义化版本 `MAJOR.MINOR.PATCH`**：
   - `MAJOR`：不兼容 API / 行为变更；
   - `MINOR`：新增功能，向后兼容；
   - `PATCH`：bug 修复，向后兼容；
   - 预发布、构建元信息可附加 `-prerelease`、`+buildmetadata`。

**组件独立迭代，不受顶层季度版本约束；**  顶层版本仅代表一次集成验证快照，组件版本与顶层版本不需要对齐。



## 2 术语定义
| 术语 | 说明 |
| ---- | ---- |
| 组件 | RuyiSDK 包含的独立软件，如 ruyi CLI、工具链、packages-index、IDE 插件等，拥有各自原生版本 |
| 顶层版本 | RuyiSDK 套件整体标识，为本规范管理对象，采用 CalVer |
| 主线版本 | 季度正式基线版本，如 `RuyiSDK 2026.12` |
| 补丁(修订)版本 | 在同一季度主线基础上，仅做 bugfix、安全修复、适配微调；原则上不新增大特性、不引入破坏性变更 |
| 预发布版本 | alpha / beta / rc，用于发布前验证，不用于量产预装 |
| BOM 基线清单 | `ruyisdk-bom/<版本号>.toml`，记录该顶层版本锁定的组件版本、commit等发布信息，是溯源权威文件 |

## 3 版本号格式规范



### 3.1 基础格式
```
RuyiSDK YYYY.MM[.P][-TAG]
```
- `YYYY`：4 位完整年份
- `MM`：季度标识，2 位数字，取值为 `03` / `06` / `09` / `12`，分别对应 Q1 / Q2 / Q3 / Q4；示例：`2026.12`
- `.P`：可选补丁段，正整数，`P ≥ 1`；仅用于同一主线内修复包
- `-TAG`：可选预发布标记，支持 `-alphaN`、`-betaN`、`-rcN`，其中 N 补零为两位（如 `-rc02`、`-beta01`），以保证字符串排序与版本先后一致；稳定主线不带 TAG

### 3.2 版本示例
| 版本 | 含义 |
| ---- | ---- |
| RuyiSDK 2026.12 | 2026 Q4 季度主线正式版 |
| RuyiSDK 2026.12.1 | 2026.12 主线第一个补丁包 |
| RuyiSDK 2026.12-rc02 | 2026.12 第二个发布候选版 |
| RuyiSDK 2027.03-beta01 | 2027 Q1 主线 beta 测试版 |

### 3.3 Git Tag 规范
仓库标签统一使用小写 `v` 前缀，便于脚本识别：
```
v2026.12
v2026.12.1
v2026.12-rc02
```

### 3.4 内部快照版本
仅 CI、nightly 构建、内部测试、监控日报使用，不对外作为正式生态版本：
```
RuyiSDK 20261216-dev
```

### 3.5 机器可读版本字段
为适配下游打包工具、版本比较器，配套生成纯数字标识：
- 主线：`202612`
- 补丁：`20261201`（最后两位代表补丁序号，00 代表无补丁主线）

## 4 变更分级与版本升级规则
> CalVer 本身不自带语义，通过约定变更级别来管理兼容性预期。

| 级别 | 变更范围 | 版本变更规则 |
| ---- | ---- | ---- |
| 补丁级变更 | 同一季度主线内：缺陷修复、安全补丁、小范围板卡适配微调；原则上不升级核心组件大版本、不引入破坏性变更 | 增加 `.P`，例如 `2026.12` → `2026.12.1` |
| 主线级变更 | 季度主线迭代：可升级工具链基线、ruyi CLI 命令与接口行为、packages-index 索引仓的元数据格式与结构，允许存在不兼容行为；必须在发布说明明确列出破坏性变更、废弃项、兼容性变化等 | 推进到下一个季度月份版本，如 `2026.12` → `2027.03` |
| 预发布变更 | 主线发布前验证流程 | 追加 `-alphaN` / `-betaN` / `-rcN`（N 补零两位，如 `-rc02`），转正时去掉 TAG  |

规则补充：
1. 旧季度主线发布之后不再提供常规新功能补丁；补丁优先维护最新主线；
2. 厂商如需冻结基线，可锁定某一主线的补丁版本，在合适时机跟随季度主线升级；
3. 所有破坏性变更必须在 `ruyisdk-bom/<版本号>.toml` 和发布公告显式标注。
4. 内容类更新（新增 / 下线板卡镜像、新增软件包、镜像地址调整）不属于破坏性变更，按需随月度敏捷版本收录，并在发布说明中记录。

## 5 发布节奏与版本选用建议
1. **主线发版：季度基线**，固定在每年 3、6、9、12 月；
2. **补丁发版：按需发布**，针对最新主线的严重 bug、安全问题、紧急板卡适配；
3. **推荐策略**：建议开发者、板卡厂商、终端用户持续跟进并使用较新版本；暂没有长期维护承诺，不提供 LTS。

对外合作口径示例：
> 板卡预装支持：RuyiSDK 2026.12 及后续季度主线

## 6 BOM 基线清单方案
选用 TOML 作为 BOM 格式，可读性强、适合机器解析；文件名：`ruyisdk-bom/2026.12.toml`

```
# ruyisdk-bom/2026.12.toml
schema = "ruyisdk-bom/v1"

[release]
product = "RuyiSDK"
version = "2026.12"
channel = "stable"
released = "2026-12-29"
git_tag = "v2026.12"

[[components]]
name = "ruyi"
kind = "package-manager"
version = "0.56.0"
source = "https://github.com/ruyisdk/ruyi"
tag = "0.56.0"
commit = "xxxxxxxxxxxxxxxxxxxx"
certified = true

[[components]]
name = "ruyisdk-vscode-extension"
kind = "ide-plugin"
version = "0.1.9"
source = "https://github.com/ruyisdk/ruyisdk-vscode-extension"
tag = "v0.1.9"
commit = "xxxxxxxxxxxxxxxxxxxx"
certified = true

[[components]]
name = "ruyi-imager"
kind = "tool"
version = "1.1.0"
source = "https://github.com/ruyisdk/ruyi-imager"
tag = "v1.1.0"
commit = "xxxxxxxxxxxxxxxxxxxx"
certified = true

[[components]]
name = "toolchain/gnu-ruyisdk"
kind = "toolchain"
version = "14.2.0"
source = "https://github.com/RuyiSDK/riscv-gnu-toolchain"
tag = "..."
commit = "xxxxxxxxxxxxxxxxxxxx"
certified = true

# 破坏性变更记录（无破坏性变更时省略本段）
[[breaking_changes]]
version = "2026.12"
component = "ruyi"
category = "cli-interface"
summary = "ruyi pkg search 移除 --legacy 参数"
migration = "改用 --format=legacy"

[[breaking_changes]]
version = "2026.12"
component = "packages-index"
category = "config-format"
summary = "manifest 的 manifests 字段重命名为 packages"
migration = "旧字段在 2026.09 主线仍可读取，2027.03 起移除"

[[breaking_changes]]
version = "2026.12"
component = "toolchain/gnu-ruyisdk"
category = "removal"
summary = "停止提供 gnu-plct 0.20240324.0 二进制包"
migration = "迁移到 gnu-plct 0.2026xxxx.0"

```

## 7 配套落地要求
1. 发布物料清单：TOML BOM、变更说明、测试报告；
2. 各组件独立分发，组件交付包使用组件自身命名规则；如当期发布产出归集归档包（仅为配套组件包集合归档，非一体化安装包），归档包命名：`ruyisdk-bundle-2026.12.tar`；
3. 配套跟进：官网下载页面、文档、版本发布宣发推广；
4. 对外文档、PPT、厂商协议等推荐统一使用 `RuyiSDK YYYY.MM` 口径；周报、技术交流讨论等场景，可按需使用各组件独立版本。
