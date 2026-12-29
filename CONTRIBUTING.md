# 贡献指南

提交前请运行：

```sh
npm test
npm run build
```

请使用脱敏的模拟页面或接口数据测试，不要提交真实课程资料、Cookie、下载记录或账号信息。

涉及学习通页面结构变化时，请说明浏览器、页面 URL 类型、扫描结果和失败位置，但不要提交私有 URL 参数或响应正文。

## Repository framework status

本仓库按个人规范 `public-repo/project-standard.md` 管理。它是**公开**的浏览器脚本/扩展项目，
不是 npm 包，发布走浏览器商店与标签打包。

**已经具备**：`README.md` + `README.zh-CN.md`（互链）、`LICENSE`、`CONTRIBUTING.md`（本文件）、
`SECURITY.md`、`SUPPORT.md`、`PRIVACY.md`、`CODE_OF_CONDUCT.md`、`docs/`、`tests/`（`npm test` 一条命令）、
`build/`（构建产物入库，49 个文件）、`.github/workflows/test.yml`（`npm test` + `npm run build`，push 与 PR 都跑）、
`.github/workflows/codeql.yml`、`.github/workflows/release.yml`（打 `v*` 标签时打包商店产物）、
`.github/dependabot.yml`、`.github/CODEOWNERS`、`.github/PULL_REQUEST_TEMPLATE.md`、`.github/ISSUE_TEMPLATE/`（3 个）、
`.private/`（私有材料，本机专属排除清单覆盖）。

**已知差异**（2026-10-14 核对，每条带理由）：

- **CI 文件名是 `test.yml` 而不是标准的 `ci.yml`**：职责与标准的 `ci` 完全一致（测试 + 构建，push 与 PR 都跑），
  只是文件名不同。改名会让历史里的 workflow 徽章与引用失效，收益不抵改动，故保留并在此登记。
- **CI 还没有"构建产物与源码一致"的检查**：`build/` 是入库产物，但 `test.yml` 只跑 `npm run build`，
  没有 `git diff --exit-code -- build`。补这条需要先确认当前未提交改动落地后 `build/` 与 `src/` 确实一致
  （当前工作区有 60 多个未提交改动，不能拿它当基线），所以先登记、后补。
- **没有 `CHANGELOG.md`**：改动说明写在 release 描述与 [docs/release-checklist.md](docs/release-checklist.md)；
  标准要求有变更记录，这里登记为差异。
- **没有 `release-please` 与 `release-please-config.json`**：本项目不发 npm；版本号写在
  `manifest.json` 与商店素材里，由维护者打标签时手工确定。标准第 5 节的"版本号只由发版机器人改"不适用。
- **没有 `publish-npm.yml` / `verify-npm-release.yml`**：不发布 npm 包。
- **没有 `auto-merge-own.yml`**：单人维护、直接推 `main`（仓库当前没有分支保护）。

任何偏离标准的做法都登记在本节，写明理由与日期。

贡献内容按 [MITNC-1.0](LICENSE) 授权。

<!-- COMMUNITY-REVIEW:START -->
## Review and contributor recognition / 审查与贡献者致谢

Thank you for helping improve this project. Substantive bug reports, reproducible tests, useful questions, design suggestions, documentation and PRs all matter; a code merge is not the only kind of contribution.

We independently review proposals against the project's engineering, security and test requirements. Reading the proposed code and rerunning its original tests alone are insufficient. We seek counterexamples and verify applicable invalid inputs, edge cases, compatibility, failure recovery, security and permissions, and performance independently. We reproduce failures and verify corrections where possible; critical changes receive a second independent review when applicable. Required unverified checks remain blockers. We record the exact revision, checks, observed results and evidence, distinguish pre-existing defects, and never claim perfection. A PR may be merged, revised, or superseded by a separate implementation. If a different implementation is chosen, we will link the relevant work and explain what was adopted and what changed; we do not promise to merge every PR. We preserve actual authorship and applicable notices for incorporated material and recognize useful findings even when the original PR is not merged.

The reviewed public credits and their evidence are in [CONTRIBUTORS.md](CONTRIBUTORS.md). If a credit is missing, inaccurate, or you prefer not to appear, please open an issue. Do not post credentials, private data, or confidential reports to request credit. Opening an issue or PR by itself is not an automatic qualification, and a credit is not a claim of commit authorship.

感谢每一位帮助项目变得更好的朋友。代码、可复现的错误报告、验证、建议、文档与有价值的问题都值得认真对待。所有 PR 都经过独立审查和真实测试；不仅阅读代码或复跑原测试，还要独立构造反例，按适用范围验证异常输入、边界、兼容性、故障恢复、安全与权限和性能，复现失败并证实修复。关键变更在适用时由另一独立审查者复审，未完成必要检查不得合并；旧缺陷另行记录，以具体版本、真实结果和证据链接为准，不声称完美。必要时我们会另行实现更可靠的方案，并说明取舍及实际验证结果。被采纳的代码保留真实作者与许可证署名，未直接合并但有实际价值的建议也可在 [贡献记录](CONTRIBUTORS.md) 获得致谢。如有遗漏、错误或希望移除公开致谢，欢迎通过 Issue 告知；请勿在公开内容中提交隐私或凭据。

<!-- COMMUNITY-REVIEW:END -->
