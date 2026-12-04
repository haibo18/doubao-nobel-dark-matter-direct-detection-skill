# Changelog / 变更记录

## 0.1.0 — 2026-12-04

### Added / 新增

- Initial bilingual topic review for dark matter direct detection (underground liquid-xenon WIMP searches, the neutrino-floor background and next-generation detectors).
  暗物质直接探测课题的初始双语综述：地下液氙 WIMP 搜索、中微子本底墙与下一代探测器。
- Bilingual README (`README.md` Chinese, `README.en.md` English) with aligned sections.
  中英双语 README，章节逐条对齐。
- Lean 4 open-conjecture stub `Topic.lean` in namespace `NobelDaily` (placeholder `sorry` goal, not proved).
  Lean 4 开放命题占位 `Topic.lean`，命名空间 `NobelDaily`（`sorry` 占位目标，未证明）。
- Lake project configuration (`lakefile.toml`), pinned toolchain (`lean-toolchain`) and `.gitignore`.
  Lake 工程配置、固定工具链版本与 `.gitignore`。

### Notes / 说明

- The `sorry` goal is an open placeholder; the cloud runtime has no Lean toolchain or Mathlib cache, so a passing `lake build` is not guaranteed.
  `sorry` 为开放占位目标；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
- This release is a Nobel-track topic selection and review, not a prize prediction or original research result.
  本版本为诺奖轨道选题与综述，不构成获奖预测或原创科研成果。
