Welcome to the 2016fallcp_hw wiki!
#week1
自學能力 + 程式能力 + 想像能力 = 創造力
自學能力 - 自學能力是指一個人獨立學習的能力, 也是一個人獲取知識的能力. 它是一個人多種智力因素的結合和多種心理機制參與的綜合性能力. 自學能力也是衡量一個人可持續發展能力的重要要素. 
程式能力 - 利用工具安排規劃特定格式化流程的能力.
想像能力 - 因想而成像, 思令其成真之能力.

#week2
建立自己的網站
fork 2016fallcp

#week3
建立一個作業倉儲2016fallcp_hw
ShareX錄製影片
Vimeo上傳影片

#week4
修改Proxy (proxy.mde.tw)
連接埠:3128
使用近端程式修改 (start.dat)

#week6
git clone
git beanch (分支)
cd 名稱 (更換目錄)
mkdir 名稱 (建立子目錄)
Y:\名稱 > git clone 連結網址
EX. cd tmp -> git clone 連結網址 -> 2016fallcpb -> user -> yen.leo

#week7
() 函式、功能
([]) (元素)
for i in range (起始,上限,增量值)
range (圈定範圍)
end="" (去除跳行)
sep="" (去除空格)
split(",") (切割)
:-1

#week8
SciTE使用
data2 = open("w6_group.txt").read()
1#print(data2)
group = data2.splitlines()
2#print(group)
3#print(group[0]) result_g = []
for i in group: 4#print(i)
5#print(i.split(",")[:-1])
for j in i.split(",")[:-1]:
    result_g.append(j)
print(result_g)
data3 = open("w6_list.txt").read() registered = data3.splitlines()[:-1] print(registered)
for m in registered: if m not in result_g: print(m)

#week9
期中考

#week10
@edit 與 @button 用法
ctrl+B 用法(執行)
try:except:用法
Web blog = weblog (www->browser)
category(類別)
tag(標籤)
search(尋找)
date(日期)
pelican markdown html
圖書館借書

#week11
吉他譜

#week12
顯示出空格
程式導出並展示
重點訊息上加標籤

#week13
吉他譜練習

#week15
~script type="text/python3"@
from browser import document
from browser import alert
def get_input(ev):
    the_input= input("請輸入")
    alert("輸入為:"+str(the_input))
先定義一個input事件
input事件為 "請輸入"
之後會產生"輸入為(你輸入的字串)"
document['ch01'].bind('click',get_input)
~/script@
~button id="ch01">取輸入後, 列印出來~/button@
將這整個命令取名為"ch01"
只要滑鼠使用點擊，就能執行get_input指令
設定一個叫做"取輸入後, 列印出來"的按鈕
把 "~" 改成 "<"
把 "@" 改成 ">"

#week16
猜數字