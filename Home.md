# CQEngine 문서 허브

CQEngine 위키를 빠르게 탐색할 수 있도록, 목적별 진입 경로와 실전 체크리스트를 중심으로 구성한 홈입니다.

> 참고: primary key가 설정된 persistence는 CQEngine에서 객체 identity와 기본 결과 순서를 함께 정의합니다.
> 명시적 `orderBy(...)`가 없으면 top-level `retrieve(...)`와 collection iteration은 primary ascending입니다.
> `ConcurrentIndexedCollection#getByPrimaryKey(...)`로 primary key 기반 단일 객체 조회를 직접 수행할 수 있습니다.
> 기존 persistence를 CQEngine API 기준 읽기 전용으로 노출하려면 `ReadOnlyPersistence.around(...)`로 감쌀 수 있습니다.

## CQEngine가 잘 맞는 상황

- 메모리 기반 컬렉션 조회를 SQL처럼 선언적으로 다루고 싶을 때
- 반복(iteration) 중심 구현의 지연 시간/CPU 비용을 줄이고 싶을 때
- 인덱스 전략, 정렬 전략, 병합 전략을 조합해 조회 경로를 튜닝하고 싶을 때

## 목적별 시작 경로

| 목표 | 먼저 읽기 | 다음 단계 |
|:--|:--|:--|
| 개념 이해 | [반복의 한계](TheLimitsOfIteration) | [벤치마크](Benchmark) |
| 운영 안정성 | [트랜잭션 격리(MVCC)](TransactionIsolation) | [JOIN 수행](Joins) |
| 성능 튜닝 | [정렬 전략](OrderingStrategies) | [병합 전략](MergeStrategies), [중복 제거 전략](DeduplicationStrategies), [인덱스 양자화](IndexQuantization) |
| 데이터 식별/기본 순서 | [정렬 전략](OrderingStrategies) | [트랜잭션 격리(MVCC)](TransactionIsolation) |
| 개발 생산성 | [람다 속성](LambdaAttributes) | [속성 자동 생성](AutoGenerateAttributes), [기타 JVM 언어](OtherJVMLanguages) |

## 첫 30분 추천 루트

1. [반복의 한계](TheLimitsOfIteration)로 문제 정의
2. [벤치마크](Benchmark)로 성능 감각 확인
3. [정렬 전략](OrderingStrategies)과 [병합 전략](MergeStrategies)으로 실행 전략 파악
4. [트랜잭션 격리(MVCC)](TransactionIsolation)로 동시성 모델 점검
5. 필요 시 [JavaDocs](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/index.html)에서 API 세부 확인

## 구현 전 체크리스트

- 쿼리 패턴별로 필요한 인덱스가 준비되어 있는가
- 정렬이 필요한 쿼리와 필터 중심 쿼리를 분리해 전략을 선택했는가
- 중복 허용/중복 제거 정책을 쿼리 옵션에서 명시했는가
- primary-keyed persistence를 쓸 컬렉션인지, 기본 순서를 primary ascending으로 받아들일 수 있는지 확인했는가
- primary key 기반 단일 조회가 필요하면 `ConcurrentIndexedCollection#getByPrimaryKey(...)`를 사용할 수 있는지 확인했는가
- 기존 데이터 소스를 CQEngine API로 수정하면 안 되는 경우 `ReadOnlyPersistence`로 write path를 차단했는가
- 오프힙/디스크 저장 시 역직렬화 비용을 고려해 병합 전략을 선택했는가

## 참고 문서

- [자주 묻는 질문](FrequentlyAskedQuestions)
- [JOIN 수행](Joins)
- [기타 JVM 언어](OtherJVMLanguages)
