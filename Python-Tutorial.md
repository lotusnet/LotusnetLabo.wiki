# 1st Period
## Pythonの特徴
* 読みやすい文法
    * インデントでブロックを表す
* オブジェクト指向
    * クラス
    * プロパティとメソッド
    * 関数やモジュールなどもオブジェクトとして扱う
* インタプリタ
    * 対話形式で実行できる
* バッテリーインクルード
    * 標準ライブラリには、「バッテリーインクルード」と呼ばれる多くのモジュールが含まれている
    * 主なライブラリ
        * re
        * csv
        * json
        * math
        * urllib
        * unittest
        * threading
        * socket
        * http,ftplib,poplib,smtplib,smtpd
        * tkinter
        * pydoc
## Pythonコンソール
* help
    * 関数やクラスのドキュメントを確認できる
* dir
    * オブジェクトの持つ属性の名称を取得できる
# 2nd Period
## Pythonの組み込み型
* 数値
    * 整数(正の数/負の数を扱える)
* 浮動小数
* 文字列
* 真偽値
## 変数と代入
```python:代入
i = 1
```
## 複数の値の代入
```python:複数の値の代入
i = 1
j = 2
j, i = i , j
>>>  i,j
(2, 1)
```
## 真偽値と制御構文
* 真偽値(True/False)
* 制御構文
```python:制御構文
# 分岐 -- if
a = -10
b = 10
if a > 0:
    b = 1
elif a == 0:
    b = 0
else:
    b = -1
>>> b
-1
### ---------------
#反復 -- while
i = 1
while True:
    print(i)
    i += 1
    if i > 10:
        break
>>> 
1
2
# 中略
9
```
* 比較演算子
```python:比較演算子
x == y       x と y が等しい
X != y       x と y が等しくない
x > y        x は y よりも大きい
x < y        x は y よりも小さい
x >= y       x は y と等しいか大きい
x <= y       x は y と等しいか小さい
x in y       x という要素 が y に存在する
x not in y   x という要素 が y に存在しない
```
* 論理演算子
```python:論理演算子
x or y    x または y の少なくともどちらか 1 つが True なら True
          それ以外は False
x and y   x と y がどちらも True なら True
          それ以外は False
not x     x が True なら False、 x が False なら True
```
* アルゴリズム
    * 逐次実行、分岐、反復処理を組み合わせた処理の手順
# 3rd Period
* コレクション