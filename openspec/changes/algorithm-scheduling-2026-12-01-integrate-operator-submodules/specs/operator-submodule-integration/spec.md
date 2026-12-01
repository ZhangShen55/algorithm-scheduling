## ADDED Requirements

### Requirement: 平台适配分支与发布来源可追溯
七个算子的集成版本 SHALL 来自各自的 `platform/<operator_code>` 分支。平台的发布构建 SHALL 从固定的 gitlink 取源码，保留平台和算子源码的发布证据。

#### Scenario: 单独更新一个算子
- **WHEN** 一个算子的适配提交已推送且平台更新该算子的 gitlink
- **THEN** 新检出获取其新版本，其余算子继续使用各自固定的版本

### Requirement: 七个算子遵守平台业务调用契约
平台 SHALL 保留算子注册、心跳、容量和租约。各业务组件 SHALL 通过既有 HTTP/WebSocket 协议调用相应算子。

#### Scenario: 无 GPU 的平台联调
- **WHEN** 联调使用模拟推理后端执行在线、离线、视觉和注册流程
- **THEN** 七个算子分别覆盖注册与容量检查；调用方使用既有路径、字段和能力，验证租约释放、结果与失败传播

#### Scenario: PPT 离线切片
- **WHEN** `orchestrator_service` 提交确定的 `operator_task_id` 和 `video_path`
- **THEN** 算子使用共享结果路径提交 manifest，并按现有协议发送终态回调

### Requirement: NVIDIA 交付使用可配置输入并保留独立证据
NVIDIA 交付 SHALL 从部署配置注入设备绑定、模型资产和 Qwen 服务地址。平台 SHALL 区分本地联调证据与目标服务器真实推理、显存及并发验收证据。

#### Scenario: 当前环境缺少 NVIDIA 设备
- **WHEN** 本地编译、单测和联调通过但真实硬件不可用
- **THEN** 可以完成代码迁移与本地交接，NVIDIA 验收保留为待验证

#### Scenario: 目标服务器已准备算力
- **WHEN** 部署方提供兼容的驱动、GPU 绑定、模型资产及 Qwen 服务
- **THEN** 使用已固定版本执行真实推理、容量和恢复验收，并记录所用配置及实际结果
