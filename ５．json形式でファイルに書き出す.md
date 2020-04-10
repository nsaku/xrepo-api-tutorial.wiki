## やること

* json形式でデータをファイルに書き出す方法を確認します。

食レポAPIで取得したデータをそのまま保存しておくほか、json形式のデータの「形」を確認するのに便利なので、おさえておきましょう。


## APIでデータ取得

test4.pyを作り、コードを書きましょう。

```python
import requests
import json                   　　　　　　　　　　　# ---- 追加

url = "http://metabolites.in/foods/api/dl-info-peaks/01026"

file_info = requests.get( url ).json()

out_file = "out4.json"　　　　　　　　　　　　　# ---- 以下を編集

fh_out = open( out_file, "w", encoding="utf-8" )
json.dump( file_info, fh_out, indent=4, ensure_ascii=False )
fh_out.close()

```
