# ousif-sdk-python

> OUSIF Python SDK：连接器中台 Python 调用库与 Phase 1 示范代码。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/ousif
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

功能簇由命令、属性、事件三要素组成；能力 Level 1–3、数据保护 L0–L3 与一致性认证 L1–L4 分别声明。南向目标 Topic 为 `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`；18 位编码（2+4+12）是待标准会议共识的内部互联标识，厂商 SN 与法定识别码作为受控别名／引用。详见 `ousif-protocol-spec`。

## 参与共建

CLA/DCO 双轨；共建任务与工具包见 https://152.136.39.242/ousif/#adapters 和 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Scope:** OUSIF Python SDK repository: connector client library and Phase 1 reference code.

**Reference implementation:** `ousif-connector-core/phase1/` provides zero-dependency Python examples covering the connector, protocol adapters, common command pool, capability pool, RDP risk reduction, TISA trusted security and scenario interfaces.
**Quick start:** `cd ousif-connector-core/phase1 && python conformance.py && python cli.py run`.
**Contract mapping:** unique telemetry `message_id`, `boot_id` + increasing `sequence`, UTC ISO 8601; commands validate lease generation, state version and expiry before `ACCEPTED` then `SUCCEEDED`/`FAILED`; uncertain outcomes are recorded as `UNKNOWN` with resources retained rather than auto-retried.
**Maturity:** Phase 1 examples are published; a production SDK is still pending. The Python code does not replace the site device-agent scripts.
**Protocol baseline (revised blueprint):** capability clusters comprise commands, attributes and events; capability Level 1–3, data-protection L0–L3 and conformance-certification L1–L4 are declared separately. The target southbound topic is `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`. The 18-character code (2+4+12) is a candidate internal interconnection identifier subject to standards-meeting consensus; vendor serial numbers and statutory identifiers remain controlled aliases or references. See `ousif-protocol-spec`.

**Contributing:** Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md) and [ousif-docs/COMMUNITY.md](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY.md). Please label evidence as *implemented*, *simulated*, *pending integration* or *planned*; never present plans or simulations as certified results.

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).
