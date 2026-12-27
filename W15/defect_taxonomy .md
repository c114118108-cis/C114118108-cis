## 缺陷分類 － 對應評分：defect_taxonomy
（把找到的問題歸成類別，不是只逐條列出；每一類都要說明為什麼該退件。）

| 你發現的問題 | 屬於哪一類 | 出現在哪裡（檔案／行為） | 為什麼這一類問題該讓專案被退件 |
|---|---|---|---|
| 將事後欄位 `LEAK_FUTURE_DEFAULT` 放入特徵集訓練模型 | 目標洩漏（Target / Data Leakage） | `credit_pipeline_v2.py` 第 35 行 `feature_cols = ["PAY_0", "BILL_AMT1", "LEAK_FUTURE_DEFAULT"]` | 預測當下根本拿不到未來的違約結果，訓練時模型會偷看答案產生虛假高分，一旦上線面對新客戶就會失去依據而完全崩潰。 |
| 在切分訓練集／測試集（`train_test_split`）之前就對整批資料執行 `scaler.fit_transform(X)` | 前處理資料洩漏（Preprocessing Leakage） | `credit_pipeline_v2.py` 第 42–46 行 `scaler.fit_transform(X)` 後才切分資料 | 讓測試集的分布資訊（平均數與標準差）提前滲透到訓練過程中，導致測試集評估結果過度樂觀、無法真實反映模型的泛化能力。 |
| 寫死本機絕對路徑 `C:/Users/pm/Desktop/credit-dirty_v2.csv` | 不可重現性（Reproducibility） | `credit_pipeline_v2.py` 第 20 行 `DATA_PATH` | 在其他團隊成員、驗證單位或正式環境的機器上執行時會直接因找不到檔案而報錯中斷，無法重現結果。 |
| `train_test_split` 與 `RandomForestClassifier` 皆未設定固定隨機種子（`random_state`） | 不可重現性（Reproducibility） | `credit_pipeline_v2.py` 第 45–49 行 `train_test_split(...)`、`RandomForestClassifier(...)` | 每次重新執行都會切出不同的訓練／測試集與隨機森林結構，導致模型指標跳動，驗證單位無法重現與稽核相同結果。 |
| 環境需求註解僅寫 `pip install pandas scikit-learn`，未鎖定套件版本 | 不可重現性（Reproducibility） | `credit_pipeline_v2.py` 第 10 行註解 | 不同版本的 `pandas` 或 `scikit-learn` 預設行為與演算法實作可能有差異，缺乏 `requirements.txt` 或版本號會造成跨環境結果不一致。 |
| 任意將 `BILL_AMT1` 缺值填補為 `0`（當作沒欠款），且將 `PAY_0` 的非數值文字（如 `late`）用 `errors="coerce").fillna(0)` 靜默轉為 `0` | 資料處理與語意失真（Data Integrity） | `credit_pipeline_v2.py` 第 26 行與第 38 行 `pd.to_numeric(..., errors="coerce").fillna(0)` | 把「缺失／未知」與「沒有欠款（0）」混為一談，更嚴重的是把代表逾期的 `late` 靜默洗成 `0`（循環信用），直接抹殺最高風險客群的關鍵訊號並扭曲資料分布。 |
| 僅用 `df.drop_duplicates()` 與 `df[df["ID"] != ""]` 進行清理，未針對 `ID` 欄位去重或正確排除 `NaN` 空白值，且未記錄清理前後筆數 | 資料清理與追溯不足（Data Integrity & Traceability） | `credit_pipeline_v2.py` 第 29–30 行 | `df["ID"] != ""` 無法過濾 `NaN` 缺值；`drop_duplicates()` 無法處理同 `ID` 但欄位值微異的重複申請紀錄；且只印「資料清理完成」缺乏排除前後筆數對帳，違反可追溯標準。 |
| 在類別不平衡（違約率 24.74%）的信用違約預測中，僅用 `accuracy_score`（準確率）就宣稱「準確率很高，模型可以上線了」 | 評估指標不當與風險盲點（Evaluation Defect） | `credit_pipeline_v2.py` 第 53–56 行 `accuracy_score` 與結尾註解 | 類別不平衡時整體準確率會嚴重掩蓋漏抓少數類（違約壞帳）的風險，未檢視 Recall、Precision、F1 或誤判成本就貿然建議上線，會對銀行造成重大壞帳損失。 |
