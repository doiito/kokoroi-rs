# 更新履历 (Changelog)

## v0.1.3 — 2026-08-04

### 修复
- **模型自动下载 404**：下载 URL 指向不存在的 release tag `model-files-v1.1`，导致 Windows/Linux 首次运行自动下载 `kokoro-v1.1-zh-m.onnx` 与 `voices-v1.0.bin` 均返回 404。已修正为 `v0.1.2` tag（`koko.rs` 默认 URL + `scripts/download_models.sh`、`scripts/download_voices.sh`）。
- **Web 服务长文本生成失败/被截断**：`/tts` 与 `/tts/stream` 收集音频时使用硬编码 5 秒超时（`pop_next(5000)`）并把超时当作失败条件。单分片推理超过 5 秒（长文本 + CPU 推理 + 模型预热）时收集循环直接放弃，返回空音频与 `total_duration: 0.0`。现改为完成式收集：
  - `/tts`：先等待流水线完成，再一次性取回全部音频；
  - `/tts/stream`：阻塞式取块 + 独立结束线程，全部音频块生成完毕后才发送 `Complete` 事件；
  - 顺带修正 `total_duration` 计算（原为 `idx * 48000` 估算，现按真实采样数计算）。

### 其他
- 内部 crate 版本同步为 0.1.3（`koko` / `kokoros` / `kokoros-server`）。

---

## v0.1.2 — 2026-07-24

### 重大变更
- **G2P 架构切换**：从 IPA 音素切换为 **Bopomofo（注音符号）**，配合 ZH_VOCAB 词表，中文发音更自然
- **模型升级**：kokoro-v1.0.onnx → **kokoro-v1.1-zh** 系列（S/M/L 三档）
- **CLI 默认模型**：`models/kokoro-v1.1-zh-m.onnx`（int8，79MB）

### 新功能
- 多音字消歧（如"银行" vs "行走"）
- 变调处理（一、不等字的变调规则）
- 三种模型精度可选：S(int4,47MB) / M(int8,79MB) / L(fp32,311MB)
- 服务器 SSE 页面：自动播放 + WAV 下载链接
- WASM 演示页：模型切换、Bopomofo API

---

## v0.1.1 — 2026-07-14

### 改进
- Linux musl 全静态构建（x86_64 / aarch64）
- Windows MSVC 构建（动态链接 onnxruntime.dll）
- 发布包含 CLI（`koko`）、HTTP 服务器（`kokoros-server`）与示例配置

---

## v0.1.0 — 2026-07-13

### 初始发布
- 高质量中文 TTS，支持 50+ 发音人风格
- CLI 工具（koko）+ HTTP API 服务器（kokoros-server）
- SSE 实时流式音频输出
- OpenAI 兼容 API
- 智能文本分片，支持长文本合成
- 多平台：x86_64/ARM64 Linux（musl 静态）、x86_64 Windows（MSVC）
