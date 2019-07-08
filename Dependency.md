# Dependency

ライブラリの公開はJCenterにて行っています。  
リポジトリ設定は適宜行ってください。  
ライブラリが取得できない場合は、お手数ですが以下のMavenリポジトリを参照するようにしてください。
```
maven {
    url  "https://dl.bintray.com/takashno/takashno_maven_repo"
}
```

## Maven

```xml
<dependency>
  <groupId>com.zomu_t</groupId>
  <artifactId>lib-java-generate</artifactId>
  <version>0.0.2</version>
</dependency>
```

## Gradle

```groovy
implementation 'com.zomu_t:lib-java-generate:0.0.2'
```