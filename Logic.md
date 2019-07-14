`Logic` を作成するためには、`LogicModel` を構築します。  
`LogicModel` は他のModelと異なり少し複雑な構成をしています。  
構成を以下に示します。

```
LogicModel
 | 
 |-- content // <1>
 |-- details = List<LogicDetailModel> // <2>
 |    |
 |    |-- templatePath // <3>
 |    `-- scopes = List<Object> // <4>
```

1. `Logic` を文字列化した最終的なものを文字列として保持
1. `Logic` を作り出す詳細モデルのリスト。  
ロジックは複雑なロジックが入り混じる可能性があるため、  
複数の詳細なロジックを組み合わせて自動生成できることを目的としてこのような構成としている。
1. `Logic` は `mustache` テンプレートを使い作成する。  
その際に利用するテンプレートファイルのパスを指定する。
1. `Logic` は `mustache` テンプレートを使い作成する。  
その際にテンプレートへのバインドする変数として利用するオブジェクトのリストを指定する。

これらを用いた実装例を以下に示します。

```java
LogicModel logic =
    LogicModel.builder()
        .detail(LogicDetailModel.builder()
            .templatePath("example_logic.mustache")
            .scope(LogicBean.builder()
                    .target("args[0]")
                    .build())
            .build())
        .build();
```

LogicBean.java
```java
@Data
@Builder
public class LogicBean implements Serializable {
    private String target;
}
```

example_logic.mustache
```mustache
log.info("start Hello World Logic.");

System.out.println("Hello World {{target}} !!!");

log.info("end Hello World Logic.");
```

自動生成したロジックは簡易的な例のため言うまでもないが、以下となります。

```java
log.info("start Hello World Logic.");

System.out.println("Hello World args[0] !!!");

log.info("end Hello World Logic.");
```

このようにして、`Logic` を作り出し `Method` に対して設定することができます。  
本ライブラリのメインの目的としては、Javaクラスの大枠を出力することで、  
`Logic` を含めた完全自動生成ではありません。  
しかし、簡易的な `Logic` であれば大枠と一緒に出力したいという思いも少しありました。  
そのため `Logic` を出力する手段を設けています。

利用される人の工夫次第では完全な自動生成が行えると思っていますので、是非ご活用ください。