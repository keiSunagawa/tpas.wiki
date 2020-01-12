coreテンプレートgeneratorには[mustache](https://mustache.github.io/)を利用しています  
このページでは少しだけmustacheの構文について説明します  

## 変数リスト  
mustacheの変数リストはjson(またはyaml)で表現されます  
tpas上でもそれに準じ、変数リストjsonをtpas taskに渡すことでmustache templateへ適用することができます  
tpasは変数リストjsonへ暗黙的に `ctx` オブジェクトを追加します、ctxオブジェクトについては[[Context|Context]]を参照してください  

## 変数展開  
mustacheの変数展開は `{{ valuName }}` で行います  
また、配列の展開は  
```
{{ #arrayKeyName }}
  {{ arrayKeyNameMember }}
{{ /arrayKeyName }}
```
という記法で行うことができます  
つまり、以下のtemplateにjsonを適用した場合は  
```scala
case class {{ name }}(
{{ #members }}
  {{ valName }}: {{ valType }}
{{ /members }}
)
```

```json
{
  "name": "User",
  "members": [
    { "valName": "id", "valType": "Long" },
    { "valName": "name", "valType": "String" }
  ]
}
```
以下のように展開されます  
```scala
case class User(
  id: Long
  name: String
)
```

## Auto Additional
tpasでは通常のtemplate展開に加え、自動でpackage定義が追加されます, packageはtpasタスクのdst引数より、自動で推測されます  
- dest引数 `dst="tpas_example.user.User"` の場合
```scala
package tpas_example.user

case class User(
  id: Long
  name: String
)
```