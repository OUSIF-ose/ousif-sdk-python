# ousif-sdk-python

> OUSIF Python SDK: async client, Pydantic models and CLI entry.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## About OUSIF

OUSIF (Open Unmanned Systems Interconnection Framework) is an open interconnection standard and connector hub for UAVs, UGVs, robots, USVs and urban infrastructure.

- International main site (GitHub): https://github.com/OUSIF-ose
- China mirror (Gitee): https://gitee.com/calvinusys

> Repositories are hosted under the `OUSIF-ose` organization. Gitee mirrors remain under `calvinusys` pending a Gitee organization.

## Role in the project group

| Item | Value |
|---|---|
| Layer | SDK |
| Language / format | Python |
| Owner SIG | SDK SIG |
| License | Apache-2.0 |

## 第一期调用库

第一期的可运行参考实现位于 [`ousif-connector-core/phase1`](https://github.com/OUSIF-ose/ousif-connector-core/tree/main/phase1)：统一指令集 + Profile + Connector Hub，内置 TISA 可信安全、RDP 风险减量与世界模型桥，零第三方依赖。接口说明与调用示例见 [《调用库简介》](https://github.com/OUSIF-ose/ousif-connector-core/blob/main/LIBRARY_OVERVIEW.md)，社区背景见 [《社区简介》](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY_OVERVIEW.md)。

## Contributing

Contributions follow the CLA/DCO dual-track agreement. Code must pass unit tests, static analysis and security scanning before merge. Keep the GitHub and Gitee versions aligned through the mirror workflow.

## License

See [LICENSE](LICENSE). Apache-2.0.
