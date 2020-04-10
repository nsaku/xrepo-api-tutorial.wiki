## ここでやること

* 食レポのAPIを使ってデータを取得する方法を確認します。

食レポのAPIの詳細は、食レポの[「ヘルプ」→「APIによる高度な利用」](http://metabolites.in/foods/about/api)に詳しく記載
されています。

この項では、「[ダウンロードできるピークデータのZIPファイルの情報を取得する](http://metabolites.in/foods/about/api#about-api-json-dl-info-peaks)」というAPIを使って、pythonからの利用の仕方を確認します。


## APIの確認

ブラウザで、下記のページにアクセスします。

http://metabolites.in/foods/api/dl-info-peaks/01026

```
{"name":"01026_peaks.zip","size":2.530384}
```
※

## プログラムの作成

* 「test2.py」というファイルを作りましょう。
* IDLEで編集します。

※上記までの操作は、「[２．](https://github.com/nsaku/xrepo-api-tutorial/wiki/%EF%BC%92%EF%BC%8EPython%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B)」で確認できます。

