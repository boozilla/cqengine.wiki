# CQEngine 병합 전략 #

병합 전략은 여러 분기를 가진 쿼리를 평가할 때 CQEngine이 사용하는 알고리즘입니다.

## 병합 전략: _default_ ##

기본적으로 CQEngine의 쿼리 평가 알고리즘은 인덱스를 사용해 _가장 작은 후보 집합(candidate set)_ 의 객체를 찾고,
그 다음 즉시(on-the-fly) 필터링을 사용해 후보 집합을 쿼리와 일치하는 최종 객체 집합으로 줄이는 방식입니다.

필터링을 수행하기 위해 이 전략은 쿼리에서 참조된 속성(attribute)에게,
각 후보 객체에서 해당 속성 값을 반환하도록 요청합니다.

**일반적으로 이 방식은 속성이 값을 읽어오는 객체가 이미 Java 힙 메모리에 있을 때 가장 좋은 성능을 제공합니다.
보통 IndexedCollection이 온힙(on-heap)에 있을 때가 이에 해당합니다.**

하지만 이 전략은 속성이 값을 읽어와야 하는 객체가 오프힙(off-heap)이나 디스크에 있을 경우 비용이 커질 수 있습니다.
보통 값을 읽기 위해 후보 객체를 역직렬화해야 하기 때문입니다.

## 병합 전략: _index_ ##

"index" 병합 전략은 인덱스를 사용해 _가장 작은 후보 집합_ 을 찾는 점은 같지만,
후보 객체에서 값을 반환하도록 속성에 요청하는 대신, 인덱스 간 조인을 즉시(on-the-fly) 수행해 쿼리를 평가합니다.

실제로 쿼리와 일치하는 최종 객체 집합만 역직렬화되며,
애플리케이션이 요청할 때 지연(lazy) 방식으로 수행됩니다.

**일반적으로 이 방식은 속성이 값을 읽어오는 객체가 Java 힙에 저장되지 않았을 때 가장 좋은 성능을 제공합니다. 보통 IndexedCollection이 오프힙이나 디스크에 있을 때가 이에 해당합니다.**

이 전략은 쿼리 옵션 [EngineFlags.PREFER_INDEX_MERGE_STRATEGY](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/query/option/EngineFlags.html#PREFER_INDEX_MERGE_STRATEGY)를 지정해 요청할 수 있습니다.

이 전략은 쿼리에서 참조된 모든 속성에 대해 인덱스를 사용할 수 있어야 한다는 점에 유의하십시오. 필요한 인덱스가
없으면 기본 병합 전략이 대신 사용됩니다.
