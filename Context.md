tpasはmustache templateへ渡す変数リストjsonに自動でctxオブジェクトを追加します  
ctxオブジェクトは生成時のメタデータなどの値を持ちます  
現在ctxには以下のメンバが存在します  

|member name|descripiton|
|--|--|--|
|`ctx.name`|ファイル名から拡張子を取り除いたもの|
|`ctx.package`|ファイルの定義package|
