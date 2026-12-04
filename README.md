# ousif-sdk-python

> OUSIF Python SDK：连接器中台 Python 调用库与 Phase 1 示范代码。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/calvinusys
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 开发者 SDK（Python） |
| 责任 SIG | Protocol SIG / Adapter SIG |
| 许可 | Apache-2.0 |
| 成熟度 | Phase 1 示范代码已发布；生产 SDK 待完善 |

## 参考实现

`ousif-connector-core/phase1/` 提供零第三方依赖的 Python 示范代码，覆盖连接器中台、协议适配器、通用指令集、功能池、风险减量中台 RDP、可信安全 TISA 与场景接口：

```bash
cd ousif-connector-core/phase1
python conformance.py
python cli.py run
```

站点 v0.6.0 的运行时为 Node.js 24 + React + SQLite WAL；Python SDK 面向开放契约与本地联调，不替代站点的设备代理脚本。

## 与站点契约的对应

- 遥测：`message_id` 唯一、`boot_id` + 递增 `sequence`、UTC ISO 8601
- 指令：拉取后先校验租约代次、状态版本与有效期，再提交 `ACCEPTED` 与 `SUCCEEDED`/`FAILED`
- 边界：无法确认结果时记 `UNKNOWN` 并保留资源占用，不自动重发新事务

## 协议口径（V1.0 草案）

物模型三要素、能力分级 L1–L5（V1.0 到 L4）、六级 Topic 七通道、18 位设备编码。详见 `ousif-protocol-spec`。

## 参与共建

CLA/DCO 双轨；共建任务与工具包见 https://152.136.39.242/ousif/#adapters 和 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。
