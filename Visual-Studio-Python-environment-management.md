在使用VS建立環境前依樣需要先安裝Anaconda
這樣才可以在VS裡面用Conda 預載的包 如Numpy等
並且才可以在環境裡面透過
Conda install下載包
Python環境在VS裡面的樣子
![](https://imgur.com/WQUOQPW)

會顯示環境所在的位址
![](https://imgur.com/vBfhI1d)

新增環境可以選擇直接包含Conda的預下載包
就跟直接在Anaconda prompt新增環境是一樣的
也有選項可以直接勾選一併載入常用的包如numpy, pandas , tensorflow等
並且會跟VS的專案進行綑綁 在這個專案就專用這個包來作業
![](https://imgur.com/FB24hOi)

也可以用anaconda prompt管理 可以看到兩個其實是互通的
在anaconda prompt 輸入 conda env list 看到目前的conda 的環境清單
https://imgur.com/3YcBChD

然後再 activate 其中一個來看看
輸入 conda list 查看這個環境的包與版本
![](https://imgur.com/o26efFQ)

與VS顯示的相同
![](https://imgur.com/D5tzcYZ)

*pypi 與 conda 的分別
Pip 下載的是pypi 
Conda 下載的就是歸類在 conda

注意:這裡不管要解除安裝包 或是升級版本 建議只在VS或conda prompt的包管理環境其中一個進行如
果兩個交替使用很容易造成沒刪乾淨
很容易又重新安裝一直出現衝突最後只能整個環境砍掉重練
因為各個包互相相容的般本不同，需要調版本的狀況時常發生需要特別注意
