# CQEngine의 트랜잭션 격리(MVCC) #

CQEngine 2.0부터 [Multi-Version Concurrency Control](http://en.wikipedia.org/wiki/Multiversion_concurrency_control)(MVCC)이 지원되며, [TransactionalIndexedCollection](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/TransactionalIndexedCollection.html)을 통해 기본적으로 [READ\_COMMITTED 트랜잭션 격리](http://en.wikipedia.org/wiki/Isolation_%28database_systems%29)를 제공합니다.

트랜잭션은 컬렉션에 추가할 객체 집합과 컬렉션에서 제거할 객체 집합으로 구성됩니다. 이 둘 중 하나는 비어 있을 수 있으므로, 객체의 대량 원자적 추가 및 원자적 제거를 지원합니다. 그리고 두 집합이 모두 비어 있지 않다면, 컬렉션 내 객체의 대량 원자적 교체를 지원합니다.

읽기 스레드는 트랜잭션이 전체 단위로 적용된 일관된 컬렉션 버전을 보게 됨이 보장됩니다. 읽기는 lock-free이지만 쓰기는 직렬화됩니다. 이 기능을 사용할 때는 `ResultSet`에 대해 `close()`를 호출해야 합니다.

사용 예시(소스 코드는 [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/examples/transactions/TransactionalIndexedCollectionDemo.java)):
```java
// Create example Car objects...
Car car1 = CarFactory.createCar(1); // "Ford Fusion"
Car car2 = CarFactory.createCar(2); // "Ford Taurus"
Car car3 = CarFactory.createCar(3); // "Honda Civic"
Car car4 = CarFactory.createCar(4); // "Honda Accord"

// We will store the cars in TransactionalIndexedCollection, which provides MVCC support...
IndexedCollection<Car> cars = new TransactionalIndexedCollection<Car>(Car.class);

// ===== Examples of modifying the collection using MVCC transactions... =====

// Add 4 cars in a single transaction...
cars.addAll(asList(car1, car2, car3, car4));

// Remove 2 cars in a single transaction...
cars.removeAll(asList(car3, car4));

// Replace 1 car with 2 other cars in a single transaction...
cars.update(asList(car2), asList(car3, car4));

// ===== Examples of querying the collection using MVCC transactions... =====

// Retrieve with READ_COMMITTED transaction isolation...
ResultSet<Car> results = cars.retrieve(equal(Car.MANUFACTURER, "Ford"));
try {
    for (Car car : results) {
        System.out.println(car); // prints car 1 ("Ford Fusion")
    }
}
finally {
    results.close(); // ..close the ResultSet when finished reading!
}
```

## 동일 객체를 원자적으로 교체하기 ##

기존 객체를 실질적으로 _동일한 객체_의 새 버전으로 교체하는 방법은 persistence 설정에 따라 달라집니다.

* primary-keyed persistence를 사용하는 경우:
  * remove 집합과 add 집합 양쪽에 같은 primary key를 넣어 교체를 표현할 수 있습니다.
  * CQEngine은 이를 primary key 기준 원자적 replacement로 처리하므로, 숨겨진 버전 필드를 추가할 필요가 없습니다.
* primary-keyed persistence를 사용하지 않는 경우:
  * remove 집합과 add 집합은 여전히 `equals()` 기준으로 disjoint여야 합니다.
  * 이 경우에만 [JavaDoc](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/TransactionalIndexedCollection.html)에서 설명하는 숨겨진 버전 필드 방식이 필요합니다.

예를 들어 primary key가 `Car.CAR_ID`인 컬렉션에서는 다음과 같은 교체가 가능합니다.

```java
IndexedCollection<Car> cars =
        new TransactionalIndexedCollection<Car>(Car.class, OnHeapPersistence.onPrimaryKey(Car.CAR_ID));

cars.update(asList(oldCar), asList(updatedCarWithSameCarId));
```

# MVCC 없이 트랜잭션 격리 #

_**이 섹션은 주로 `TransactionalIndexedCollection`과 MVCC 지원이 없던 CQEngine 2.0 이전 버전에 해당합니다. 다만 여기의 내용은 여전히 유효하며, CQEngine의 내부 동시성 모델을 이해하는 데 도움이 될 수 있습니다. 특히 다른 비트랜잭션 [IndexedCollection 구현](https://javadoc.io/doc/io.github.boozilla/cqengine/latest/com/googlecode/cqengine/package-summary.html)을 사용할 때 유용합니다.**_

CQEngine은 기본적으로 lock-free 읽기를 제공합니다.

컬렉션 수정과 동시에 어떤 유형의 쿼리가 수행되는지에 따라, CQEngine은 기본적으로 READ\_COMMITTED와 READ\_UNCOMMITTED 사이 어딘가의 트랜잭션 격리를 제공합니다. 하지만 더 높은 격리 수준이 필요한 애플리케이션을 위해 이 기본값보다 높은 격리 수준도 지원합니다. 트랜잭션 격리는 쿼리 단위로 제어할 수 있습니다.

이 섹션에서는 다음을 다룹니다:
  * 다양한 쿼리 유형에서 기본적으로 기대할 수 있는 격리 수준
  * 더 높은 격리가 필요한 애플리케이션에서, 쿼리별 잠금을 통해 격리 수준을 어떻게 높일 수 있는지

## 일관성 보장 ##

CQEngine의 일관성 모델은 객체가 _volatile semantics_로 `IndexedCollection`과 인덱스에 항상 추가/제거된다는 것입니다.

이는 다음을 보장합니다:
  * `IndexedCollection.add`/`remove`/`addAll` 등의 메서드가 반환될 때, 데이터는 컬렉션과 모든 인덱스에 커밋되어 있습니다.
  * 해당 메서드들이 반환된 이후 수행되는 쿼리는, 모든 데이터 구조 전반에서 객체에 대한 완전히 일관된 뷰(READ\_COMMITTED)를 보게 됨이 보장됩니다.

따라서 쿼리가 진행 중일 때 단일 객체를 추가하거나 제거하는 경우에는 잠금이 필요하지 않습니다. 진행 중인 쿼리는 단일 객체 삽입/삭제에 대해 READ\_COMMITTED와 유사한 트랜잭션 격리를 보게 됩니다.

하지만 컬렉션에 배치 수정 또는 여러 수정이 수행되는 동안 진행 중인 쿼리는 이 일관성 보장의 대상이 아닙니다. 이러한 쿼리는 실행 중 반영된 수정의 일부만 볼 수 있습니다(READ\_UNCOMMITTED).

## 배치 수정에 대한 READ\_COMMITTED 격리 ##

애플리케이션은 CQEngine에서 트랜잭션 또는 READ\_COMMITTED 격리를 얻기 위해 [ReadWriteLock](http://docs.oracle.com/javase/7/docs/api/java/util/concurrent/locks/ReadWriteLock.html)(항상 쓰기 시나리오) 또는 [ReadWriteUpdateLock](http://github.com/npgall/concurrent-locks)(읽기 후 잠재적 쓰기 시나리오)을 사용할 수 있습니다.

애플리케이션은 보호할 `IndexedCollection`과 같은 위치에 잠금을 캐시해 두고, 필요할 때만 READ\_COMMITTED 격리를 보장하도록 다음과 같이 사용해야 합니다:

  * 읽기 스레드에서 원자적 트랜잭션으로 보아야 하는 배치 또는 다중 _수정_을 수행하는 메서드는 다음을 따라야 합니다:
    * 컬렉션을 수정하기 전에 write lock을 획득하고, 마지막 수정이 완료되면 해제합니다.
  * READ\_COMMITTED 격리가 필요한 _쿼리_를 수행하는 메서드는 다음을 따라야 합니다:
    * 쿼리 전에 read lock을 획득하고, `ResultSet` 반복을 완전히 마칠 때까지 유지합니다.
  * READ\_UNCOMMITTED 격리와 호환 가능한 _쿼리_를 수행하는 메서드는 다음을 따라야 합니다:
    * _read lock을 획득하지 않고_ 읽기를 수행합니다.
  * 한 번에 단일 객체 삽입/삭제만 수행하거나, 트랜잭션일 필요가 없는 다중 객체 삽입/삭제를 수행하는 애플리케이션:
    * 잠금을 사용할 필요가 없습니다.
