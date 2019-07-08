# lib-java-generate
[![Build Status](https://travis-ci.org/takashno/lib-java-generate.svg?branch=master)](https://travis-ci.org/takashno/lib-java-generate)
[ ![Download](https://api.bintray.com/packages/takashno/takashno_maven_repo/lib-java-generate/images/download.svg?version=0.0.2) ](https://bintray.com/takashno/takashno_maven_repo/lib-java-generate/0.0.2/link)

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

## 少し便利機能

- メソッドの戻り値、引数等で指定しているクラスについて自動でimportに追加します。
- 最終的にコードフォーマッターをかけています。
- 固有のテンプレートを適用し、任意のモデルクラスを[mustache](https://mustache.github.io/) テンプレートで扱えます。
- ロジック生成についても固有のテンプレートを適用し、任意のモデルクラスを[mustache](https://mustache.github.io/) テンプレートで扱えます。
- Getter/Setterの自動生成
- フィールドを扱うコンストラクタのロジックを自動生成