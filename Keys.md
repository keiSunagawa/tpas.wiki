## SettingKeys
tpasでは以下のsbt.SettingKeyを定義しています  
それぞれ `ThisBuild` Scopeで値を束縛することで使用できます (e.g `ThisBuild / tpasDefaultScope := testScope`)  

|key name|type|default value|descripiton|
|--|--|--|--|
|`tpasDefaultProject`|`String`|`"root"`|ファイル生成先のsub project名を文字列で指定します|
|`tpasDefaultScope`|`mainScope`<br>`testScope`|`"root"`|ファイル生成先のScopeをenum値で指定します|
|`tpasDefaultCodeType`|`scalaCode`<br>`scalaCode(version)`<br>`javaCode`|`"root"`|ファイル生成CodeTypeをenum値で指定します, この値は出力ファイルの拡張子に影響します|
|`tpasTemplateDir`|`String`|`"./templates"`|ファイル生成に使うテンプレートの設置ディレクトリを指定します|

* enum値は `import me.kerfume.tpas.dsl._` することで使用可能

## InoutKey
tpasでは以下のsbt.InputKeyを定義しています  
基本的にDSLを使うことを推奨しており, このTaskKeyを直接使用することはありません  
### `tpas`
引数の情報でtemplateよりファイルを生成します  
引数は `key=value` 方式で指定し、`value` 値は `""` で囲むができます  

|arg name|example value|descripiton|
|--|--|--|
|`dst`|`com.example.Hello`|package指定の生成先を指定します、拡張子やsub projectは他の引数によって保管されます|
|`tpl`|`Hello.tpl.scala`|templateファイル名を指定します|
|`val`|`{ "foo": "bar" }`|templateに適用する変数リストをjson形式で指定します|
|`prj`|`root`|生成先のsub projectを指定します、指定しなかった場合、`tpasDefaultProject` の値が使用されます|
|`scp`|`main`|生成先のscopeを指定します、指定しなかった場合、`tpasDefaultScope` の値が使用されます|
|`ctp`|`scala`|生成先のcode typeを指定します、指定しなかった場合、`tpasDefaultCodeType` の値が使用されます|
