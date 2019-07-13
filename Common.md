## 共通要素

共通要素では、Class、Field、Method等に共通的に必要となる要素をまとめて紹介しています。

### JavaDoc

JavaDocを作成するためには、`JavaDocModel` を構築します。  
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

JavaDocを付与できる要素は、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。

----

### Annoataion

アノテーションを作成するためには、`AnnotationModel` を構築します。  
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
アノテーションを付与できる要素は、[サポートしている言語仕様](#サポートしている言語仕様) をご確認ください。