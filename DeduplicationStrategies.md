# 중복 제거 전략 #

하나의 쿼리 결과로 동일한 객체가 같은 결과 집합에서 두 번 이상 반환될 수 있습니다.

예를 들어 객체가 `or` 유형 쿼리에서 지정된 여러 속성 값에 매칭되면, 매칭된 속성마다 한 번씩 반환되어 동일 객체가 여러 번 나타날 수 있습니다. 교집합(`and` 유형 쿼리)은 중복을 만들지 않습니다.

기본적으로 CQEngine은 결과 중복 제거를 **수행하지 않습니다**. _하지만 쿼리 옵션_을 통해 다양한 전략으로 중복 제거를 수행하도록 _지시할 수 있습니다_.

CQEngine은 다음 중복 제거 전략을 지원합니다.




---


## 중복 허용 전략 ##

기본 전략입니다.

사용 예:
```
    DeduplicationOption deduplication = deduplicate(DeduplicationStrategy.DUPLICATES_ALLOWED);
    ResultSet<Car> results = cars.retrieve(query, queryOptions(deduplication));
```


---


## 논리적 제거 전략 ##

결과를 중간 집합으로 _materialize_ (복사)하지 않고, 집합 이론 규칙으로 중복을 제거합니다.

다음과 같이 이해하면 쉽습니다:

  * ∪ = 일반적인 집합 합집합(중복 제거)
  * ∪ₐ = union all(중복 제거 없는 합집합)
  * – = 집합 차집합

일반적인 합집합 ∪는 ∪ₐ(중복 제거 없는 합집합)와 차집합 –을 조합해 구현할 수 있습니다.

  * A ∪ B ∪ C = (A ∪ₐ (B – A)) ∪ₐ ((C – B) – A)

CQEngine은 다음 알고리즘으로 이를 구현합니다(반복 중 lazy evaluation 사용):

  1. 집합 A의 모든 객체를 반복하며 반환합니다
  1. 집합 B로 이동합니다. B의 각 객체에 대해 A에 포함되는지 확인합니다. 포함되지 않으면 반환하고, 포함되면 건너뜁니다
  1. 집합 C로 이동합니다. C의 각 객체에 대해 A 또는 B에 포함되는지 확인합니다. 포함되지 않으면 반환하고, 포함되면 건너뜁니다

**참고 사항**

  * _주어진 `or` 쿼리에서 매칭 집합들이 **disjoint**(서로소)임을 알고 있다면_, _쿼리 조각 수준에서 logical elimination을 비활성화할 수 있습니다_. 이 경우 `Or` 쿼리 클래스의 [this](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/query/logical/Or.html#Or(java.util.Collection,%20boolean)) 생성자를 사용하세요.

  * _`in` 유형 쿼리_(`or(equal(..), equal(..))`와 동등)에서는 _기본적으로 logical elimination이 비활성화_됩니다. `in` 쿼리에 제공되는 값들은 모두 동일한 속성을 가리키므로, 애플리케이션이 동일 속성에 대한 중복 값을 가진 잘못된 쿼리를 넣지 않도록 처리한다고 가정하기 때문입니다. 단, `MultiValueAttribute`는 이 동작을 복잡하게 만들 수 있습니다. `in` 유형 쿼리에서 logical deduplication 비활성화를 피하려면, 중첩된 `or(equal(..), ...)` 쿼리로 구성하세요.

사용 예:
```
    DeduplicationOption deduplication = deduplicate(DeduplicationStrategy.LOGICAL_ELIMINATION);
    ResultSet<Car> results = cars.retrieve(query, queryOptions(deduplication));
```

**이 전략의 특징**

  * **컬렉션이 동시에 수정되지 않는 한** 중복이 반환되지 않음을 보장합니다
    * 객체가 이미 반환된 뒤 set A에서 동시 제거되면, 해당 객체가 _다시_ 반환될 수 있습니다
  * O(_r_ log(_s_)) 시간 복잡도를 가집니다 (_r_은 쿼리에 매칭된 결과 객체 수, _s_는 합집합할 집합 수; log 사용은 대략적 표현이며, 포함 여부 검사 횟수는 이후 집합들의 객체 수와 전체 집합 수에 따라 달라짐)
  * 반복(iteration)이 약간 느려집니다
  * 유의미한 메모리 오버헤드는 없습니다


---


## Materialize 전략 ##

일반적인 해석과 달리, 이 전략은 모든 객체를 처음부터 materialize하지 않습니다. 대신 쿼리에 매칭되는 객체를 즉시 반환하기 시작하고, 반복 중 지금까지 반환한 객체를 임시 컬렉션에 기록합니다. 쿼리가 동일 객체를 두 번 이상 매칭하면, 이 전략은 임시 컬렉션으로 중복을 감지해 이후 만남에서 투명하게 건너뜁니다.

사용 예:
```
    DeduplicationOption deduplication = deduplicate(DeduplicationStrategy.MATERIALIZE);
    ResultSet<Car> results = cars.retrieve(query, queryOptions(deduplication));
```

**이 전략의 특징**

  * 중복이 절대 반환되지 않음을 보장합니다
  * O(_r_) 시간 복잡도를 가집니다
  * 반복(iteration)이 약간 느려집니다
  * 메모리 오버헤드가 있습니다


---
