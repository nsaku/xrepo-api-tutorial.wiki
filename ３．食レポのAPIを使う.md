## ここでやること

* 食レポのAPIを使ってデータを取得する方法を確認します。

食レポのAPIの詳細は、食レポの[「ヘルプ」→「APIによる高度な利用」](http://metabolites.in/foods/about/api)に詳しく記載
されています。

この項では、例として、「[ダウンロードできるピークデータのZIPファイルの情報を取得する](http://metabolites.in/foods/about/api#about-api-json-dl-info-peaks)」というAPIを使って、pythonからの利用の仕方を確認します。


## APIの確認

ブラウザで、下記のページにアクセスします。

http://metabolites.in/foods/api/dl-info-peaks/01026

下記のような結果がブラウザ上に表示されたと思います。
```
{"name":"01026_peaks.zip","size":2.530384}
```

このAPIは、食品番号「01026」の「こむぎ [パン類] 食パン」について、
ユーザーがダウンロードできるピーク情報が入ったzipファイルの、
* name: ファイル名
* size: ファイルサイズ（MB）

を返しています。

※ブラウザによっては、上記URLにアクセスすると、「名前を付けて保存」を聞かれることが
あります。適当なファイル名を付けた後でファイルを開くと、上記と同じ結果が記載されていることと思います。


「01026」の部分を、他の食品番号（例えば「01080」、玄米）に変更すると、その食品のファイルの情報が返ります。

http://metabolites.in/foods/api/dl-info-peaks/01080

```
{"name":"01080_peaks.zip","size":0.804933}
```

<br/>

## プログラムの作成

* 「test2.py」というファイルを作りましょう。
* IDLEで編集します。

※上記までの操作は、「[２．](https://github.com/nsaku/xrepo-api-tutorial/wiki/%EF%BC%92%EF%BC%8EPython%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)」で確認できます。


以下の通りに記入します。
```python
import requests

url = "http://metabolites.in/foods/api/dl-info-peaks/01026"

response = requests.get(url)

print( response.text )
```

* ファイルを保存して実行します。

```
============== RESTART: C:\Users\sakura\Desktop\python\test2.py ==============
{"name":"01026_peaks.zip","size":2.530384}
>>> 
```

ブラウザで見た時と同じ結果が得られています。

※ requestsというモジュールがインストールされていないと、エラーになります。[１．環境設定と確認](https://github.com/nsaku/xrepo-api-tutorial/wiki/%EF%BC%91%EF%BC%8E%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A%E3%81%A8%E7%A2%BA%E8%AA%8D)に従ってrequestsモジュールをインストールしてください。

<br/>

## プログラムの説明

* `request.get( url )`で、HTTPアクセスした結果を得て、
* `response`に格納し、
* そのテキスト情報（`response.text`）を、`print`で表示しています。
