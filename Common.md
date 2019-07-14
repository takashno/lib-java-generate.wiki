Class、Field、Method等に共通的に必要となる要素をまとめて紹介しています。

- [Import](#Import)
  - [importの自動編成機能](#import%E3%81%AE%E8%87%AA%E5%8B%95%E7%B7%A8%E6%88%90%E6%A9%9F%E8%83%BD)
- [JavaDoc](#JavaDoc)
- [Annotaion](#Annotaion)
- [Args（引数）](#Args%E5%BC%95%E6%95%B0)
- [Return（戻り値）](#Return%E6%88%BB%E3%82%8A%E5%80%A4)


## Import

`Import` を作成するためには、`ImportModel` を構築します。  
`ImportModel` は実際のJavaクラスに付与できる `import` と１対１の関係性になります。
`ImportModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
ImportModel import1 =
    ImportModel.builder()
        // パッケージ
        .packageName("package")
        // クラス名
        .className("ClassName")
        // staticインポートかどうか
        .staticImport(true)
        // オンデマンドインポートかどうか
        .wildcard(true)
        .build()
```

### importの自動編成機能

`ImportModel` では、通常の `import` だけではなく `static import` や `on demand import` に対応をしています。また、`ClassModel` へする必要のある `import` は主に `Logic` で使用するものだけを考えれば良いことに注意してください。 `Methos` の引数や戻り値といったものも実際のJavaプログラミングにおいては `import` の編成に加えなければいけませんが本ライブラリが自動的にそれらを解決します。
自動生成のためのプログラミングにおいて `import` の編成に力をかけることは無駄であるためこのような機能を用意しています。

注意事項として繰り返しになりますが、 `Logic` 内で利用しているクラスに関しては感知できないため自動編成の対象外になります。


----

## JavaDoc

`JavaDoc` を作成するためには、`JavaDocModel` を構築します。  
`JavaDocModel` は実際のJavaクラスの様々な要素に付与できる `JavaDoc` と１対１の関係性になります。
`JavaDocModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下の様々な要素へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
JavaDocModel javaDoc = 
    JavaDocModel.builder()
    .mainContent("メインドキュメント") // JavaDocの本文の１行分の文章
    .annotation(JavaDocAnnotationModel.builder() // JavaDocのアノテーションを作成
        .name("author") // authorを作成
        .content("takashno").build())
    .build();
```

出力した場合は以下のJavaDocになります。

```java
/**
 * メインドキュメント
 *
 * @author takashno
 */
```

JavaDocを付与できる要素は [ClassModelの構成](HowToBuildJava#classmodelの構成) または、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。

----

## Annotaion

`Annotaion` を作成するためには、`AnnotaionModel` を構築します。  
`AnnotaionModel` は実際のJavaクラスの様々な要素に付与できる `Annotaion` と１対１の関係性になります。
`AnnotaionModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下の様々な要素へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
AnnotationModel annotation = 
    AnnotationModel.builder()
    .packageName("example") // アノテーションのパッケージ名
    .className("MyAnnotation") // アノテーションのクラス名
    .attribute(AnnotationAttributeModel.builder() // 属性値を作成
        .stringAttr(true) // 文字列値である場合「true」とする
        .name("value") // 属性名
        .value("値") // 属性値
        .build())
    .build();
```

出力した場合は以下のアノテーションとなります。

```java
import example.MyAnnotation;

// omitted

@MyAnnotation(value = "値")
```

アノテーションのクラスに対する `import` は自動的に付与されます。  
また、`TYPE_USE` にも対応をしています。  
アノテーションを付与できる要素は、 [ClassModelの構成](HowToBuildJava#classmodelの構成) または、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。

----

## Args（引数）

`Args` を作成するためには、`ArgModel` を構築します。  
`ArgModel` は実際のJavaクラスの様々な要素に付与できる `Arg（つまり引数）` と１対１の関係性になります。
`ArgModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下の様々な要素へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
ArgModel arg = 
    ArgModel.builder()
        // 引数の型
        .type(...)
        // 配列であるかどうかのフラグ
        .array(true)
        // 引数名
        .name("arg1")
        .build();
```

引数を設定できる要素は、 [ClassModelの構成](HowToBuildJava#classmodelの構成) または、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。

----

## Return（戻り値）

`Return` を作成するためには、`ReturnModel` を構築します。  
`ReturnModel` は実際のJavaクラスの様々な要素に付与できる `Return（つまり戻り値）` と１対１の関係性になります。
`ReturnModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下の主に `Method` へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
 ReturnModel returnModel = 
    ReturnModel.builder()
        // 戻り値の型
        .type(...)
        .build();
```

`Method` において `Return` は指定しなければ、`void` 扱いとなるため用途に応じて省略が可能です。
戻り値を設定できる要素は、 [ClassModelの構成](HowToBuildJava#classmodelの構成) または、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。

----
