`Field` を作成するためには、`FieldModel` を構築します。  
`FieldModel` は実際のJavaクラス（Interface、Enumも含む）と１対１の関係性になります。    
`FieldModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、
`ClassModel` へ設定することでClassのFieldとして定義することができます。

```java
FieldModel fieldModel = 
    FieldModel.builder()
        // JavaDoc
        .javaDoc(...)
        // アノテーション
        .annotation(...)
        // アクセス修飾子
        .accessModifier(...)
        // フィールド修飾子
        .fieldModifier(...)
        // 型
        .type(...)
        // 配列かどうか
        .array(false)
        // 名前
        .name("filedName")
        // 初期値
        .initializationValue("Value")
        // Getterを自動で作成するかどうか
        .getterAutoCreate(false)
        // Stterを自動で作成するかどうか
        .setterAutoCreate(false)
        // コンストラクタで初期化するかどうか
        .initConstructor(false)
        .build();
```

このようにBuilderを用いることで、シンプルに記述することができます。  
通常のnew演算子でのインスタンス生成や、Getter/Setterでのアクセスもできます。


## Getter/Setterの自動生成機能

本ライブラリはJavaのソースコードを自動生成するためのものです。  
そしてJavaのソースコードをプログラミングするというコンセプトの元作成しています。  
ですが、ボイラープレートコードについてはプログラミングしたくないというのは
スクラッチ開発でも自動生成を行うプログラミングでも同じです。
そのため、いくつかの自動生成の補助機能を提供しています。

`Field` へ `Getter / Setter` を自動生成しておくよう `Boolean` で指定しておくことで、
`Class` の自動生成と同時に `Getter / Setter` も自動生成することができます。
使い方はシンプルで、`FieldModel` の作成時に以下の２つのプロパティに `true` を指定していただくのみです。なお、デフォルト値は `false` となっています。

- getterAutoCreate
- setterAutoCreate

## コンストラクタロジック自動生成との連動設定

本ライブラリでは、コンストラクタのロジック自動生成機能があります。  
その際に `Field` の値を引数で受け取り初期化するというロジックを組む機能を持ちます。  
ロジックの自動生成対象としたい `Field` とそうでない `Field` があるため `FieldModel` の構築時に設定を行うような機能としています。
そのため、`Field` そのものとは関係ありませんが、`FieldModel` にて必要に応じて以下の設定値を設定します。値は `Boolean` で指定し、対象とする場合は `true` そうでない場合は `false` を指定します。
なお、デフォルト値は `false` となっています。

- initConstructor