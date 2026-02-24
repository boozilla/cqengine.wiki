## Gradle 프로젝트용 다운로드 ##

CQEngine은 Maven Central에서 배포되며, Gradle에서는 다음과 같이 추가할 수 있습니다.

```kotlin
dependencies {
    implementation("io.github.boozilla:cqengine:3.6.1")
}
```

최신 버전은 [ReleaseNotes](ReleaseNotes)에서 확인하세요.

## Maven 프로젝트용 다운로드 ##

Maven에서는 다음과 같이 추가할 수 있습니다.

```xml
<dependency>
    <groupId>io.github.boozilla</groupId>
    <artifactId>cqengine</artifactId>
    <version>3.6.1</version>
</dependency>
```

## Non-Maven 프로젝트용 다운로드 ##

Non-Maven 프로젝트를 위해 [maven-shade-plugin](http://maven.apache.org/plugins/maven-shade-plugin/)으로 빌드된 버전이 제공됩니다.
이 버전에는 CQEngine과 자체 의존성이 하나의 jar 파일(`-all`)로 패키징됩니다.

Maven Central에서 `-all.jar` 파일을 [여기](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22io.github.boozilla%22%20AND%20a%3A%22cqengine%22)에서 확인할 수 있습니다.

## 다운로드 통계 (2014년 12월 기준) ##

![http://chart.googleapis.com/chart?chxl=0:|07/12|08/12|09/12|10/12|11/12|12/12|01/13|02/13|03/13|04/13|05/13|06/13|07/13|08/13|09/13|10/13|11/13|12/13|01/14|02/14|03/14|04/14|05/14|06/14|07/14|08/14|09/14|10/14|11/14|12/14&chxr=0,0,10|1,0,500&chxs=0,676767,11.5,-0.333,t,676767&chxt=x,y&chs=1000x300&cht=lc&chds=0,500&chd=t:4,10,41,20,108,209,123,143,186,168,187,323,161,259,192,339,159,303,399,486,562,402,408,345,245,235,435,293,483,382&chdl=Downloads+-+Maven+Central+per+month&chdlp=b&chls=0.667&chma=2,0,7|17,28&chm=B,C5D4B5BB,0,0,0&chtt=CQEngine+Maven+Central&dummy=foo.png](http://chart.googleapis.com/chart?chxl=0:|07/12|08/12|09/12|10/12|11/12|12/12|01/13|02/13|03/13|04/13|05/13|06/13|07/13|08/13|09/13|10/13|11/13|12/13|01/14|02/14|03/14|04/14|05/14|06/14|07/14|08/14|09/14|10/14|11/14|12/14&chxr=0,0,10|1,0,500&chxs=0,676767,11.5,-0.333,t,676767&chxt=x,y&chs=1000x300&cht=lc&chds=0,500&chd=t:4,10,41,20,108,209,123,143,186,168,187,323,161,259,192,339,159,303,399,486,562,402,408,345,245,235,435,293,483,382&chdl=Downloads+-+Maven+Central+per+month&chdlp=b&chls=0.667&chma=2,0,7|17,28&chm=B,C5D4B5BB,0,0,0&chtt=CQEngine+Maven+Central&dummy=foo.png)

총 8516회 다운로드 (Maven 7610회, non-Maven 906회).
