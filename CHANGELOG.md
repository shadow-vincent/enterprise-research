# Changelog

All notable changes to this skill are documented here.

## [v1.0.0] - 2026-04-21

### Added
- 完整五步企业研究流程（企业资料汇编→财报诊断→高管叙事→战略诊断→故事叙事）
- 数据质量声明体系（A/B/C三级）
- PDF自动下载流程（巨潮资讯网直链检测）
- markitdown PDF提取命令规范
- 质量门检查清单（步骤5前必须通过）
- 年报PDF缺失时的降级处理规范

### Changed
- 从 enterprise-research skill v2.9.0 改造为 standalone 版本
- 移除子Agent依赖，全部步骤由主agent直接执行
- 框架、模板、输出格式全部内嵌于 SKILL.md

### Known Limitations
- B级/C级数据质量下，财报诊断结论置信度较低，需明确标注
- 实测效果依赖年报PDF获取质量
