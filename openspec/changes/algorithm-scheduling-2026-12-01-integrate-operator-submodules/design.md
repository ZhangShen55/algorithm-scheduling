## 当前结构

`algorithm-scheduling` 保有四个调度服务、公共包、部署定义及 Harness。已有 `asr_offline/` 子模块固定 `asr_nvidia` 的平台适配提交 `aeff9ef`。其余六个远端适配分支已创建，源码接入尚待实施。

## 交付目标

七个算子均可由平台从固定提交构建，保留各自的启动方式、业务协议和部署边界。本轮完成无 NVIDIA 条件下的本地联调。服务器差异应通过 GPU 绑定、模型及 TensorRT 资产目录、服务地址和部署配置处理。真实加速器兼容性和容量由目标服务器验收确认。平台继续统一构建镜像并运行现有发布校验。

## 源码迁移

| 本地路径 | 独立仓库 | 适配分支 | 首次接入基线 |
| --- | --- | --- | --- |
| `asr_offline/` | `ZhangShen55/asr_nvidia` | `platform/asr_offline` | 保留当前固定提交 `aeff9ef` |
| `asr_online/` | `ZhangShen55/asr_online` | `platform/asr_online` | 与当前目录树一致的 `52848f9` |
| `screen_det/` | `ZhangShen55/jy-algorithm-app-screen_det-server` | `platform/screen_det` | 从 `9a53215` 带入平台代码和发布约束 |
| `ocr/` | `ZhangShen55/jy-algorithm-app-ocr-v6-service` | `platform/ocr` | 从 `50dd18c` 带入平台配置、镜像启动和可信模型清单校验 |
| `facerec/` | `ZhangShen55/FaceRec` | `platform/facerec` | 把现有平台实现同步到从 `980e81b` 派生的分支 |
| `ppt_slice/` | `ZhangShen55/jy-algorithm-ppt-server` | `platform/ppt_slice` | 把现有平台共享路径实现同步到从 `086839b` 派生的分支 |
| `vbas/` | `ZhangShen55/vbas` | `platform/vbas` | 把现有平台推理和容量实现同步到从 `14c62c3` 派生的分支 |

实施前重新核对分支 HEAD，保护期间新增的远端提交与本地未提交工作。使用适配分支的正常提交历史，保留原来源分支。审查暂存区，源码、测试及安全默认配置进入 Git。模型权重、课程媒体、密钥和本地产物沿用既有交付方式。FaceRec 的 LFS 资产与平台模型来源在构建前核对。

## 平台对接

- `control_service` 为七个算子提供注册、心跳、能力上报和租约。保留共享注册客户端、运维路由、GPU 就绪语义和实例日志约定。
- `orchestrator_service` 调用 `asr_offline`、`ppt_slice` 和 `ocr`。保留 ASR 的兼容请求与 PPT 的 `video_path`、`operator_task_id`、共享目录、原子 manifest 和一次终态回调。
- `vision_orchestrator_service` 通过 VBas 师生和人数能力运行离线视觉任务。保留帧推理边界及教师行为字段。
- `online_gateway_service` 路由在线 ASR、FaceRec、OCR、ScreenDet 和 VBas。保持 WebSocket、图像接口、容量及租约释放行为。

## 构建、验证与回滚

平台使用子模块固定 SHA 构建，并记录平台提交和算子源码提交。检查干净检出、错误 pin 和未提交构建输入门禁。延续可信模型清单和版本化注册客户端 wheel。FaceRec 构建忽略规则与 VBas 容量测试的已知基线问题记录到验证结果，相关门禁有阻塞时单独定位。

本地用单测、静态检查、HTTP/WS 模拟推理及平台集成测试覆盖四个组件，注明证据层级。目标 NVIDIA 主机按算子验证真实输入、容量及失败恢复。核对驱动、容器 GPU 可见性、模型来源和实际端口，记录部署所需配置差异与依赖。VBas 的 `perf` TensorRT 改进独立验证后再决定引入。

按 `asr_online`、`screen_det`/`ocr`、`facerec`/`ppt_slice`/`vbas` 三批接入。先推送算子适配提交，再提交平台 gitlink。父仓库恢复上一已验证提交即可恢复对应源码组合，运行环境使用上一次验收的镜像与配置回滚。
