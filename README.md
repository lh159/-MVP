# -MVP

# 听障用户汉语发音诊断系统

这是一个网页端项目，用于帮助听障用户诊断普通话表达中的发音差异。

第一版目标是构建一个可解释的诊断系统：

- 输入：标准文本 + 用户朗读录音
- 输出：错误类型、所属宏集、可能原因、纠正建议、严重程度
- 核心原则：不做笼统打分，优先告诉用户“哪里不同、为什么不同、怎么练”

## 第一版范围

MVP 聚焦诊断报告，不做个性化训练系统。

优先检测：

- 声母：平翘舌、鼻边音、f/h、r 弱化、送气不足
- 韵母：前后鼻音、鼻音韵尾弱化、元音位置偏移
- 声调：一声、二声、三声、四声、轻声
- 语流：停顿、重音、音节边界
- 发声：气息、音量、鼻化、发声紧张度

## 文档结构

- `docs/product/product-brief.md`：产品定义与 MVP 边界
- `docs/taxonomy/pronunciation-taxonomy.md`：发音差异宏集与标签体系
- `docs/product/page-requirements.md`：网页页面需求
- `docs/api/diagnosis-api-draft.md`：诊断接口 JSON 草案
- `docs/plans/2026-05-15-speech-diagnosis-design.md`：设计说明
- `docs/plans/2026-05-15-speech-diagnosis-implementation.md`：实施计划
