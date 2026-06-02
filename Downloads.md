## Gradle 프로젝트용 다운로드 ##

CQEngine은 Maven Central에서 배포되며, Gradle에서는 다음과 같이 추가할 수 있습니다.

```kotlin
dependencies {
    implementation("io.github.boozilla:cqengine:3.6.3")
}
```

최신 버전은 [ReleaseNotes](ReleaseNotes)에서 확인하세요.

## Maven 프로젝트용 다운로드 ##

Maven에서는 다음과 같이 추가할 수 있습니다.

```xml
<dependency>
    <groupId>io.github.boozilla</groupId>
    <artifactId>cqengine</artifactId>
    <version>3.6.3</version>
</dependency>
```

## Non-Maven 프로젝트용 다운로드 ##

빌드 도구를 사용하지 않는 경우 Maven Central에서 아래 아티팩트를 내려받아 classpath에 추가하세요.

- `cqengine-<version>.jar`
- `cqengine-<version>-sources.jar`
- `cqengine-<version>-javadoc.jar`

현재 릴리즈에서는 shaded `-all.jar`를 제공하지 않습니다.
아티팩트 페이지: [Maven Central - io.github.boozilla:cqengine](https://central.sonatype.com/artifact/io.github.boozilla/cqengine)
