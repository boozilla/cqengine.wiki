# 정렬 전략 #

결과를 조회할 때의 오버헤드와 결과를 정렬할 때의 오버헤드 사이에는 종종 트레이드오프가 존재합니다.
그래서 CQEngine은 아래에 설명된 대로, 오버헤드를 최소화하기 위한 다양한 전략을 지원합니다.

## primary-keyed persistence의 기본 정렬 계약 ##

컬렉션의 persistence가 primary key로 구성되어 있으면, CQEngine은 그 primary key를 기본 정렬 기준으로도 사용합니다.

* top-level `retrieve(query)`에 명시적 `orderBy(...)`가 없으면 결과는 primary ascending입니다.
* collection iteration 역시 primary ascending입니다.
* ordered backing index를 제공하는 primary-keyed persistence에서는 이 기본 순서를 위해 매 쿼리마다 materialized sort를 다시 수행하지 않고, ordered source를 직접 순회하며 filtering합니다.
* 명시적 `orderBy(...)`는 항상 이 기본 순서보다 우선합니다.
* primary key가 없는 persistence는 기존처럼 기본 순서를 보장하지 않습니다.

이 문서의 나머지 내용은 명시적 정렬 요청(`orderBy(...)`)이 있을 때 CQEngine이 어떤 실행 전략을 사용할지 설명합니다.

## 정렬 전략: _materialize_ ##

기본적으로 CQEngine은 결과 정렬에 _materialize_ 전략을 사용합니다.
핵심적으로 이 전략은 CQEngine이 쿼리와 일치하는 객체를 찾기 위해 가장 적합한 인덱스를 사용한 다음, 결과를 명시적으로 정렬하도록 합니다.

## 정렬 전략: _index_ ##
_index_ 정렬 전략은 결과를 정렬해야 하는 속성의 인덱스를 CQEngine이 검색 구동용으로 사용하도록 합니다. 검색에는 다른 인덱스를 사용하지 않지만, 이후에 결과를 정렬할 필요가 없습니다.

이 전략은 아래 _모범 사례(Best Practices)_ 에서 설명하는 것처럼 [EngineThresholds.INDEX_ORDERING_SELECTIVITY](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/query/option/EngineThresholds.html#INDEX_ORDERING_SELECTIVITY)를 설정해 활성화할 수 있습니다.

특정 속성에서 _index_ 정렬 전략을 지원하기 위해 필요한 인덱스 집합은, 속성 타입에 따라 달라집니다:
  * `SimpleAttribute`(컬렉션의 모든 객체에 대해 정확히 하나의 값을 반환하는 속성 타입)의 경우:
    * 정렬에 사용할 속성에 대한 인덱스가 필요합니다.
      * `SimpleAttribute`는 컬렉션의 모든 객체가 이 타입 속성 값 하나를 정확히 가진다는 것을 보장하므로, 단일 인덱스로 충분합니다.
  * `SimpleNullableAttribute`, `MultiValueAttribute`, `MultiValueNullableAttribute`의 경우:
    * 정렬에 사용할 속성에 대한 인덱스, **그리고**
    * 정렬에 사용할 속성 값이 _없는_ 컬렉션 객체에 대한 인덱스가 필요합니다.
      * 이들 속성 타입은 컬렉션의 모든 객체가 해당 타입 속성 값을 최소 하나 이상 제공한다는 보장이 없으므로, 단일 인덱스로는 충분하지 않습니다.
      * 예를 들어 결과를 `Car.FEATURES` 속성으로 정렬해야 하는데 컬렉션의 모든 차량이 특수 기능을 가진 것은 아니라면, 그런 객체들은 `Car.FEATURES` 인덱스에서 누락됩니다.

다음은 `MultiValueAttribute`에서 _index_ 정렬 전략을 활성화하는 예시입니다(전체 소스는 [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/examples/ordering/IndexOrderingDemo.java)):

```java
public static void main(String[] args) {
    IndexedCollection<Car> cars = new ConcurrentIndexedCollection<Car>();
    cars.addIndex(NavigableIndex.onAttribute(Car.FEATURES));
    cars.addIndex(NavigableIndex.onAttribute(forObjectsMissing(Car.FEATURES)));
    cars.addAll(CarFactory.createCollectionOfCars(100));

    ResultSet<Car> results = cars.retrieve(
            between(Car.CAR_ID, 40, 50),
            queryOptions(
                    orderBy(ascending(missingLast(Car.FEATURES))),
                    applyThresholds(threshold(INDEX_ORDERING_SELECTIVITY, 1.0))
            )
    );
    for (Car car : results) {
        System.out.println(car); // prints cars 40 -> 50, using the index on Car.FEATURES to accelerate ordering
    }
}
```



## 모범 사례 ##

_index_ 정렬 전략은 CQEngine이 결과 정렬 기준이 되는 속성 인덱스(사용 가능할 때)를 사용해 검색을 수행하도록 강제합니다.
* 이 전략은 결과를 시계열(예: 최신순)로 정렬해야 하고, 쿼리와 일치하는 객체가 정렬용 인덱스에 연속적으로 저장되는 경우 유용할 수 있습니다.
  * 따라서 **[Partial Indexes](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/index/support/PartialIndex.html)는 인덱스 가속 정렬에서 매우 유용할 수 있습니다**. _어떤 쿼리와 일치하는 객체만 저장하도록 구성할 수 있기 때문_ 입니다.
* 또한 쿼리가 컬렉션의 큰 비율과 일치할 때도 이 전략이 타당합니다. 이후에 컬렉션의 큰 비율을 정렬할 필요를 줄여주기 때문입니다.

_materialize_ 정렬 전략은 CQEngine이 다른 인덱스를 사용해 쿼리와 일치하는 객체를 찾고, 그 결과를 이후에 정렬하도록 합니다.
* 이 전략은 일반적인 쿼리에 유용합니다. 최종적으로 반환할 객체들이 특정 정렬용 인덱스에 반드시 연속 저장되어 있지는 않기 때문입니다.
* 정렬 대상 결과 수가 적고, 다른 인덱스가 정렬용 인덱스보다 후보 객체 집합을 더 효과적으로 좁힐 수 있을 때도, 결과를 조회한 뒤 정렬하는 방식이 타당합니다.

애플리케이션은 쿼리 옵션으로 임계값을 설정해 index 정렬 전략을 활성화할 수 있습니다: `applyThresholds(threshold(INDEX_ORDERING_SELECTIVITY, 1.0))`

**선택도 임계값:**
* 임계값 1.0은 필요한 인덱스가 있을 때 CQEngine이 항상 index 정렬 전략을 사용하도록 합니다.
* 임계값 0.0(현재 기본값)은 CQEngine이 _index_ 정렬 전략을 전혀 사용하지 않고, 대신 항상 일반 _materialize_ 전략을 사용하도록 합니다.
* 0.5처럼 0.0과 1.0 사이의 임계값을 설정하면, CQEngine이 쿼리 선택도에 따라 _index_ 전략과 _materialize_ 전략 중 하나를 자동으로 선택합니다.

**선택도란 무엇인가?**
* 쿼리 선택도는 쿼리가 얼마나 "선택적"(또는 "구체적")인지, 즉 컬렉션 중 얼마나 큰 비율과 일치하는지를 나타내는 척도입니다.
* 선택도가 높은 쿼리(1.0에 가까움)는 구체적입니다. 컬렉션의 작은 비율과 일치합니다.
* 선택도가 낮은 쿼리(0.0에 가까움)는 포괄적입니다. 컬렉션의 큰 비율과 일치합니다.

0.0과 1.0 사이 임계값이 지정되면 CQEngine은 쿼리 선택도를 자동으로 계산합니다.
그런 다음 선택도가 주어진 임계값보다 낮으면 _index_ 전략을, 높으면 _materialize_ 전략을 자동으로 사용합니다.

**트레이드오프**

다만 계산 측면의 트레이드오프가 있습니다:
* 쿼리 선택도 계산 자체가 추가 계산 오버헤드를 유발합니다.
* 특정 쿼리 유형에서는, 실행 중(on-the-fly) 최적 전략을 계산하려는 오버헤드를 감수하기보다 특정 전략 사용을 강제하는 편이 더 나은 성능을 낼 때가 있습니다.
