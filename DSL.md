tpasはユーザがTemplate生成定義を容易にするために生成ルール記述DSLを提供しています  
DSL は `import me.kerfume.tpas.dsl._` をすることで定義できます  

## Def Task
- `defTpasTask(taskName: String)`  
task定義のエントリーポイントです  
この呼び出しからメソッドチェーンをつなげていき、最終的に `build` 関数を呼び出すことで  
sbt taskと引数 `taskName` のtaskが定義されます  

- `setParser(parser: String => Params)`  
tpasタスクは必ず一つ以上の引数を受け取ります  
このメソッドでは引数のすべてを一つの値として受け取り, Params型を返すことを要求します  
Paramsはtpasタスクで必要とする引数一覧を表した型で `minimum` または `full` 関数で生成することができます  

- `setParser(parser: Parser[Params])`  
このメソッドでは引数のparseするためのsbt Parserを受け取ります  
リッチなsbt Parserを利用することで `setParser(parser: String => Params)` より  
複雑なParserを定義することができます, また、failのコンテキストを表現することができます  

- `setParams(params: Params)`  
このメソッドは `Params` を定数で渡すことができます  
本来渡されてくるはずの引数は全て破棄されます  

- `setSettings(ss: Seq[sbt.Def.Setting[_]])`  
定義taskでのみ有効化させるsbt設定の一覧を渡します  
tpas上で用意されているSettingKeyを設定することでtemplateディレクトリの指定などができます  

- `build`  
記述taskをsbt taskとして定義します  
`setParser` または `setParams` が呼び出されていないtaskがbuildできません  
