段考
@language md
Title: w10
Date: 2016-11-14 12:00
Category: Misc
Tags: 使用導引, 創造力, 表達能力, 協同設計
Author: yen

Brython 繪圖

<!-- PELICAN_END_SUMMARY -->

繪圖流程,導入資料庫,啟動,然後引用各種模組開始繪圖

<!-- 導入 Brython 標準程式庫 -->
<script type="text/javascript" 
    src="https://cdn.rawgit.com/brython-dev/brython/master/www/src/brython_dist.js">
</script>

<!-- 啟動 Brython -->
<script>
window.onload=function(){
brython(1);
}
</script>

<!-- 以下實際利用  Brython 畫一條直線 -->
<canvas id="japanflag1" width="600" height="250"></canvas>
<script type="text/python3">
from browser import document as doc
import math
# 準備繪圖畫布
canvas = doc["japanflag1"]
ctx = canvas.getContext("2d")
 
# 以下可以利用 ctx 物件進行畫圖
# 先畫一條直線
ctx.beginPath()
# 設定線的寬度為 1 個單位
ctx.lineWidth = 1
# 將畫筆移動到 (100, 100) 座標點
ctx.moveTo(0, 0)
# 然後畫直線到 (150, 200) 座標點
ctx.lineTo(0, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(30, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(30, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(60, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(60, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(90, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(90, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(120, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(120, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(150, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 200)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 0)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 0)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 50)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 50)
# 將畫筆移動到 (0, 100) 座標點
ctx.moveTo(0, 100)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 100)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 150)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 150)
# 將畫筆移動到 (150, 100) 座標點
ctx.moveTo(0, 200)
# 然後畫直線到 (100, 200) 座標點
ctx.lineTo(150, 200)
# 設定顏色為藍色, 也可以使用 "rgb(0, 0, 255)" 字串設定顏色值
ctx.strokeStyle = "blue"
# 實際執行畫線
ctx.stroke()
ctx.closePath()
</script>