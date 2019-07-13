Classを作成するためには、`ClassModel` を構築します。  
`ClassModel` は実際のJavaクラス（Interface、Enumも含む）と１対１の関係性になります。    
`ClassModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、配下に様々な設定を行って始めて意味を持ちます。実装例を示します。

```java
ClassModel clazz =
    ClassModel.builder()
        // ヘッダーコメント
        .commentHeader("/* Java8 Class Generate Test. */")
        // パッケージ
        .packageName("example")
        // インポート定義
        .imports(...)
        // アクセス修飾子
        .accessModifier(AccessModifier.PUBLIC)
        // JavaDoc
        .javaDoc(...)
        // アノテーション
        .annotation(...)
        // クラス名
        .className("ClassName")
        // フィールド
        .field(...)
        // コンストラクタ
        .constructor(...)
        // メソッド
        .method(...)
        .build();
```

このようにBuilderを用いることで、シンプルに記述することができます。  
通常のnew演算子でのインスタンス生成や、Getter/Setterでのアクセスもできます。