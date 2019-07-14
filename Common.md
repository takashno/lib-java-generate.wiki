Class、Field、Method等に共通的に必要となる要素を共通という扱いとしてまとめて紹介しています。

## JavaDoc

`JavaDoc` を作成するためには、`JavaDocModel` を構築します。  
`JavaDocModel` は実際のJavaクラスの様々な要素に付与できる `JavaDoc` と１対１の関係性になります。
`JavaDocModel` は [ClassModelの構成](HowToBuildJava#classmodelの構成) で説明している通り、`ClassModel` 配下の様々な要素へ設定することで自動生成することが可能です。 
実装例を示します。  

```java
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