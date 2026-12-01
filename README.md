# Walmart 公開預測展示

Streamlit 部署入口：`public_app/streamlit_app.py`，Branch：`main`，Python：3.12。

唯讀呈現已訓練的正式 STL＋HW、LightGBM、LSTM 結果。提供 12 格區間圖、門市／部門查詢、固定 alpha 0.1／0.2／0.3／0.4／0.5、實際覆蓋率與篩選結果下載。只顯示 manifest 已發布的水準，不在網站訓練或上傳原始資料。

網站依賴位於 `public_app/requirements.txt`；不需要 PyTorch、GPU、LightGBM 或 XGBoost。

根目錄 index.html 為保留的舊版 GitHub Pages，並非最新 Streamlit 入口。
