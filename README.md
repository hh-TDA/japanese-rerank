# japanese-rerank

日本語対応のリランカーモデルを [Text Embeddings Inference (TEI)](https://github.com/huggingface/text-embeddings-inference) でホストするための構成です。

## モデル

| サービス名 | モデル | ポート |
|---|---|---|
| `bge-reranker` | [BAAI/bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3) | 8384 |
| `japanese-bge-reranker` | [hotchpotch/japanese-bge-reranker-v2-m3-v1](https://huggingface.co/hotchpotch/japanese-bge-reranker-v2-m3-v1) | 8385 |

## 必要環境

- Docker
- NVIDIA GPU + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

## 使い方

### 両方のサービスを起動

```bash
docker compose up -d
```

### 個別に起動

```bash
# 日本語モデルのみ
docker compose up -d japanese-bge-reranker

# ベースモデルのみ
docker compose up -d bge-reranker
```

### 停止

```bash
docker compose down
```

## APIの使用例

```bash
curl http://localhost:8385/rerank \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "query": "機械学習とは何ですか？",
    "texts": [
      "機械学習は人工知能の一分野です。",
      "今日の天気は晴れです。",
      "ディープラーニングはニューラルネットワークを使います。"
    ]
  }'
```
