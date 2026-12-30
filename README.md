# Local RAG Knowledge-Base Assistant (`local-rag-kb-assistant`)

[English](#english) | [中文](#中文)

---

## English

**Local RAG Knowledge-Base Assistant** is a multi-vendor, privacy-first local knowledge base Q&A system designed to work seamlessly with **Nvidia NIM**, **Ollama**, and **OpenAI-compatible endpoints**.

### Features
- **Multi-Vendor LLM & Embedding Support**: Switch instantly between Nvidia NIM (lightning-fast GPU-accelerated inference), Ollama (local offline private execution), and OpenAI-compatible APIs.
- **Lightweight & High-Performance RAG**: Fast document chunking, vector embedding generation, and semantic similarity search.

### Quick Start
```bash
git clone https://github.com/rui-ax002/local-rag-kb-assistant.git
cd local-rag-kb-assistant
pip install -r requirements.txt
python app.py --help
```

---

## 中文

**本地 RAG 知识助手 (`local-rag-kb-assistant`)** 是一个支持 **Nvidia NIM**、**Ollama** 以及 **OpenAI 兼容接口**的多供应商本地知识库问答系统，兼顾极速推理与隐私安全。

### 核心功能
- **多供应商支持**：无缝切换 Nvidia NIM（企业级极速推理）、Ollama（本地离线运行）与 OpenAI 兼容端点。
- **高效 RAG 检索**：内置文档切片、向量嵌入与语义相似度计算。

### 快速开始
```bash
git clone https://github.com/rui-ax002/local-rag-kb-assistant.git
cd local-rag-kb-assistant
pip install -r requirements.txt
python app.py --help
```

## License
MIT License