AI 个人知识库 (MindCache) 产品需求文档

版本 | 日期 | 状态 | 修改人 | 备注
--- | --- | --- | --- | ---
v1.1 | 2026-01-04 | 优化版 | Gemini | 引入 WASM 向量库、反囤积机制、修正存储策略
v1.0 | 2025-12-30 | 草案 | 大门 | 初始版本

## 1. 项目愿景 (Vision)

打破“书签坟场”的魔咒。不仅是“存储”，更是“消化”。
通过 Chrome 内置 AI 能力，将零散的网页链接转化为一个可搜索、可对话、**可流动**的个人第二大脑。
坚持 **Local-First (本地优先)** 原则，在保护隐私的前提下，利用浏览器端侧算力实现极速检索。

## 2. 目标用户 (Target Audience)

*   **囤积症患者 (The Collector)**：收藏了上千个网页，但永远找不到想要的那一个。
*   **知识工作者 (The Synthesizer)**：需要建立概念之间联系，而非单纯堆砌链接的开发者/研究员。
*   **隐私原教旨主义者**：绝对拒绝将浏览记录上传云端的用户。

## 3. 核心功能需求 (Functional Requirements)

### 3.1 智能管理层 (从“自动”变“辅助”)

*   **F-1.1 智能归档建议 (Smart Suggestions)**：
    *   AI **不直接**移动书签，而是分析内容后，在保存弹窗中提供 3 个“推荐文件夹”和 5 个“智能标签”。
    *   用户一键确认，保留最终控制权 (Human-in-the-loop)。
*   **F-1.2 反囤积机制 (Anti-Hoarding Protocol) [新增]**：
    *   **定期回顾**：每周生成一份“未读周报”，展示 3 个月前收藏但未点击的书签。
    *   **AI 摘要判决**：展示 AI 生成的一句话摘要，询问用户：“这篇还是没读，是否删除或归档？”
*   **F-1.3 链接健康卫士**：
    *   后台静默扫描，标记 404/重定向。对于 404 链接，自动尝试回溯本地快照或 Internet Archive。

### 3.2 深度找回与连接 (核心竞争力)

*   **F-2.1 高性能语义搜索 (WASM Vector Search)**：
    *   支持自然语言提问。
    *   **关键变更**：使用 `Voy` 或 `Orama` (WASM) 构建内存向量索引，而非线性扫描，确保 10k+ 数据量级下的毫秒级响应。
*   **F-2.2 此时此地 (Contextual Resurfacing) [新增]**：
    *   不仅在 Google 搜索结果页增强。
    *   当用户浏览任意新网页时，若内容与库中旧书签高度相关（相似度 > 0.85），侧边栏主动提示：“你存过相关的文章：[标题]”，促进知识连接。
*   **F-2.3 本地 RAG 问答**：
    *   基于选中的书签进行多文档总结与问答。

### 3.3 数据采集与存储 (轻量化策略)

*   **F-3.1 智能清洗 (Smart Parsing)**：
    *   使用 `@mozilla/readability` 提取正文，并**强制去除**所有 Base64 图片、视频标签、广告脚本。
*   **F-3.2 弹性快照 (Elastic Snapshot)**：
    *   **默认**：仅存储纯文本 (Markdown) + 元数据。
    *   **手动/高优**：用户手动标记“永久保存”的页面，才存储压缩后的 HTML (LZString 压缩) 到 IndexedDB。
    *   **配额管理**：设置存储上限 (如 500MB)，达到 80% 时触发清理建议。

## 4. 非功能需求 (Non-Functional Requirements)

### 4.1 隐私与安全 (Priority: P0)
*   **100% Local**：所有 Embedding 向量计算、索引构建均在客户端完成。
*   **数据导出**：支持导出为 Standard Markdown/JSON，方便迁移到 Obsidian/Notion。

### 4.2 性能指标 (Priority: P1)
*   **索引构建**：单页面处理（抓取+清洗+Embedding+入库）< 2秒。
*   **搜索延迟**：10,000 条数据下，语义搜索 Top-K 返回时间 < 200ms (依赖 WASM)。
*   **内存占用**：后台运行时内存占用 < 300MB。

## 5. 技术架构选型 (Updated)

*   **Extension Core**: Plasmo (React + TypeScript)
*   **Embedding Model**: Transformers.js (`Xenova/bge-small-zh-v1.5` - quantized 8-bit version for size/speed balance)
*   **Vector Database**: **Voy** (WASM-based semantic search engine) or **Orama**
*   **Storage**:
    *   Metadata/Vector: RxDB or Dexie.js (IndexedDB)
    *   Snapshots: IndexedDB (with LZ-string compression)
*   **Generative AI**: Chrome Built-in AI (Gemini Nano) with **Server-side Fallback** (OpenAI compatible API config for users without Canary chrome).

## 6. 产品路线图 (Roadmap)

### 第一阶段：MVP (The "Searchable" Brain)
*   实现 Browser Action 弹窗，支持一键清洗保存。
*   集成 Transformers.js + Voy 实现基础语义搜索。
*   数据看板：展示已收藏数量及存储占用。

### 第二阶段：Connection (The "Active" Brain)
*   实现 "Contextual Resurfacing" (内容关联推荐)。
*   接入 Chrome Gemini Nano API 实现“反囤积摘要”和“智能标签建议”。

### 第三阶段：Ecosystem
*   支持导出到 Notion/Obsidian 插件。
*   P2P 多设备同步 (WebRTC)。

## 7. 风险评估

*   **模型下载体积**：`bge-small-zh` 量化版约 20-30MB，首次加载需引导。**对策**：允许用户选择“仅关键词搜索”模式，稍后下载模型。
*   **Chrome AI 兼容性**：Gemini Nano 目前仅在部分设备/版本可用。**对策**：功能降级策略，没有 Nano 时隐藏“智能总结”功能，仅保留搜索。