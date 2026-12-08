# Titanic 生存預測

建議使用 Python 3.11 或 3.12。

## 本機執行
在此資料夾開啟終端機：

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

首次讀取 Seaborn 資料集需要網路。

## Streamlit Community Cloud 部署
將 app.py、requirements.txt、README.md 上傳至 GitHub repository。
登入 https://share.streamlit.io/ ，建立 App，選擇 repository、branch 及 app.py 作為入口，按 Deploy。

## 模型
Random Forest，固定 random_state=42，80/20 分層切分。
數值缺失值使用中位數，類別使用眾數與 One-Hot Encoding；前處理只在訓練集 fit，避免資料洩漏。圖表使用全資料的獨立清理副本。
準確率由實際測試集計算。模型機率未校準，僅供教學。
