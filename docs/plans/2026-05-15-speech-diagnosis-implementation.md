# 听障用户汉语发音诊断系统 实施计划

> **给 Claude：** 必须使用 `superpowers:executing-plans` 子技能，按任务逐项执行本计划。

**目标：** 构建第一版网页端发音诊断 MVP，支持输入标准文本、录音、提交分析，并展示“错误类型 + 宏集 + 原因 + 建议”的诊断报告。

**架构方案：** 先实现前端可用体验和 mock 诊断数据，再预留真实后端 API。页面使用单页工具流：输入文本、录音、分析中、报告展示。诊断分类体系来自 `docs/taxonomy/pronunciation-taxonomy.md`。

**技术栈：** 建议使用 React + TypeScript + Vite；浏览器录音使用 MediaRecorder API；测试使用 Vitest 和 React Testing Library。

---

## 任务拆解

### 任务 1：初始化前端项目

**涉及文件：**

- 新建：`package.json`
- 新建：`index.html`
- 新建：`src/main.tsx`
- 新建：`src/App.tsx`
- 新建：`src/styles.css`
- 新建：`tsconfig.json`
- 新建：`vite.config.ts`

**步骤 1：创建 Vite React TypeScript 项目骨架**

建立最小可运行结构，确保 `npm install` 后可以启动。

**步骤 2：运行开发服务器**

运行：`npm run dev`
预期：本地页面能打开，并显示发音诊断工具首页。

**步骤 3：提交变更**

```bash
git add package.json index.html src tsconfig.json vite.config.ts
git commit -m "chore: initialize speech diagnosis web app"
```

### 任务 2：定义诊断数据模型

**涉及文件：**

- 新建：`src/domain/diagnosisTypes.ts`
- 新建：`src/domain/taxonomy.ts`
- 测试：`src/domain/taxonomy.test.ts`

**步骤 1：先写一个失败的测试**

测试宏集编码能映射到中文名称，严重程度能排序。

```ts
import { getMacroSetName, sortIssuesBySeverity } from "./taxonomy";

it("maps macro set code to display name", () => {
  expect(getMacroSetName("INITIAL")).toBe("声母发音差异");
});

it("sorts issues by severity descending", () => {
  const issues = [
    { id: "a", severity: 1 },
    { id: "b", severity: 3 }
  ];
  expect(sortIssuesBySeverity(issues)[0].id).toBe("b");
});
```

**步骤 2：运行测试，确认它先失败**

运行：`npm test -- src/domain/taxonomy.test.ts`
预期：失败，因为实现文件不存在或函数不存在。

**步骤 3：编写类型和最小实现**

定义 `DiagnosisReport`、`DiagnosisIssue`、`MacroSetCode`、`Severity` 等类型，并实现映射和排序。

**步骤 4：再次运行测试**

运行：`npm test -- src/domain/taxonomy.test.ts`
预期：通过。

**步骤 5：提交变更**

```bash
git add src/domain
git commit -m "feat: add diagnosis taxonomy domain model"
```

### 任务 3：实现 mock 诊断服务

**涉及文件：**

- 新建：`src/services/mockDiagnosisService.ts`
- 测试：`src/services/mockDiagnosisService.test.ts`

**步骤 1：先写一个失败的测试**

测试传入文本后能返回包含 `summary`、`issues` 和 `practicePlan` 的报告。

**步骤 2：运行测试，确认它先失败**

运行：`npm test -- src/services/mockDiagnosisService.test.ts`
预期：失败。

**步骤 3：实现 mock 服务**

服务函数：

```ts
export async function analyzePronunciation(input: {
  text: string;
  audioBlob: Blob;
}): Promise<DiagnosisReport>
```

第一版根据文本中是否包含常见目标字生成稳定 mock 结果，例如“知/是/日”触发平翘舌示例，“明/今”触发鼻音或声调示例。

**步骤 4：再次运行测试**

运行：`npm test -- src/services/mockDiagnosisService.test.ts`
预期：通过。

**步骤 5：提交变更**

```bash
git add src/services
git commit -m "feat: add mock pronunciation diagnosis service"
```

### 任务 4：实现录音组件

**涉及文件：**

- 新建：`src/components/RecorderPanel.tsx`
- 新建：`src/components/RecorderPanel.test.tsx`
- 修改：`src/App.tsx`

**步骤 1：先写一个失败的测试**

测试初始状态显示“开始录音”，录音完成后显示“重新录制”和“试听录音”。

**步骤 2：运行测试，确认它先失败**

运行：`npm test -- src/components/RecorderPanel.test.tsx`
预期：失败。

**步骤 3：实现组件**

使用 MediaRecorder API。处理状态：

- idle
- recording
- recorded
- error

**步骤 4：再次运行测试**

运行：`npm test -- src/components/RecorderPanel.test.tsx`
预期：通过。

**步骤 5：提交变更**

```bash
git add src/components/RecorderPanel.tsx src/components/RecorderPanel.test.tsx src/App.tsx
git commit -m "feat: add browser recording panel"
```

### 任务 5：实现输入与分析流程

**涉及文件：**

- 新建：`src/components/TextPromptInput.tsx`
- 新建：`src/components/AnalysisProgress.tsx`
- 修改：`src/App.tsx`
- 测试：`src/App.test.tsx`

**步骤 1：先写一个失败的集成测试**

测试用户输入文本、模拟录音完成、点击开始分析后，页面显示分析步骤。

**步骤 2：运行测试，确认它先失败**

运行：`npm test -- src/App.test.tsx`
预期：失败。

**步骤 3：实现流程状态机**

状态：

- input
- ready
- analyzing
- report
- error

**步骤 4：再次运行测试**

运行：`npm test -- src/App.test.tsx`
预期：通过。

**步骤 5：提交变更**

```bash
git add src/components src/App.tsx src/App.test.tsx
git commit -m "feat: add diagnosis input and analysis flow"
```

### 任务 6：实现诊断报告页面

**涉及文件：**

- 新建：`src/components/DiagnosisSummary.tsx`
- 新建：`src/components/SyllableIssueList.tsx`
- 新建：`src/components/PracticeSuggestion.tsx`
- 修改：`src/App.tsx`
- 测试：`src/components/DiagnosisReport.test.tsx`

**步骤 1：先写一个失败的测试**

测试报告能展示宏集名称、问题类型、原因、建议和严重程度。

**步骤 2：运行测试，确认它先失败**

运行：`npm test -- src/components/DiagnosisReport.test.tsx`
预期：失败。

**步骤 3：实现报告组件**

按严重程度排序。宏集展示遵循：

- INITIAL：声母发音差异
- FINAL：韵母发音差异
- TONE：声调发音差异
- PROSODY：语流节奏差异
- VOICE_RESONANCE：发声与共鸣差异

**步骤 4：再次运行测试**

运行：`npm test -- src/components/DiagnosisReport.test.tsx`
预期：通过。

**步骤 5：提交变更**

```bash
git add src/components src/App.tsx
git commit -m "feat: render pronunciation diagnosis report"
```

### 任务 7：打磨无障碍和视觉体验

**涉及文件：**

- 修改：`src/styles.css`
- 修改：相关组件文件

**步骤 1：检查键盘可用性**

确认输入、录音、重录、分析、返回按钮均可键盘操作。

**步骤 2：补充 aria 标签和状态文本**

重点处理录音状态、分析进度、错误提示。

**步骤 3：检查移动端布局**

运行：`npm run dev`，用浏览器检查 375px 和 1440px 宽度。

**步骤 4：提交变更**

```bash
git add src
git commit -m "style: refine accessible diagnosis experience"
```

### 任务 8：接入真实后端前的 API 适配层

**涉及文件：**

- 新建：`src/services/diagnosisClient.ts`
- 修改：`src/services/mockDiagnosisService.ts`
- 修改：`src/App.tsx`

**步骤 1：定义统一接口**

```ts
export interface DiagnosisClient {
  analyze(input: { text: string; audioBlob: Blob }): Promise<DiagnosisReport>;
}
```

**步骤 2：实现 mock client**

当前默认使用 mock client。

**步骤 3：预留 HTTP client**

保留 `HttpDiagnosisClient` 框架，但第一版不启用。

**步骤 4：提交变更**

```bash
git add src/services src/App.tsx
git commit -m "feat: add diagnosis client abstraction"
```

## 验证方式

完成后运行：

```bash
npm install
npm test
npm run dev
```

手动验证：

- 输入“你知道今天是什么日子吗”
- 完成一次录音
- 点击开始分析
- 能看到声母、声调等 mock 诊断结果
- 报告包含宏集、原因、建议和严重程度

## 风险与注意事项

- MediaRecorder 在不同浏览器上的 MIME 类型支持不同，需要做兼容处理。
- 第一版 mock 诊断必须明确标注为演示，不要暗示已经完成真实医学诊断。
- 后续真实检测需要引入音频质量检测、拼音转换、强制对齐和声学特征提取。
- 听障用户相关音频数据必须考虑隐私、授权和本地删除机制。
