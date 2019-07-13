Fieldを作成するためには、`FieldModel` を構築します。  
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

FieldへGetter/Setterを自動生成しておくようBooleanで指定しておくことで、
Classの自動生成と同時にGetter/Setterも自動生成することができます。
使い方はシンプルで、`FieldModel` の作成時に以下の２つのプロパティに `true` を指定していただくのみです。なお、デフォルト値は `false` となっています。

- getterAutoCreate
- setterAutoCreate

## コンストラクタで初期化する対象とする機能