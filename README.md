# LLM for Taiwan Drone License Test

## 專案簡介 / Project Overview

本專案使用大型語言模型（LLM）自動回答台灣無人機執照考試題目。透過 Keras Hub 和 Google 的 Gemma3 模型，實現了多選題的自動答題系統。

This project uses Large Language Models (LLM) to automatically answer Taiwan drone license test questions. It implements an automated multiple-choice question answering system using Keras Hub and Google's Gemma3 model.

## 功能特色 / Features

- ✅ 使用 Gemma3 4B Instruct 模型進行推理
- ✅ 支援 JSONL 格式的題目檔案
- ✅ 批次處理多選題
- ✅ 自動解析模型輸出並提取答案
- ✅ 生成 CSV 格式的答案檔案供提交

## 環境需求 / Requirements

### 硬體需求 / Hardware
- GPU 記憶體：建議至少 8GB（使用 bfloat16 精度）
- 可調整 `max_images_per_prompt` 和 `sequence_length` 參數以適應較小的 GPU

### 軟體需求 / Software
```
keras-hub (latest version)
keras (latest version)
numpy
pandas
tqdm
```

### Backend 支援 / Supported Backends
- JAX (預設 / Default)
- TensorFlow
- PyTorch

## 安裝說明 / Installation

```bash
# 移除舊版 keras-hub
pip uninstall -y keras-hub

# 安裝最新版本
pip install -U keras-hub
pip install -U keras
```

## 使用方法 / Usage

### 1. 準備資料 / Prepare Data

將無人機考試題目檔案放置於指定路徑：
```
/kaggle/input/113-2-ntut-dl-app-hw3/tw_drone_pro_license_test_shuffled_en.jsonl
```

題目格式應為 JSONL，每行包含一個 JSON 物件，至少包含 `prompt` 欄位。

### 2. 執行筆記本 / Run Notebook

按順序執行 `LLM for Taiwan Drone License Test.ipynb` 中的所有儲存格。

### 3. 主要步驟 / Main Steps

1. **載入模型**：使用 Gemma3 4B Instruct 模型
```python
gemma_lm = keras_hub.models.Gemma3CausalLM.from_preset(
    "gemma3_instruct_4b",
    dtype="bfloat16",
)
```

2. **設定提示模板**：格式化問題輸入
```python
PROMPT_TEMPLATE = """<start_of_turn>user
{question}
<end_of_turn>
<start_of_turn>model
"""
```

3. **批次處理**：對所有題目進行推理並提取答案

4. **輸出結果**：生成 `test_answers.csv` 檔案

### 4. 輸出格式 / Output Format

生成的 CSV 檔案格式：
```csv
Id,Category
0,A
1,B
2,C
...
```

## 專案結構 / Project Structure

```
113-2 DL APP HW LLM for Taiwan Drone License Test/
├── LLM for Taiwan Drone License Test.ipynb  # 主要筆記本
├── README.md                                 # 本檔案
└── test_answers.csv                          # 輸出答案檔（執行後生成）
```

## 模型配置 / Model Configuration

- **模型名稱**：Gemma3 4B Instruct
- **資料型別**：bfloat16（節省記憶體）
- **最大圖片數量**：2（可調整）
- **序列長度**：768（可調整）

## 注意事項 / Notes

1. 本專案預設使用 JAX 作為 Keras backend
2. 需要足夠的 GPU 記憶體執行 4B 參數的模型
3. 如果記憶體不足，可以調整 `max_images_per_prompt` 和 `sequence_length` 參數
4. 模型輸出僅取最後一個字元作為答案（A/B/C/D）

## 課程資訊 / Course Information

- **課程**：113-2 深度學習應用 (DL APP)
- **作業**：HW3 - LLM 應用
- **學校**：台北科技大學 (NTUT)

## 授權 / License

本專案為教育用途。

## 參考資源 / References

- [Keras Hub Documentation](https://keras.io/keras_hub/)
- [Gemma Models](https://ai.google.dev/gemma)
- [Kaggle Notebooks](https://www.kaggle.com/code)

---

*Last Updated: March 3, 2026*
