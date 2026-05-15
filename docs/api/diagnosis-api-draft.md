# 诊断接口草案

## POST /api/diagnosis

提交标准文本和用户朗读录音，返回结构化诊断报告。

### 请求

使用 `multipart/form-data`。

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| text | string | 是 | 标准朗读文本 |
| audio | file | 是 | 用户朗读录音 |
| locale | string | 否 | 默认 `zh-CN` |
| userProfile | string | 否 | 用户画像 JSON 字符串，第一版可为空 |

### 响应

```json
{
  "requestId": "diag_20260515_001",
  "text": "你知道今天是什么日子吗",
  "pinyin": [
    {"char": "你", "syllable": "ni3"},
    {"char": "知", "syllable": "zhi1"},
    {"char": "道", "syllable": "dao4"}
  ],
  "summary": {
    "overallIntelligibility": 2,
    "primaryMacroSets": [
      "INITIAL",
      "TONE"
    ],
    "mainFindings": [
      "平翘舌前化较明显",
      "二声上扬幅度不足"
    ]
  },
  "issues": [
    {
      "id": "issue_001",
      "char": "知",
      "targetSyllable": "zhi1",
      "timeRangeMs": [820, 1040],
      "macroSet": {
        "code": "INITIAL",
        "name": "声母发音差异"
      },
      "type": {
        "code": "INITIAL_RETROFLEX_FRONTING",
        "name": "平翘舌前化"
      },
      "diagnosis": "zh 发音听感接近 z，翘舌动作不足。",
      "reason": "舌尖后卷不足，发音位置偏前。",
      "suggestion": "先练 shi/si 对比，再练 zhi/zi 对比，注意舌尖上抬。",
      "severity": 2,
      "confidence": 0.78,
      "evidence": {
        "expected": "retroflex affricate",
        "observed": "alveolar-like onset",
        "features": {
          "spectralDistance": 0.64
        }
      }
    }
  ],
  "practicePlan": [
    {
      "title": "平翘舌对比",
      "targetType": "INITIAL_RETROFLEX_FRONTING",
      "items": ["si-shi", "zi-zhi", "ci-chi"]
    }
  ]
}
```

## 宏集编码

| code | 名称 |
|---|---|
| INITIAL | 声母发音差异 |
| FINAL | 韵母发音差异 |
| TONE | 声调发音差异 |
| PROSODY | 语流节奏差异 |
| VOICE_RESONANCE | 发声与共鸣差异 |
| INTELLIGIBILITY | 可懂度影响 |

## 错误响应

```json
{
  "error": {
    "code": "AUDIO_TOO_SHORT",
    "message": "录音时间太短，请至少朗读 2 秒。",
    "action": "请重新录制完整句子。"
  }
}
```

## 常见错误码

| code | 说明 |
|---|---|
| TEXT_REQUIRED | 缺少标准文本 |
| AUDIO_REQUIRED | 缺少录音文件 |
| AUDIO_TOO_SHORT | 录音太短 |
| AUDIO_TOO_QUIET | 音量太低 |
| AUDIO_TOO_NOISY | 背景噪声过大 |
| ALIGNMENT_FAILED | 文本和录音无法对齐 |
| ANALYSIS_UNAVAILABLE | 分析服务不可用 |

## 第一版实现策略

第一版前端可以先使用 mock 响应构建完整体验。后端分析能力逐步接入：

1. 文本转拼音
2. 录音上传
3. 基础音频质量检测
4. 强制对齐
5. 声学特征提取
6. 规则或模型分类
