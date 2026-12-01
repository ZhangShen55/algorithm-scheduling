## 背景

离线 ASR 已独立维护，其余六个算子仍由平台仓库直接跟踪。平台需要统一固定七个算子的源码版本，同时沿用现有构建、注册和四个平台组件的业务调用方式。

## 变更内容

- 将 `asr_online`、`facerec`、`ocr`、`screen_det`、`ppt_slice` 和 `vbas` 接入现有目录下的 Git 子模块。各算子在原独立仓库的 `platform/<operator_code>` 分支维护平台适配。
- 保留 `asr_offline` 已固定的版本，并纳入七算子的本地联调。四个平台服务继续位于 `algorithm-scheduling` 仓库。
- 验证无 GPU 条件下可执行的注册、租约、请求路由、响应、配置和发布来源检查。真实 NVIDIA 推理及容量验收在目标服务器单独执行。

## 能力

### 新增能力

- `operator-submodule-integration`，规定七算子与平台的调用关系、集成验证和 NVIDIA 交付验收。

### 修改能力

- `workspace-git-baseline`，工作区根仓库固定独立算子的提交，算子目录解析为各自的 Git 仓库。

## 影响范围

涉及六个现有算子目录与其远端适配分支，以及平台工作区 Git 配置、发布校验、部署说明和 Harness。保留四个平台服务的位置与公共契约，保留现有算子的 HTTP/WebSocket 路径、字段、默认端口和能力标识。
