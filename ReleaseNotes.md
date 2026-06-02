# CQEngine 릴리스 노트 #

## 다음 릴리스 (Unreleased) ###

## 버전 3.6.3 - 2026-06-02 ###
primary-keyed persistence를 사용하는 `ConcurrentIndexedCollection`에서 단일 객체를 더 직접적으로 조회할 수 있도록 `getByPrimaryKey(...)` API를 추가한 릴리스입니다.

  * `ConcurrentIndexedCollection#getByPrimaryKey(Object primaryKey)`를 추가했습니다.
    * 컬렉션 persistence에 설정된 primary key attribute를 사용해 단일 객체를 조회합니다.
    * 해당 primary key의 객체가 없으면 `null`을 반환합니다.
  * `ConcurrentIndexedCollection#getByPrimaryKey(Object primaryKey, QueryOptions queryOptions)`를 추가했습니다.
    * 호출자가 기존 CQEngine `QueryOptions` 흐름을 유지하면서 primary key 조회를 수행할 수 있습니다.
  * primary-keyed persistence 계약에 맞춘 오류 처리를 명확히 했습니다.
    * primary key가 설정되지 않은 persistence에서는 `IllegalStateException`을 던집니다.
    * 동일 primary key로 둘 이상의 객체가 조회되면 `NonUniqueObjectException`을 던져 데이터 불일치를 드러냅니다.
  * 테스트를 추가했습니다.
    * 정상 조회, 미존재 key 조회, `QueryOptions` 전달, primary key 미설정 컬렉션, non-unique 결과를 검증합니다.
  * **호환성 참고**
    * 기존 API 동작을 변경하지 않는 추가 API 릴리스입니다.
    * `getByPrimaryKey(...)`는 primary key가 설정된 persistence에서만 사용할 수 있습니다.

## 버전 3.6.2 - 2026-03-20 ###
primary-keyed persistence의 기본 계약을 다시 정의하고, 그 계약에 맞춰 ordering/materialization/query filtering 경로를 정리한 릴리스입니다. 같은 머신에서 다시 측정한 benchmark 기준으로, `npgall/cqengine` 대비 주요 조회 경로 회귀를 정리했고 일부 경로는 더 빨라졌습니다.

  * primary-keyed persistence의 기본 계약을 재정의했습니다.
    * primary key가 설정된 컬렉션은 이제 primary key를 canonical identity로 사용합니다.
    * collection iteration과 top-level `retrieve(...)`는 명시적 `orderBy(...)`가 없으면 primary-key ascending을 기본 순서로 사용합니다.
    * ordered backing index를 제공하는 primary-keyed persistence에서는 implicit primary ordering이 ordered source를 직접 재사용하므로, filtered query에서도 매 요청마다 materialized sort를 다시 수행하지 않습니다.
    * 명시적 `orderBy(...)`는 계속해서 기본 순서보다 우선합니다.
    * primary key가 없는 컬렉션은 여전히 기본 순서를 보장하지 않습니다.
  * deterministic ordering과 ordered result-set 재사용 범위를 넓혔습니다.
    * explicit/implicit primary-key ordering planner를 정리해 selective query, low-cardinality ordering, exact-match bucket 경로가 불필요한 materialized sort와 bucket sort를 피하도록 조정했습니다.
    * primary-key ordered result-set/value-set을 `HashIndex`, `NavigableIndex`, `CompoundIndex`, exact-key `RadixTreeIndex`/`InvertedRadixTreeIndex`/`ReversedRadixTreeIndex`/`SuffixTreeIndex` 경로에서 재사용합니다.
    * `FallbackIndex`와 mixed simple-`AND` query 경로도 object matching 상수 비용을 줄이도록 정리했습니다.
  * on-heap/off-heap/disk/wrapping persistence와 `TransactionalIndexedCollection`의 write path를 primary key 기준 replacement semantics로 정리했습니다.
    * same-primary update는 primary key 기준 원자적 replacement로 처리됩니다.
    * 동일 primary key를 공유하는 중복 객체는 single canonical object semantics로 정규화됩니다.
  * 기존 persistence를 CQEngine API 기준 읽기 전용으로 노출하는 `ReadOnlyPersistence`를 추가했습니다.
    * `ReadOnlyPersistence.around(...)`는 on-heap/off-heap/disk/wrapping persistence를 그대로 감쌀 수 있습니다.
    * 조회, 인덱스 사용, primary-key ordering semantics는 유지하면서 `add/remove/update/clear`와 `iterator().remove()`를 차단합니다.
  * benchmark와 문서를 정리했습니다.
    * benchmark wiki는 같은 머신에서 다시 측정한 `npgall/cqengine` 비교 수치와 `boozilla/cqengine` 현재 수치를 함께 표시하도록 갱신했습니다.
    * 기존 이미지 차트는 Markdown 표와 Mermaid 차트로 교체했습니다.
    * `BenchmarkRunner`와 `IndexingBenchmarkRunner`는 `--task`, `--warmup`, `--measurement` 인자를 지원해 특정 항목만 빠르게 재측정할 수 있습니다.
  * 같은 머신 benchmark 기준 대표 수치는 다음과 같습니다.
    * `NonOptimalIndexes_ManufacturerToyotaColorBlueDoorsThree`: `753.779us -> 674.800us`
    * `NoIndexes_ModelFocus`: `1800.054us -> 1448.942us`
    * `HashIndex_ModelFocus`: `85.420us -> 83.730us`
    * `CompoundIndex_ManufacturerToyotaColorBlueDoorsThree`: `85.142us -> 83.871us`
  * **Breaking change**
    * primary-keyed persistence의 순회 순서가 불특정 순서라고 가정하던 코드는 primary-key ascending 순서를 기준으로 검토해야 합니다.
    * 하나의 컬렉션에 같은 primary key를 가진 여러 객체를 동시에 저장하던 코드는 single-object semantics로 이관해야 합니다.

## 버전 3.6.1 - 2026-02-25 ###
  * Maven 빌드 체계를 Gradle로 전환했습니다.
    * `build.gradle.kts`, `settings.gradle.kts`, Gradle Wrapper를 도입했습니다.
    * CI/Release 워크플로우를 Gradle 태스크 기반으로 재구성했습니다.
  * 릴리즈 파이프라인을 개선했습니다.
    * `workflow_dispatch` 입력(`version`, `branch`)을 지원합니다.
    * `.github/scripts/bump-version.sh`를 추가해 버전 반영/태그 생성을 자동화했습니다.
  * 호환성/품질을 정비했습니다.
    * Gradle toolchain은 JDK 17을 사용하고, 라이브러리 바이트코드 타겟은 Java 8(`--release 8`)을 유지합니다.
    * ANTLR deprecated API(`ANTLRInputStream`)를 `CharStreams.fromString`으로 교체했습니다.
    * varargs API에 `@SafeVarargs`를 적용했습니다.
  * 퍼블리시 좌표를 아래와 같이 고정했습니다.
    * Group: `io.github.boozilla`
    * Artifact: `cqengine`
  * **호환성 참고**
    * 패키지명(`com.googlecode.cqengine`)은 기존과 동일합니다.
    * 의존성 좌표는 `io.github.boozilla:cqengine`를 사용해야 합니다.
    * 현재 릴리즈 아티팩트는 `cqengine-<version>.jar`, `-sources.jar`, `-javadoc.jar`입니다(`-all.jar` 미제공).

## 버전 3.6.0 - 2021-01-15 ###
  * 결과 정렬 시 성능이 개선되었습니다(잠재적으로 최대 5-6배). 기여해 주신 @voldyman 님께 감사드립니다.
    * 성능 분석은 pull request https://github.com/npgall/cqengine/pull/273 를 참고하세요.
  * **하위 호환성**
    * 성능 개선을 가능하게 하기 위해 이번 릴리스에서 **중복 제거 특성이 약간 변경**되었으므로, 업그레이드 전에 개발자가 이를 인지해야 합니다.
    * CQEngine 문서는 항상 _"기본적으로 CQEngine은 결과의 중복 제거를 수행하지 않지만, 수행하도록 지시할 수 있다"_ 라고 명시해 왔습니다. 이는 지금도 동일합니다.
    * 다만 이전 릴리스에서는 정렬이 요청되면 (성능이 더 낮은) 정렬 알고리즘의 부수 효과로 중복 제거도 함께 수행되었습니다. 따라서 결과를 정렬하고 중복 제거하기를 원했지만, 정렬만 요청하고 중복 제거를 명시적으로 요청하지 않았던 애플리케이션도 많은 경우 결과가 정렬되고 중복 제거된 상태로 보였을 수 있습니다.
    * 이번 릴리스부터는 애플리케이션이 결과 정렬만 요청하고 중복 제거를 명시적으로 요청하지 않으면, 중복된 결과를 볼 가능성이 더 높습니다.
    * 요약하면, 애플리케이션에서 결과 중복 제거가 필요하다면 이를 명시적으로 요청해야 합니다(항상 그렇게 권장해 온 [documentation](DeduplicationStrategies) 참고).
 
## 버전 3.5.0 - 2020-03-29 ###
  * 인덱스에서 메타데이터에 접근하기 위한 고수준 API인 [MetadataEngine API](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/metadata/MetadataEngine.html)를 추가했습니다.
    * `IndexedCollection.getMetadataEngine()`를 통해 접근할 수 있습니다.
    * 지원 항목:
      * 빈도 분포(각 속성 값의 개수)
      * 고유 키(인덱스에서의 고유 속성 값)
      * 범위 내 고유 키(인덱스에서 x와 y 사이의 고유 속성 값)
      * 인덱스에서 속성 값과 연관 객체의 스트림 조회(오름차순/내림차순)
      * 인덱스에서 속성 값 x와 y 사이의 속성 값과 연관 객체의 스트림 조회
      * 고유 키 개수(인덱스에 고유 속성 값이 몇 개인지)
      * 특정 키의 개수(특정 속성 값과 일치하는 객체가 몇 개인지)
  * "[comparative queries](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/query/ComparativeQuery.html)" 지원을 추가했습니다.
    * 이는 컬렉션 내 객체들을 서로 비교해야만 답할 수 있는 쿼리 유형입니다.
    * 포함된 comparative query:
      * `LongestPrefix` - 주어진 질의어에 대해 컬렉션에 저장된 가장 긴 접두사를 찾습니다.
        * 이 기능을 기여해 주신 Glen Lockhart (glockhart) 님께 감사드립니다! (resolves #253)
      * 다음 쿼리들은 **베타**로 간주해야 합니다(다음 릴리스에서 이름 변경 및 기능 보강 예정).
        * `Min` - 속성의 최소값을 가진 객체를 찾습니다.
        * `Max` - 속성의 최대값을 가진 객체를 찾습니다.


## 버전 3.4.0 - 2019-06-07 ###
  * 쿼리 객체 생성자에 null 체크를 추가했습니다(resolves issue #223).
  * 중첩된 단순 쿼리에 대해 standing query index가 고려되지 않던 버그를 수정했습니다(resolves issue #232).
  * `TransactionalIndexedCollection`의 `retrieve()` 메서드에서 예외 처리를 개선하여, 예기치 않은 예외가 발생해도 read lock이 해제되도록 했습니다(resolves issue #235).
  * 인덱스에 `destroy()` 메서드를 추가했고, 컬렉션에서 인덱스를 제거할 때 이 메서드가 호출되도록 했습니다. 이를 통해 디스크/오프힙 기반 인덱스가 제거 시 저장소/메모리를 해제할 수 있습니다.

## 버전 3.3.0 - 2019-05-18 ###
  * 컬렉션에서 인덱스를 제거(drop)할 수 있는 `IndexedCollection.removeIndex()` 메서드를 추가했습니다(resolves issue #208).
  * getter 메서드에서 사람이 읽기 쉬운 이름의 속성을 자동 생성할 수 있도록 `AttributeBytecodeGenerator` 지원을 추가했습니다(resolves issue #181).
  * SQL 쿼리에서 이스케이프된 따옴표 처리 버그를 수정했습니다(resolves issue #207).
  * SQL 쿼리에서 음수를 허용하도록 SQL 문법을 업데이트했습니다(resolves issue #213).
  * `IndexedCollection.getPersistence()` 메서드를 추가했습니다(resolves issue #226).
  * `DiskPersistence`의 `shared_cache` 모드를 업데이트하여 기본적으로 read-write lock을 사용하도록 했습니다. 이로써 SQLite shared cache가 동시 쓰기 작업을 지원하지 못할 때 발생할 수 있는 예외를 방지합니다(properties로 비활성화 가능).

## 버전 3.2.0 - 2019-04-28 ###
  * CQEngine이 이제 Java 11(Java 8, 9, 10, 11)과 호환됩니다.
  * 이 릴리스는 사실상 3.1.0과 동일하며, 차이점은 CQEngine 자체 의존성을 모두 Java 11과 호환되는 버전으로 업그레이드했다는 점입니다.

## 버전 3.1.0 - 2019-04-28 ###
  * CQEngine DiskPersistence의 동시성 지원을 개선했습니다.
    * 이는 pull request 229를 통해 issue 227을 해결합니다.
    * 도움 주신 @jayaramcs, @codingchili 님께 감사드리며, Pull Request를 보내주신 @codingchili 님께 특별히 감사드립니다.
  * CQEngine은 기본적으로 SQLite를 WAL 모드로 동작시키며, 이번 릴리스에서 기본 sync 모드를 FULL에서 NORMAL로 변경했습니다. 자세한 내용: https://www.sqlite.org/wal.html
    * 이전 설정(즉 sync mode FULL)이 필요한 애플리케이션은 properties를 통해 이 설정을 재정의할 수 있습니다. 자세한 내용은 DiskPersistence 클래스 문서를 참고하세요.
  * 이번 릴리스에는 DiskPersistence에서 SQLite Shared-Cache Mode를 사용하는 추가(선택) 기능도 포함됩니다. 자세한 내용: https://www.sqlite.org/sharedcache.html
    * Shared-Cache Mode는 DiskPersistence의 처리량(특히 읽기 처리량)을 크게 높이고 지연 시간을 줄일 수 있습니다. 다만 쓰기 동시성 지원이 더 제한적이어서 기본 활성화되어 있지 않습니다. 이점은 애플리케이션 특성에 따라 달라질 수 있습니다.
    * DiskPersistence 사용 시 읽기 처리량과 읽기 지연을 개선하려는 애플리케이션은 해당 설정을 실험해볼 수 있습니다. property 설정으로 활성화할 수 있으며, 자세한 내용은 DiskPersistence 클래스 문서를 참고하세요.
 

## 버전 3.0.0 - 2018-09-15 ###
  * CQEngine은 이제 Java 8, 9, 10과 공식 호환되며, Java 6, 7과는 더 이상 호환되지 않습니다.
  * CQEngine은 이제 Java 8+ 스트림과 더 긴밀히 통합됩니다.
    * `ResultSet`를 `Stream`으로 변환하기 쉬워지도록 새로운 `ResultSet.stream()` 메서드가 추가되었습니다.
    * 더 이상 필요하지 않으므로 `cqengine-stream-support` 라이브러리 의존성이 제거되었습니다.
  * 3.x 릴리스는 CQEngine 자체 의존성 다수를 최신 버전으로 업그레이드하여, 해당 의존성들도 최신 Java 버전과 호환되도록 합니다.
  * **하위 호환성 참고**
    * 안타깝게도 CQEngine의 [Kryo serialization library](https://github.com/EsotericSoftware/kryo) 의존성이 3.x에서 5.x로 업그레이드되면서 일부 사용자에게 **하위 호환되지 않는 변경**이 생길 수 있습니다.
    * Kryo 3.x로 저장된 데이터는 Kryo 5.x에서 읽을 수 없습니다.
      * 즉, 이전 CQEngine/Kryo 버전에서 CQEngine `DiskPersistence`로 디스크에 저장한 CQEngine `IndexedCollection`은 최신 버전에서 읽을 수 없습니다.
      * Kryo 3.x는 최신 Java 버전과 호환되지 않으므로, CQEngine 측에서 이를 우회할 수 있는 방법이 많지 않습니다.
    * **마이그레이션 조언**
      * Kryo 사이트는 [migrate to Kryo 5](https://github.com/EsotericSoftware/kryo/wiki/Migration-to-v5) 방법에 대한 가이드를 제공합니다.
      * 핵심적으로 CQEngine 3.x로 업그레이드하기 전에 `IndexedCollection`의 저장 객체를 다른 포맷(예: JsonBeans)으로 내보낸 뒤, CQEngine 3.x로 업그레이드하고, JsonBeans에서 객체를 다시 IndexedCollection으로 가져올 수 있습니다.
    * `DiskPersistence`를 사용하지 않는 사용자는 이 영향이 없으며, 애플리케이션이 Java 8+에서 실행되는 한 CQEngine 3.x는 CQEngine 2.x의 대체(drop-in replacement)로 사용할 수 있습니다.

## 버전 2.12.4 - 2017-11-24 ###
  * 성능 개선. Or 쿼리에서 한 절이 None일 때 처리 방식을 개선했습니다(제안/조사해주신 stevebarham 님께 감사, fixes #167).
  
### 버전 2.12.3 - 2017-11-20 ###
  * CQEngine을 shaded jar로 실행할 때 `AttributeBytecodeGenerator`가 정상 동작하지 않을 수 있는 문제를 해결하기 위해 maven-shade-plugin 설정을 업데이트했습니다.
  
### 버전 2.12.2 - 2017-10-29 ###
  * POJO의 getter 메서드에서 속성을 자동 생성하는 기능을 추가했습니다. 이전에는 POJO의 필드에서만 속성 자동 생성이 가능했습니다. 이 기능은 `AttributeSourceGenerator`와 `AttributeBytecodeGenerator` 모두에서 지원됩니다.
  
### 버전 2.12.1 - 2017-07-20 ###
  * JDK `ConcurrentHashMap` 성능 병목 [JDK-8160751](https://bugs.openjdk.java.net/browse/JDK-8160751)에 대한 우회책을 추가했습니다. 보고해주신 zenzondon 님께 감사드립니다(issue 154).
  * 이로 인해 on-heap persistence를 사용하고 CQEngine을 Java 8 이하에서 실행하는 경우 `IndexedCollection.update()` 및 `removeAll()` 메서드 성능이 개선될 수 있습니다.
    
### 버전 2.12.0 - 2017-07-18 ###
  * 선택적 [`@PersistenceConfig`](https://github.com/boozilla/cqengine/blob/main/src/main/java/com/googlecode/cqengine/persistence/support/serialization/PersistenceConfig.java) 어노테이션을 통해 persistence를 설정할 수 있는 지원을 추가했습니다.
    * `PersistenceConfig.polymorphic` - 직렬화된 객체와 함께 클래스 이름도 저장하도록 CQEngine을 설정하여, 상속 계층 내 여러 객체 타입이 혼합된 persisted collection을 허용합니다.
    * `PersistenceConfig.serializer` - CQEngine이 사용하는 기본 serializer를 재정의할 수 있습니다.
    * serializer는 이제 CQEngine 내부 구현과 분리되었으며, 위 메커니즘을 통해 일부 고급 사용 사례에 맞게 재정의할 수 있습니다.
  
### 버전 2.11.0 - 2017-06-30 ###
  * 성능 개선. 이 버전은 2.10.0과 하위 호환되지만, 아래 동작 변경 사항에 유의하세요.
  * 디스크/오프힙 인덱스를 업데이트하여, 인덱스 테이블이 이미 존재하는 경우 시작 시 재초기화(컬렉션 내용과 재동기화)를 건너뛰도록 했습니다.
    * 디스크에 지속화된 IndexedCollection의 시작 속도가 개선됩니다.
    * 기존 동작은 시스템 속성 `cqengine.reinit.preexisting.indexes` = `true` 로 되돌릴 수 있습니다.
  * `PojoSerializer.validateObjectIsRoundTripSerializable()` 메서드를 강화하여 POJO에 대한 추가 호환성 테스트를 수행하도록 했습니다.

### 버전 2.10.0 - 2017-06-07 ###
  * 유지보수 릴리스입니다. 이 버전은 2.9.3과 하위 호환되지만, CQEngine shaded jar 사용자에게만 영향을 주는 아래 패키징 이슈는 예외입니다.
  * CQEngine 2.8.0 이후 존재하던 shaded jar 패키징 이슈를 수정했습니다(issue #144).
    * CQEngine 2.8.0~2.9.3의 shaded 버전을 사용한 경우에 한해, CQEngine 2.10.0부터 shaded jar에 포함된 CQEngine 자체 클래스의 패키지명이 `com.googlecode.cqengine.lib.com.googlecode.cqengine`에서 `com.googlecode.cqengine`으로(일반/non-shaded jar와 동일하게) 되돌아갔습니다. 따라서 CQEngine을 사용하는 클래스의 import 구문을 이에 맞게 업데이트해야 합니다. 다른 코드 변경은 필요하지 않습니다.
  * SQLite 의존성을 3.16.1로 업데이트했습니다(issue #123).
  * 디스크/오프힙 persistence에 대한 POJO 호환성 테스트 유틸리티 메서드 `PojoSerializer.validateObjectIsRoundTripSerializable()`를 추가했습니다.

### 버전 2.9.3 - 2017-03-02 ###
  * 유지보수 릴리스.
  * NOT 쿼리를 괄호 안에 포함할 수 있도록 SQL 문법을 업데이트했습니다(제안해주신 jarey 님께 감사, issue #119).
  
### 버전 2.9.2 - 2016-11-30 ###
  * 유지보수 릴리스.
  * UniqueIndex가 쿼리 타입을 일관되게 검사하도록 소폭 변경했습니다(issue #109).
  
### 버전 2.9.1 - 2016-11-29 ###
  * 유지보수 릴리스. 성능 개선.
  * `or()` 쿼리 성능을 개선했습니다. 자식 분기 중 하나 이상에 적절한 인덱스가 없으면 모든 자식 분기에서 인덱스 사용을 완전히 피하도록 하여, 일부 자식 분기에 적절한 인덱스가 없을 때 외부 `or()` 쿼리에 대해 잠재적으로 여러 번 스캔하는 대신 단일 컬렉션 스캔만 수행합니다(제안해주신 Simon McDuff 님께 감사).
  * JOIN에서 사용되는 `existsIn()` 쿼리 성능을 개선하여 외부 컬렉션의 hashCode 계산을 피하도록 했습니다(제안해주신 uujava 님께 감사, issue #102).
  * `UniqueIndex`로 가속 가능한 쿼리의 성능을 개선했습니다(uujava 님의 pull request, issue #105 감사).

### 버전 2.9.0 - 2016-11-02 ###
  * 유지보수 릴리스. 아래의 사소한 API 변경으로 인해 마이너 버전만 증가했습니다.
  * `StreamFactory` 클래스가 `com.googlecode.cqengine.query` 패키지에서 `com.googlecode.cqengine.stream` 패키지로 이동했습니다.
  * 이는 issue #96에서 논의된 OSGi 패키징 문제를 해결합니다.
  
### 버전 2.8.0 - 2016-09-19 ###
  * 이제 CQEngine 속성은 Java 8 람다 표현식과 메서드 레퍼런스로 생성할 수 있습니다.
    * `Attribute<Car, Double> PRICE = attribute(Car::getPrice);`
    * `Attribute<Car, Boolean> IS_CHEAP = attribute(car -> car.getPrice() < 4000);`
      * 자세한 내용은 [LambdaAttributes](LambdaAttributes)를 참고하세요.
  * Java 8 Streams 지원이 개선되었습니다.
      * CQEngine ResultSet을 Java 8 Stream으로 변환하는 `StreamFactory` 클래스가 제공됩니다.
        * 자세한 내용은 [Streams](Streams)를 참고하세요.
      * 참고: 이러한 Java 8 기능에도 불구하고 CQEngine은 여전히 Java 6, 7과 완전히 호환됩니다.
  * SQL 쿼리 방언에 DateMath 쿼리(DateMathParser 사용) 및 SQL boolean 리터럴 지원이 추가되었습니다(issue #88).
  * TransactionalIndexedCollection으로 JOIN할 때 read lock이 해제되지 않던 문제를 수정했습니다(issue #89).

### 버전 2.7.1 - 2016-08-12 ###
  * 유지보수 릴리스.
  * 결과를 정렬해야 하는 경우 `ResultSet.isEmpty()`/`isNotEmpty()` 성능을 개선했습니다(issue #78).
  * `HashIndex`의 메모리 오버헤드를 줄이는 방법으로 `HashIndex.onSemiUniqueAttribute()`를 추가했습니다(issue #67).
  * 특정 쿼리 조합과 `CompoundIndex`를 함께 사용할 때 발생할 수 있는 ClassCastException 가능성을 수정했습니다(issue #85).
  * `IndexedCollection.retainAll()`을 개선하여 non-heap persistence에 대한 연결을 두 개 열지 않고 단일 연결을 재사용하도록 했습니다.
  * 리소스 종료 방식과 더 잘 통합되도록 `IndexedCollection.iterator().remove()`를 개선했습니다.

### 버전 2.7.0 - 2016-07-13 ###
  * CQEngine이 이제 Partial Index를 지원합니다.
    * 다음과 같은 새 인덱스가 제공됩니다.
      * [PartialDiskIndex](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/index/disk/PartialDiskIndex.html)
      * [PartialOffHeapIndex](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/index/offheap/PartialOffHeapIndex.html)
      * [PartialNavigableIndex](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/index/navigable/PartialNavigableIndex.html)
    * Partial Index는 일반 인덱스와 유사하며 동일한 기능을 제공하지만, 인덱스에 저장될 객체를 _filter query_ 와 일치하는 객체로 제한하는 임의의 _filter query_ 로도 구성됩니다.
    * CQEngine은 쿼리에서 참조한 속성에 대한 partial index가 존재하고, *그리고* 쿼리와 일치할 객체 집합이 partial index의 _filter query_ 와 일치할 객체 집합의 논리적 부분집합일 때 partial index를 사용해 쿼리를 가속합니다. 자세한 내용은 [PartialIndex](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/index/support/PartialIndex.html)를 참고하세요.
    * 따라서 partial index는 전체 컬렉션을 인덱싱하는 오버헤드 없이 컬렉션의 "흥미로운 부분집합"에 대한 쿼리를 가속합니다.
    * Partial index는 비-partial index보다 저장 공간 또는 메모리를 덜 사용하며, 쿼리와 무관한 항목이 더 적게 포함되므로 더 나은 쿼리 성능을 제공할 수도 있습니다.
    * Partial index는 [index-accelerated ordering](OrderingStrategies)과 함께 사용할 때 특히 유용합니다. 주어진 filter query와 일치하는 결과를 주어진 속성 기준으로 미리 정렬된 순서로 저장할 수 있으므로, 런타임에 해당 쿼리 결과를 해당 속성으로 정렬해 요청할 때 post-filtering/post-sorting 없이 partial index가 빠르게 응답할 수 있습니다.
  * 새로운 persistence 유형: WrappingPersistence
    * WrappingPersistence는 객체 복사 없이 임의의 Java collection을 CQEngine IndexedCollection으로 감쌀 수 있습니다.
    * 기존 컬렉션에서 쿼리를 실행하거나 인덱스를 구축하는 편리한 방법이 될 수 있습니다.
    * 다만 동시성 지원 및 기반 컬렉션의 성능과 관련된 몇 가지 주의사항이 있으므로 자세한 내용은 [WrappingPersistence](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/persistence/wrapping/WrappingPersistence.html)를 참고하세요.
  * `IndexedCollection<Map>`에 대한 새로운 지원(POJO 대신 동적 Map을 사용하는 IndexedCollection)
    * [QueryFactory.mapAttribute()](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/query/QueryFactory.html#mapAttribute-K-java.lang.Class-)는 이러한 map의 엔트리 값을 읽는 속성을 동적으로 생성할 수 있습니다.
    * [QueryFactory.mapEntity()](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/query/QueryFactory.html#mapEntity-java.util.Map-)와 [QueryFactory.primaryKeyedMapEntity()](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/query/QueryFactory.html#primaryKeyedMapEntity-java.util.Map-java.lang.Object-)는 이러한 map을 감싸서 일반 map보다 더 나은 쿼리 성능을 낼 수 있도록 동등성/equality 및 hashCode 계산을 가속하는 최적화된 map으로 변환할 수 있습니다.
    * pull request #68을 통해 기여해 주신 Chris Kimpton 님께 감사드립니다.
  * CQEngine이 이제 OSGi와 호환됩니다.
    * pull request #72를 통해 기여해 주신 Eduardo Fernández León 님께 감사드립니다.
  * `TransactionalIndexedCollection`의 MVCC 알고리즘을 개선하여 write path의 race condition을 방지했습니다(issue #69).
  * 인덱스가 구현하는 내부 인터페이스를 약간 업데이트하여 [ObjectSet](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/persistence/support/ObjectSet.html) 추상화를 도입했습니다. 이를 통해 인덱싱 작업 중 인덱스가 사용하는 iterator 및 리소스를, 인덱싱 완료 후 일괄 해제하는 대신 더 이른 시점에 해제할 수 있습니다.

### 버전 2.6.0 - 2016-05-17 ###
  * 유지보수 릴리스.
  * 이 버전은 2.5.0과 크게 다르지 않으며, 아래의 사소한 API 변경으로 인해 마이너 버전만 증가했습니다.
    * issue #53을 수정했습니다. 이는 단일 자식 쿼리만으로 `and()` 및 `or()` 쿼리를 프로그램적으로 생성할 수 있게 했던 QueryFactory의 일부 메서드 제거를 포함합니다.
      * `and()` 및 `or()` 쿼리는 최소 두 개의 자식 쿼리로만 생성할 수 있습니다. 이전에는 이 메서드들에 단일 자식을 전달하면 런타임에 IllegalStateException이 발생했습니다. 이번 변경은 이를 컴파일 타임에 방지합니다.
    * 드문 경우지만, 애플리케이션이 여전히 자식 쿼리 Collection에서 `and()` 및 `or()` 쿼리를 생성하려 할 수 있습니다.
      * 자식 쿼리 Collection에서 이러한 쿼리를 생성할 수 있게 했던 메서드도 제거되었습니다. 해당 Collection이 비어 있거나 자식 쿼리 하나만 포함할 수 있어, 마찬가지로 IllegalStateException을 유발할 수 있었기 때문입니다.
      * 다만 여전히 이 방식이 필요한 애플리케이션은 QueryFactory 대신 And/Or 쿼리 객체의 생성자를 직접 사용할 수 있습니다.
  * 이 릴리스의 기타 변경 사항:
    * issue #57 수정: 이제 CQNParser가 음수를 지원합니다.
    * issue #49 수정: 다음 인덱스들이 사용하는 NodeFactory를 이제 설정할 수 있어 **메모리 사용량 튜닝**에 유용합니다: `RadixTreeIndex`, `InvertedRadixTreeIndex`, `ReversedRadixTreeIndex`, `SuffixTreeIndex`.
    * Pull Request #61 병합
      * 이에 따라 대량 import 진행 중에는 디스크 동기 쓰기와 journaling을 일시 중단하여, DiskIndex로의 **대량 import 지연 시간 감소** 또는 디스크 지속화된 대규모 IndexedCollection 초기 적재 지연 시간 감소를 지원합니다. 자세한 내용은 `SQLiteIndexFlags.BULK_IMPORT_SUSPEND_SYNC_AND_JOURNALING`를 참고하세요.

### 버전 2.5.0 - 2016-05-06 ###
  * IO 배치 처리를 통해 디스크/오프힙 인덱스의 쓰기 성능이 크게 향상되었습니다.
    * 이전에는 객체가 컬렉션에 추가될 때, 각 디스크 인덱스에 대해 인덱스별로 별도 IO 작업이 수행되었습니다.
    * 이제 동일한 persistence 유형을 공유하는 모든 인덱스 업데이트를 포함해, 단일 디스크 왕복(round trip)으로 모든 작업을 배치 처리합니다.
  * DiskIndex의 동시성이 개선되었습니다.
    * 이전의 DiskIndex는 on-heap 인덱스와 달리 읽기/쓰기 완전 동시성을 지원하지 않았습니다. 동시 읽기는 가능했지만 쓰기는 블로킹되었습니다.
    * 이제 DiskIndex는 읽기/쓰기 완전 동시성을 지원하며, 읽기는 MVCC를 사용한 lock-free 방식입니다.
  * OffHeapIndex의 잠금 지원이 개선되었습니다.
    * OffHeapIndex는 아직 완전 동시성을 지원하지 않습니다. 동시 읽기는 가능하지만 쓰기는 읽기를 블로킹합니다.
      * 이는 OffHeapIndex가 의존하는 SQLite의 한계입니다.
    * 그럼에도 OffHeapIndex의 잠금 지원은 개선되었습니다. 이전에는 이 인덱스 사용 중 쓰기 스레드가 예외를 받았지만, 이제는 쓰기가 투명하게 읽기 완료를 기다립니다.
  * CompositePersistence 및 플러그형 persistence 구현
    * CQEngine은 이제 임의의 [Persistence](https://github.com/boozilla/cqengine/blob/main/src/main/java/com/googlecode/cqengine/persistence/Persistence.java) 구현을 사용하는 커스텀 인덱스를 매끄럽게 플러그인할 수 있습니다.
    * 서로 다른 persistence 유형은 [CompositePersistence](https://github.com/boozilla/cqengine/blob/main/src/main/java/com/googlecode/cqengine/persistence/composite/CompositePersistence.java) 클래스로 조합할 수 있습니다.
    * [ObjectStore](https://github.com/boozilla/cqengine/blob/main/src/main/java/com/googlecode/cqengine/persistence/support/ObjectStore.java)라는 새로운 추상화를 통해, 컬렉션 자체를 분산 캐시나 외부 데이터베이스 위에 지속화하면서도 기존 인덱스와 통합할 수 있습니다.
  * 오프힙/디스크 persistence의 쿼리 성능 개선
    * 이전에는 CQEngine이 항상 인덱스를 사용해 가장 작은 후보 객체 집합을 찾고, 그다음 즉시 필터링(on-the-fly filtering)으로 최종 일치 객체 집합으로 축소했습니다.
      * 이는 회고적으로 "default merge strategy"로 알려져 있습니다.
    * 필터링 대상 객체가 이미 on-heap에 있을 때는 잘 동작했지만, 컬렉션 객체 자체가 오프힙/디스크에 있으면 필터링을 위해 후보 객체를 역직렬화해야 해서 비용이 컸습니다.
    * 이제 CQEngine은 여러 인덱스 간 on-the-fly 조인을 수행해 후보 객체를 역직렬화하지 않고도 쿼리에 응답할 수 있습니다.
      * 실제로 쿼리와 일치하는 최종 객체 집합만 역직렬화되며, 애플리케이션이 요청할 때 지연(lazy) 방식으로 수행됩니다.
      * 이 전략은 query option `EngineFlags.PREFER_INDEX_MERGE_STRATEGY`를 지정해 요청할 수 있습니다.
      * 이 전략을 사용하려면 쿼리에서 참조한 모든 속성에 대한 인덱스가 있어야 합니다. 필요한 인덱스가 없으면 기본 merge strategy가 사용됩니다.
  * in() 쿼리 성능 개선
    * 이전에는 in() 쿼리가 여러 equal() 쿼리를 or() 쿼리로 감싼 형태로 변환되었습니다.
    * 그 결과 in() 쿼리에 제공된 모든 값을 평가하기 위해 많은 인덱스 조회 또는 필터링 단계가 필요할 수 있었습니다.
    * 이제 모든 인덱스가 in() 쿼리를 직접 지원하므로 더 적은 왕복(round trip)으로 평가할 수 있습니다.
  * **하위 호환성**
    * 정렬은 요청했지만 중복 제거를 요청하지 않은 경우 `ResultSet.size()`의 중복 제거 특성이 변경되었습니다.
      * 이전에는 쿼리가 결과 정렬만 요청하고 중복 제거를 함께 요청하지 않아도, ResultSet.iterator()는 정렬+중복 제거된 결과를 반환했고 ResultSet.size()도 그 중복 제거 결과를 반영해 크기를 계산했습니다.
      * 이제 쿼리가 결과 정렬만 요청하고 중복 제거를 함께 요청하지 않으면, ResultSet.iterator()는 이전처럼 정렬+중복 제거된 결과를 반환하지만 ResultSet.size()는 중복 제거 결과를 크기 계산에 반영하지 않으며, 반환 크기에 중복 객체가 포함될 수 있습니다.
      * 이 변경은 애플리케이션이 정렬은 원하지만 중복 제거 자체에는 관심이 없거나, 어차피 쿼리에서 중복이 발생하지 않는 경우 size() 계산을 더 빠르게 만듭니다.
      * 이전 동작은 정렬과 중복 제거를 모두 요청하면 복원할 수 있습니다.
      * 일반적으로 중복 제거가 필요한 애플리케이션은 이를 명시적으로 요청해야 하며, 정렬 결과가 때때로 중복 제거 효과를 주는 사실에 의존해서는 안 됩니다.

### 버전 2.1.3 - 2016-03-24 ###
  * 유지보수 릴리스.
  * 인덱스 가속 정렬 전략을 추가로 개선했습니다.
  * ResultSet이 java.io.Closeable을 구현하여 Java 7 try-with-resources에서 사용할 수 있습니다 - closes issue #52.
  * Maven Central에 배포했습니다.
 
### 버전 2.1.2 - 2016-03-23 ###
  * 유지보수 릴리스.
  * devinrsmith의 pull request #54를 병합해, MaterializingResultSet.hasNext()를 next() 없이 반복 호출하면 iterator가 진행돼 버리던 문제를 수정했습니다.
  * 인덱스 가속 정렬이 활성화된 경우의 경계 사례를 수정했습니다. 정렬에 사용된 기본 속성이 다중값 속성이고 일부 객체가 해당 속성 값을 가지지 않으면, 해당 속성 값이 없는 객체가 쿼리에 완전히 일치하지 않는데도 주요 결과 뒤에 반환될 수 있었습니다.
  * Maven Central에 배포했습니다.

### 버전 2.1.1 - 2016-01-27 ###
  * 유지보수 릴리스.
  * in() 쿼리 처리 개선을 포함한 gzsombor와 kminder의 pull request를 병합했습니다 - 감사드립니다!
  * Maven Central에 배포했습니다.

### 버전 2.1.0 - 2015-08-24 ###
  * 컬렉션에서 SQL 쿼리를 실행하는 기능.
  * 컬렉션에서 CQN(CQEngine Native) 문자열 기반 쿼리를 실행하는 기능(프로그래밍 방식 쿼리와 동일한 문법을 문자열로 사용).
  * 복합 쿼리 성능이 크게 개선되었습니다.
  * Off-heap 및 Disk persistence에 대한 대량 import 지원.
  * 일부 객체가 속성 값을 가지지 않을 수 있는 경우 속성별 객체 정렬을 더 세밀하게 제어: orderBy(missingFirst(attribute)) 및 orderBy(missingLast(attribute)).
  * 거의 모든 인덱스(On-heap, Off-heap, Disk)가 이제 standing query를 가속할 수 있으며, on-heap 전용이던 StandingQueryIndex는 deprecated 되었습니다.
  * 인덱스가 노출하는 통계 API는 이제 인덱스 내 값 분포에 대한 추가 통계를 제공하고, 애플리케이션이 인덱스를 직접 순회할 수 있게 합니다(고급 사용 사례).
  * 시계열 쿼리에 유용한 "index" 정렬 전략의 성능을 개선했습니다.
  * Maven central에 배포했습니다.
  * 이 릴리스의 자세한 정보와 사용 예제는 [this post](http://groups.google.com/d/msg/cqengine-discuss/Pvs0reAYC9U/DsyoCkwBBAAJ)를 참고하세요.

### 버전 2.0.3 - 2015-05-16 ###
  * `DiskIndex`와 `OffHeapIndex`에서 사용하는 Xerial SQLite 드라이버를 3.8.10.1로 업데이트하여 웹앱 hot redeploy 지원을 개선했습니다.
  * Maven central에 배포했습니다.

### 버전 2.0.2 - 2015-04-28 ###
  * 문자열 `startsWith` 쿼리 처리 시 `DiskIndex`와 `OffHeapIndex` 성능을 개선했습니다.
  * Maven central에 배포했습니다.

### 버전 2.0.1 - 2015-04-20 ###
  * 쿼리의 값 범위가 컬렉션에 없을 때, 인덱스 정렬 전략 사용 시 발생하던 예외를 수정했습니다.
  * 중복 인덱스가 추가되는 것을 방지하는 검증을 추가했습니다.
  * Maven central에 배포했습니다.

### 버전 2.0.0 - 2015-04-07 ###
  * 새로운 `TransactionalIndexedCollection`이 Multi-Version Concurrency Control(MVCC)을 사용한 read-committed 트랜잭션 격리를 지원합니다.
  * 인덱스를 활용할 수 있는 새로운 정렬 알고리즘(참고: `orderingStrategy(INDEX)`).
  * 속성을 바이트코드로 자동 생성하는 새로운 지원(참고: `AttributeBytecodeGenerator`).
  * `IndexedCollection`을 이제 off-heap 메모리에 둘 수 있고, 디스크에 지속화할 수 있습니다(참고: `OffHeapPersistence`, `DiskPersistence`).
  * 새 인덱스를 off-heap 메모리에 두거나 디스크에 지속화할 수 있습니다(참고: `OffHeapIndex`, `DiskIndex`).
  * 1억 개 객체를 가진 IndexedCollection으로 테스트했습니다.
  * **CQEngine 2.0에는 1.3.2 이후 일부 API 변경이 포함되어 있습니다 - 자세한 내용은 사이트의 업데이트된 예제를 참고하세요**
  * Maven central에 배포했습니다.

### 버전 1.3.2 - 2015-01-14 ###
  * 범위 값이 배타(exclusive)이고 quantizer가 설정된 범위 쿼리에서 `NavigableIndex` 처리 버그를 수정했습니다.
  * Maven central에 배포했습니다.

### 버전 1.3.1 - 2014-11-25 ###
  * 새로운 쿼리 타입 `all()`, `none()`, `regexMatches()`를 추가했습니다.
  * Maven central에 배포했습니다.

### 버전 1.2.7 - 2014-04-07 ###
  * 유지보수 릴리스
  * 음수 hashcode 처리에서 `ObjectLockingIndexedCollection.StripedLock` 버그를 수정했습니다([issue 35](https://code.google.com/p/cqengine/issues/detail?id=35)).
  * Maven central에 배포했습니다.

### 버전 1.2.6 - 2014-01-07 ###
  * 유지보수 릴리스
  * 중복 제거 MATERIALIZE 전략 버그를 수정했습니다([issue 32](https://code.google.com/p/cqengine/issues/detail?id=32)).
  * Maven central에 배포했습니다.

### 버전 1.2.4 - 2013-11-22 ###
  * 유지보수 릴리스
  * _"FilteringIterator.hasNext advances iterator every time it is called"_ 문제를 수정했습니다. 패치를 제공한 Gabe Hicks 님께 감사드립니다([issue 23](https://code.google.com/p/cqengine/issues/detail?id=23)).
  * `Query.hashCode()`의 성능 병목을 수정했습니다. 기여해주신 Atul Vasu 님께 감사드립니다([issue 25](https://code.google.com/p/cqengine/issues/detail?id=25)).
  * _"Set remove() and removeAll() doesn't follow substitutability principle"_ 문제를 수정했습니다. 패치를 제공한 Atul Vasu 님께 감사드립니다([issue 27](https://code.google.com/p/cqengine/issues/detail?id=27)).
  * Maven central에 배포했습니다.

### 버전 1.2.2 - 2013-09-22 ###
  * `AttributesGenerator`를 추가해, 이제 속성을 수동으로 작성할 필요가 없습니다([issue 22](https://code.google.com/p/cqengine/issues/detail?id=22)).
  * 위키 페이지 AttributesGenerator를 참고하세요.
  * Maven central에 배포했습니다.

### 버전 1.2.1 - 2013-09-10 ###
  * Query 객체의 toString 표현을 개선하여, query toString이 이제 사람이 읽기 쉬워졌습니다([issue 19](https://code.google.com/p/cqengine/issues/detail?id=19)).
  * `SelfAttribute`의 버그를 수정했습니다([issue 21](https://code.google.com/p/cqengine/issues/detail?id=21)).
  * Maven central에 배포했습니다.

### 버전 1.2.0 - 2013-08-20 ###
  * 속성별로 오름차순/내림차순 정렬을 지원하도록 추가했습니다. 패치를 제공한 Roberto Socrates 님께 감사드립니다([issue 16](https://code.google.com/p/cqengine/issues/detail?id=16)).
  * 사용 예: `cars.retrieve(query, queryOptions(orderBy(ascending(Car.DOORS), descending(Car.PRICE))))`
  * 이 릴리스에는 CQEngine 1.1.x 대비 소규모 **API 변경**이 포함되어 있어 drop-in replacement가 아닙니다.
  * `cars.retrieve(query, queryOptions(orderByDescending(Car.PRICE, Car.DOORS)))`와 같이 기존 API를 사용해 결과를 정렬하던 코드는 위 방식으로 변경해야 합니다.
  * Maven central에 배포했습니다.

### 버전 1.1.1 - 2013-08-18 ###
  * 상속 필드와 더 잘 동작하도록 `ReflectiveAttribute`에 대한 추가 작업을 수행했습니다([issue 18](https://code.google.com/p/cqengine/issues/detail?id=18)).
  * Maven central에 배포했습니다.

### 버전 1.1.0 - 2013-08-16 ###
  * 메모리 사용량과 지연 시간을 낮추기 위해 `RadixTreeIndex`, `ReversedRadixTreeIndex`, `InvertedRadixTreeIndex`, `SuffixTreeIndex`가 [concurrent-trees library 2.1](http://code.google.com/p/concurrent-trees/wiki/ReleaseNotes)을 사용하도록 업데이트했습니다([issue 14](https://code.google.com/p/cqengine/issues/detail?id=14)).
  * 동일 객체에 대한 add/remove에서 스레드 간 경쟁이 발생할 수 있는 애플리케이션을 위해 write path에서 객체 단위 잠금을 제공하는 `CQEngine.newObjectLockingInstance(int concurrencyLevel)`를 추가했습니다([issue 9](https://code.google.com/p/cqengine/issues/detail?id=9)).
  * Not.java의 hashCode 구현 버그를 수정해, 쿼리가 hash map에 저장될 때 충돌을 줄일 수 있게 했습니다([issue 13](https://code.google.com/p/cqengine/issues/detail?id=13)).
  * reflection을 우회하기 위해 생성자로 제네릭 타입을 수동 지정할 수 있도록 `SimpleAttribute` 지원을 추가했습니다([issue 17](https://code.google.com/p/cqengine/issues/detail?id=17)).
  * private field에 접근할 수 있도록 `ReflectiveAttribute` 버그를 수정했습니다([issue 18](https://code.google.com/p/cqengine/issues/detail?id=18)).
  * Maven central에 배포했습니다.

### 버전 1.0.3 - 2012-12-07 ###
  * 새로운 인덱스 타입 `UniqueIndex`를 추가했습니다. Kinz Liu 님께 감사드립니다([issue 8](https://code.google.com/p/cqengine/issues/detail?id=8)). 이 인덱스는 기본 키 유형 속성과 함께 사용해 메모리 사용량을 줄이고 더 빠른 쿼리 성능을 낼 수 있습니다.
  * `ReflectiveAttribute`를 추가했습니다. 이는 reflection 기반 속성으로, 일부 경우 편의성/유연성/동적 쿼리 단순화를 위해 성능을 트레이드오프할 수 있습니다([issue 6](https://code.google.com/p/cqengine/issues/detail?id=6)).
  * 인덱싱 오버헤드 벤치마크를 추가했습니다([issue 7](https://code.google.com/p/cqengine/issues/detail?id=7)).
  * Maven central에 배포했습니다.

### 버전 1.0.2 - 2012-11-22 ###
  * Has 쿼리 지원을 추가했습니다 - `has(Car.DESCRIPTION)` 및 `not(has(Car.DESCRIPTION))` - 각각 SQL `IS NOT NULL` 및 `IS NULL`과 동일합니다. `SimpleNullableAttribute`와 함께 사용하세요. 이 쿼리들은 `StandingQueryIndex`로 가속할 수 있습니다.
  * 인덱스 추가 이후 추가/제거된 객체에 대한 복합 인덱스 업데이트 버그를 수정했습니다.
  * Maven central에 배포했습니다.

### 버전 1.0.1 - 2012-11-17 ###
  * `HashIndex`, `NavigableIndex`, `CompoundIndex` 내부에서 사용하는 map/set 생성 방식을 팩토리로 커스터마이징할 수 있는 지원을 추가했습니다(concurrency level, load factor 등)([issue 5](https://code.google.com/p/cqengine/issues/detail?id=5)).
  * Maven central에 배포했습니다.

### 버전 1.0.0 - 2012-10-29 ###
  * `SimpleNullableAttribute`, `MultiValueNullableAttribute`를 통해 null 값을 반환하는 속성 지원을 추가했습니다([issue 2](https://code.google.com/p/cqengine/issues/detail?id=2)).
  * `ResultSet.uniqueResult()` 버그를 수정했습니다([issue 4](https://code.google.com/p/cqengine/issues/detail?id=4)).
  * API는 0.9.1과 동일하며, 코드 변경은 필요 없습니다.
  * Maven central에 배포했습니다.


### 버전 0.9.1 - 2012-07-18 ###
  * Maven central에 배포했습니다.


### 버전 0.9.0 - 2012-07-14 ###
  * 소스를 공개 업로드했습니다.
