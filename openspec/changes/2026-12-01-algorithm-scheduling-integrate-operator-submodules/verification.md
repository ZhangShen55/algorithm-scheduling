## 已固定的算子提交

| 算子 | 适配分支 | 提交 |
| --- | --- | --- |
| `asr_offline` | `platform/asr_offline` | `aeff9ef565c00bcd5a89076622866cf87c63406b` |
| `asr_online` | `platform/asr_online` | `5930ab98337ea7f7eb2bb0e0ac7dc376e8838b06` |
| `facerec` | `platform/facerec` | `d894e2df4e89330fb63161fde22c7b6224c32386` |
| `ocr` | `platform/ocr` | `fcc534ec2102fb81ab48b9062cfdca2f71f15b6f` |
| `ppt_slice` | `platform/ppt_slice` | `c0cdd6f724ff819cb8d25ce004b31a80d8f3d215` |
| `screen_det` | `platform/screen_det` | `53414f8781619c4f92b2005a75852d1ea24c58ec` |
| `vbas` | `platform/vbas` | `49752d4b4256cab55e3a7d03b2974c0b937485ac` |

## 本地证据

- 四个平台服务在各自目录独立运行测试。控制 25 项、编排 105 项、视觉编排 99 项、在线网关 95 项通过。
- 平台注册接口、客户端、Redis 单测、离线 ASR 和 PPT 适配器、在线网关、镜像与 Compose 契约共 183 项通过。
- 独立 Redis 7.2.7 上 50 项测试通过。覆盖七算子的注册、心跳、共享容量、饱和与释放，以及在线 OCR、PPT/OCR、VBas 帧推理和跨服务租约续期。
- 六个迁移算子在各自 Conda 环境中通过应用编译和导入，并运行算子测试。在线 ASR 126 项、FaceRec 81 项（2 跳过）、OCR 175 项、PPT 106 项、ScreenDet 68 项（10 跳过）、VBas 93 项通过。ASR Offline 保留已有固定提交及前一变更的本地证据。
- 修复了 FaceRec 的 Docker 忽略规则、ScreenDet 的子模块 Git 指针忽略规则和四个算子的 registry wheel 忽略规则。更新 VBas 容量及注册接口测试中滞后的字段和模拟对象。未声明独立池的容量统一在共享池计数，租约保留请求池名。现有 VBas 独立池继续按各自配置计数。
- 独立检出的构建上下文允许七个已固定算子和同一个版本化 wheel，并拒绝手工修改构建中的源码及不匹配的子模块 SHA。Compose 全 profile 配置解析通过，配置权威探针覆盖 7 个算子及 14 个独立进程。
- 当前 OpenSpec CLI 拒绝数字开头的 `status` 和 `apply` 参数。本次以临时副本的字母前缀读取 apply 指令，按正式原名维护仓库中的任务。

## 服务器交接

本次本地 Docker 服务端不可用。实际镜像构建、真实 NVIDIA 推理、显存、并发和失败恢复仍待目标服务器验收。准备 GPU 绑定、兼容的驱动和容器工具链、外部模型资产、真实媒体和可达的 Qwen 服务。平台 Deploy Key 如果无法读取私有的在线 ASR 和 PPT Slice 仓库，按部署文档提供可读取它们的子模块 SSH 身份。
