## 概要
これは、Javaの自動生成を行うための補助ライブラリです.  
良く見かける出力したいJavaクラスの雛形ファイルのテンプレートを何かしらのテンプレートエンジンを用いて用意し
そのテンプレートに合致したJavaBeans（Modelクラス）をバインドして生成するようなものではありません.

このライブラリが取る方式が良いかは別として、
上記のような思想ではなく
Javaの言語仕様に沿った [mustache](https://mustache.github.io/) テンプレートを用意し、それに対するJavaBeans（Modelクラス）を用意しています。

## サポートしているJavaバージョン
- Java8

## サポートしている言語仕様

|要素|Class|Field|Constructor|Method|
|:---|:---:|:---:|:---:|:---:|
|アクセス修飾子|◯|◯|◯|◯|
|修飾子（複数可）|◯|◯||◯|
|[JavaDoc](#JavaDocの作成)|◯|◯|◯|◯|
|アノテーション（複数可）|◯|◯|◯|◯|
|継承|◯||||
|実装（複数可）|◯||||
|ジェネリクス|◯||||
|import|◯||||
|static import|◯||||
|on demand import|◯||||
|初期値||◯||||
|default||||◯|
|引数|||◯|◯|
|戻り値||||◯|
|ロジック生成|||◯|◯|

## Example

例としていくつかのJavaクラスを出力するサンプルを用意しています。

- [Java8のクラス出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8ClassGenerate.java)
- [Java8のBeanクラス出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8BeansClassGenerate.java)
- [Java8のインタフェース出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8InterfaceGenerate.java)
- [Java8の抽象クラス出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8AbstractClassGenerate.java)
- [Java8のEnum出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8EnumGenerate.java)
- [Java8のクラス＋ロジック出力](https://github.com/takashno/lib-java-generate/blob/master/examples/src/main/java/example/Java8ClassLogicGenerate.java)