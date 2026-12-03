# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[u12627018]
* **姓名**：[高浩倫]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[請填寫您安裝的狀態：Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [X] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [X] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [X] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [X] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [X] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

### 8. README.md 更新

### 請將以下「Week 4 任務清單」複製貼上，並將您本週已完成的項目打勾（`[x]`）：
### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。



## Week 8：正則表示式的應用與ai題似詞的挑戰

- **我請 AI 幫忙做什麼**:教我正則表示法怎麼用和輸出反測得程式
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：前面是 TODO的填空是什麼，你能用白話文依序解釋每個符號的意義，用一句話說明xxx在做什麼，能給我反測得程式嗎
  ```text
  （貼上）
  ```
- **AI 的答案第一次就能用嗎？** [X] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：用程式去反測
- **下次我會怎麼做**：可能可以在而外確認例如用多個AI去驗證
-->

## Week 9：期中報告

- **我請 AI 幫忙做什麼**：寫任務 1-A、1-B、1-C 的正則表示式，並說明每個符號在做什麼，以及什麼情況不該被改到。
- **我寫的關鍵提示詞** (只貼你自己寫的部分)：如幫我解釋然後給我範例去找例如
  ```text
  截圖要截真實檔的 raw / cleaned 對照，不能用 notebook 範例
  怎麼分辨 1-A、1-B、1-C（有沒有 /、是刪標題還是合併）
  指標表怎麼從 metrics.json 填
  儀表板解讀、查證、還有問題的 chunk、批次處理後 chunk 為什麼變少
  
  ```
- **AI 的答案第一次就能用嗎？** [x] 能　[ ] 不能，我改了 ___
- **我怎麼確認 AI 的答案是對的** (測試、斷言、看輸出、查文件)：一樣我會請ai幫我做反測的東西
- **下次我會怎麼做**：下的指令可能要在更精準一點輸出的結果才會比較完整




### weel 10 下課前檢查清單

- [x] 第一節 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [ ] 反思 3 題已作答
- [ ] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳

### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 |  0.75|  0.79|
  | B 固定長度+重疊 |  0.67|  0.83|
  | C 依條文(無標題) |  0.67|  0.83|
  | D 依條文+標題 |  0.71|  0.88|
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [x] (選做) 改一個設定再比較一次