# Changelog / 变更日志

## 0.1.0 — 2026-12-04

### Added / 新增

- Initial bilingual (Chinese/English) topic abstract for MXenes: two-dimensional early-transition-metal carbides/nitrides obtained by selective etching of MAX phases, surface-termination chemistry and compositional tuning.
- Lean 4 open-conjecture stub (`Topic.lean`, `namespace NobelDaily`, toolchain leanprover/lean4:v4.37.0-rc1, library name NobelDaily).
- Lean project configuration: `lakefile.toml`, `lean-toolchain`, `.gitignore`.
- References to the verified 2011 discovery paper and public review sources.

- MXene 课题中英双语摘要初稿：通过选择性刻蚀 MAX 相得到的二维早期过渡金属碳化物/氮化物、表面端基化学与组分调控。
- Lean 4 开放命题 stub（`Topic.lean`，`namespace NobelDaily`，工具链 leanprover/lean4:v4.37.0-rc1，库名 NobelDaily）。
- Lean 工程配置：`lakefile.toml`、`lean-toolchain`、`.gitignore`。
- 已核实的 2011 年发现论文与公开综述资料链接。

### Note / 说明

- The `sorry` in `Topic.lean` is an open goal, not a completed proof; the cloud runtime has no Lean toolchain or Mathlib cache and `lake build` is not guaranteed to pass.
- `Topic.lean` 中的 `sorry` 为开放目标，不代表已完成证明；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
