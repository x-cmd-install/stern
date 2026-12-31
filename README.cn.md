# stern

[English version](./README.md)

⎈ Multi pod and container log tailing for Kubernetes

[![x-cmd/install — stern Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/stern.svg?lang=zh)](https://x-cmd.com/install/stern)

## 安装

```sh
x install stern
```

## 代码洞察

合计: **7,378** 行代码（覆盖前 5 种语言、共 **48** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Go | 7,273 | 458 | 769 | 33 |
| Makefile | 60 | 0 | 20 | 1 |
| Yaml | 27 | 0 | 0 | 12 |
| Sh | 13 | 1 | 4 | 1 |
| Dockerfile | 4 | 0 | 0 | 1 |

## OpenSSF Scorecard 评分

总评分: **5.9 / 10**

评分最低的几项:

- **Packaging** (-1/10) — packaging workflow not detected
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Security-Policy** (0/10) — security policy file not detected

## 源代码

- **上游仓库**: <https://github.com/stern/stern>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `v1.35.0` (2026-10-22)
- **最近提交**: 2026-12-14
- **Release 含资产**: 10 个

## 流行度

- **Star**: 4,948 · **Fork**: 196 · **开放 issue**: 179 · **贡献者**: 75

## 累计统计

- **发布数**: 28 · **已合并 PR**: 223 · **开放 PR**: 11 · **已关闭 issue**: 166 · **开放 issue**: 13 · **提交数**: 356

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-12-01 | 0 | 4 | 10 | 2 | 5 | 6 |
| last60d | 2026-11-01 | 0 | 21 | 10 | 9 | 5 | 23 |
| 90d | 2026-10-02 | 1 | 33 | 10 | 16 | 5 | 36 |
| last180d | 2026-07-04 | 1 | 39 | 11 | 18 | 5 | 40 |
| 360d | 2026-01-05 | 2 | 48 | 11 | 19 | 5 | 48 |
| last720d | 2025-01-10 | 5 | 59 | 11 | 32 | 6 | 60 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [checksums.txt](https://github.com/stern/stern/releases/download/v1.35.0/checksums.txt) | 884 B | `other` |
| [stern_1.35.0_darwin_amd64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_darwin_amd64.tar.gz) | 14.4 MiB | `native/darwin/x64` |
| [stern_1.35.0_darwin_arm64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_darwin_arm64.tar.gz) | 13.1 MiB | `native/darwin/arm64` |
| [stern_1.35.0_linux_amd64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_linux_amd64.tar.gz) | 14.1 MiB | `native/linux/x64` |
| [stern_1.35.0_linux_arm.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_linux_arm.tar.gz) | 13.3 MiB | `native/linux/arm` |
| [stern_1.35.0_linux_arm64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_linux_arm64.tar.gz) | 12.4 MiB | `native/linux/arm64` |
| [stern_1.35.0_windows_amd64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_windows_amd64.tar.gz) | 14.5 MiB | `native/win/x64` |
| [stern_1.35.0_windows_amd64.zip](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_windows_amd64.zip) | 14.5 MiB | `native/win/x64` |
| [stern_1.35.0_windows_arm64.tar.gz](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_windows_arm64.tar.gz) | 12.6 MiB | `native/win/arm64` |
| [stern_1.35.0_windows_arm64.zip](https://github.com/stern/stern/releases/download/v1.35.0/stern_1.35.0_windows_arm64.zip) | 12.6 MiB | `native/win/arm64` |

## 发行版状态

在 [repology.org](https://repology.org/project/stern) 上共有 **41** 个发行版报告此项目。**14** 个 ✅ 已是最新上游版本，**13** 个 ⚠️ 使用旧版本。

| 发行版 | 版本 | 状态 |
|--------|------|------|
| Arch | `1.35.0` | ✅ latest |
| Homebrew | `1.35.0` | ✅ latest |
| Nix unstable | `1.35.0` | ✅ latest |
| Void | `1.35.0` | ✅ latest |
| Alpine edge | `1.33.0` | ⚠️ outdated |
| openSUSE Tumbleweed | `1.35.0` | ✅ latest |

## 改进这些数据

stern 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `stern` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/stern.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261231.yml` · 2026-12-31T06:30:46Z._
