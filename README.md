作業 7｜重力測站資料約化
📖 中文題目說明與解答
題目（作業 7 · Homework 7）
已知某重力測站的下列資料：

緯度 Latitude：48.1195° N
經度 Longitude：12.1878° E
高程 Elevation：487.9 m
觀測重力 Observed gravity：980,717.39 mGal
（a）請計算：
theoretical gravity（理論重力）
free air correction（自由空氣修正）
Bouguer correction（布蓋修正）
free air gravity anomaly（自由空氣重力異常）
Bouguer gravity anomaly（布蓋重力異常）
（b）假設同一個測站搬到海面上、下方水深 487.9 m（緯度、經度、觀測重力都不變），重新計算自由空氣與布蓋重力異常。
💡 核心想法
地表量到的重力不是「真實的地心重力」，而是被高度、地形、介質蓋（或補）了一層。因此需要：

觀測值 g_obs → 減理論重力 g_th → 加自由空氣修正 FAC → 減布蓋修正 BC → 得異常 Δg

理論重力（GRS80）：只跟緯度有關
自由空氣修正 FAC：FAC = 0.3086 × h
布蓋修正 BC：BC = 2πGρh = 0.04193 × ρ × h
🧭 解題步驟與公式
步驟	公式	結果
1	g_th = 978032.67715 × (1 + 0.00193185 sin²φ) / √(1 − 0.00669438 sin²φ)	≈ 980,901.7 mGal
2	FAC = 0.3086 × h = 0.3086 × 487.9	≈ +150.5 mGal
3	BC = 2πGρh = 0.04193 × 2.67 × 487.9（ρ = 2.67）	≈ 54.6 mGal
4	Δg_FA = g_obs − g_th + FAC	≈ −33.8 mGal
5	Δg_B = Δg_FA − BC	≈ −88.4 mGal
（a）陸地結果： 布蓋異常 −88.4 mGal

（b）海洋結果： 水深布蓋修正 BCw = 0.04193 × 1.03 × 487.9 ≈ 21.1、布蓋異常 −205.4 mGal

🌐 線上網站（GitHub Pages）
將此檔案放到 GitHub repo 後，啟用 GitHub Pages，網站網址為：

https://<你的帳號>.github.io/<你的Repo>/
🔗 GitHub 上傳
git init
git add homework7.html README.md
git commit -m "作業 7：重力測站資料約化"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<你的Repo>.git
git push -u origin main
⚠️ 免責聲明
本頁數值僅供學習與驗算使用；實際答題時請依教科書與教授給定常數、密度與公式自行確認。
