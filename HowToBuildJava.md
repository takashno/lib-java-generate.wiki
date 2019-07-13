## 自動生成フロー

自動生成の手順は以下の流れで行います。

1. GenerateContextの生成  
GenerateContextとは、本ライブラリの中心的コンテキストであり情報保持クラスです。  
オプションで指定された値や、自動生成対象等を管理しています。  
詳細に関しては、公開している[JavaDoc](https://takashno.github.io/lib-java-generate/)を参照してください。

1. GenerateTargetの生成  
GenerateTargetは自動生成対象のクラス毎の情報保持クラスです。  
利用するJavaクラスのTemplateの指定や、変数、クラスモデルを管理しています。  
内部管理用のパラメータであるため利用時に意識することは、カスタムを行わない限りはありません。

1. ClassModelの生成＆構築  
クラスの内容を保持するクラスです。  
利用時に一番扱うことが多いクラスでもあります。  
このClassModel配下の様々な内容を構築することで、どのようなクラスを出力するかを指定します。

1. 任意のGeneratorによる自動生成の実行  
Version毎にGeneratorが存在するため、自動生成したいGeneratorを選択の上実行します。  
どのようなGeneratorが存在するのかは、[サポートしているJavaのバージョン](https://github.com/takashno/lib-java-generate/wiki#%E3%82%B5%E3%83%9D%E3%83%BC%E3%83%88%E3%81%97%E3%81%A6%E3%81%84%E3%82%8Bjava%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3)は参照してください。






