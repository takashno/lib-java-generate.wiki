`Constructor` を作成するためには、`ConstructorModel` を構築します。  
`ConstructorModel` は実際のJavaクラスのコンストラクタと１対１の関係性になります。    
`ConstructorModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ConstructorModel` へ設定することでClassのConstructorとして定義することができます。

```java
ConstructorModel constructorModel = 
    ConstructorModel.builder()
        // JavaDoc
        .javaDoc(...)
        // アノテーション
        .annotation(...)
        // アクセス修飾子
        .accessModifier(...)
        // 引数
        .arg(false)
        // Throws
        .throwsType(...)
        // コンストラクタロジックを自動生成するかのフラグ
        .constructorAutoCreate(true)
        // ロジック
        .logic(...)
        .build();
```

このようにBuilderを用いることで、シンプルに記述することができます。  
通常のnew演算子でのインスタンス生成や、Getter/Setterでのアクセスもできます。
コンストラクタ・メソッドが他要素と圧倒的に異なる部分はロジックを持つということです。
本ライブラリはクラスの柄を作成することをメインの目的としていますが、ロジックも自動生成する機構を提供しています。

## コンストラクタロジック自動生成機能

本ライブラリでは、コンストラクタのロジック自動生成機能があります。  
コンストラクタロジックの自動生成を行うためには、 `ConstructorModel` の以下の設定値に対して 実施する場合には `true` を指定します。なお、この設定値のデフォルト値は `false` です。

- constructorAutoCreate



その際に `Field` の値を引数で受け取り初期化するというロジックを組む機能を持ちます。  
ロジックの自動生成対象としたい `Field` とそうでない `Field` があるため `FieldModel` の構築時に設定を行うような機能としています。
そのため、`Field` そのものとは関係ありませんが、`FieldModel` にて必要に応じて以下の設定値を設定します。値は `Boolean` で指定し、対象とする場合は `true` そうでない場合は `false` を指定します。
なお、この設定値のデフォルト値は `false` となっています。

- initConstructor