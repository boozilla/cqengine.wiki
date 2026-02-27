# 3.6.2 업그레이드 가이드

> 3.6.2는 패치 버전이지만, 일부 동작이 명확하게 변경됩니다.  
> 특히 **Primary Key 미설정 컬렉션**, **암묵적 결과 순서 의존 코드**, **기존 SQLite 파일 재사용**은 반드시 점검하세요.

## 대상 독자

- `3.6.1` 이하에서 `3.6.2`로 업그레이드하는 유지보수자
- `update/remove/contains`를 객체 동일성 중심으로 사용하던 코드베이스
- `ObjectLockingIndexedCollection` 또는 `TransactionalIndexedCollection`을 사용하는 서비스
- `DiskPersistence`/SQLite 기반 저장소를 운영 중인 팀

## 핵심 변경 요약

1. Primary Key가 없는 컬렉션 구성은 허용되지 않습니다.
2. `orderBy(...)`를 생략한 조회에도 기본 PK 정렬이 적용됩니다.
3. `update/remove/contains` 경로가 PK 기준으로 동작하도록 정리되었습니다.
4. SQLite 저장소 검증이 강화되어 `user_version=2`가 아닌 legacy 파일은 로드가 거부될 수 있습니다.

## 업그레이드 체크리스트

1. 모든 컬렉션 생성 코드가 `onPrimaryKey(...)` 기반 persistence를 사용하고 있는지 확인
2. 결과 순서에 의존하는 테스트/비즈니스 로직에서 `orderBy(...)`를 명시적으로 지정
3. 동일 PK에 대해 객체 교체(update)하는 코드가 의도한 방식으로 동작하는지 회귀 테스트
4. SQLite 파일(`cqtbl_*` identity table 포함)의 `PRAGMA user_version` 확인 및 재구축 계획 수립

## 코드 전환 예시

### 1) PK 미설정 컬렉션 → PK 설정 컬렉션

```java
import com.googlecode.cqengine.ConcurrentIndexedCollection;
import com.googlecode.cqengine.persistence.onheap.OnHeapPersistence;

// Before (3.6.2에서 실패 가능)
// IndexedCollection<Car> cars = new ConcurrentIndexedCollection<>();

// After
IndexedCollection<Car> cars =
        new ConcurrentIndexedCollection<>(OnHeapPersistence.onPrimaryKey(Car.CAR_ID));
```

### 2) 결과 순서 의존 코드 → 명시 정렬 코드

```java
import static com.googlecode.cqengine.query.QueryFactory.*;

// Before: 암묵적 순서 가정
ResultSet<Car> rs = cars.retrieve(all(Car.class));

// After: 명시 정렬
ResultSet<Car> rs = cars.retrieve(all(Car.class), queryOptions(orderBy(ascending(Car.CAR_ID))));
```

### 3) 기본 PK 정렬 방향 변경이 필요할 때

```java
import com.googlecode.cqengine.PrimaryKeySortOrder;

// 예: 컬렉션 생성 또는 옵션 구성 시 DESC 정책 적용
// (프로젝트 코드에서 사용하는 생성자/팩토리 메서드에 맞춰 적용)
PrimaryKeySortOrder sortOrder = PrimaryKeySortOrder.DESC;
```

## SQLite 마이그레이션 가이드(요약)

1. 기존 파일에서 `cqtbl_*` identity table 사용 여부 확인
2. `PRAGMA user_version` 값 확인 (`2`가 아니면 신규 정책에서 거부될 수 있음)
3. 안전 경로: 기존 데이터 export → 새 파일/새 버전으로 import → 스모크 테스트 후 전환
4. in-place 자동 마이그레이션은 제공되지 않으므로 운영 전환 절차를 별도로 준비

## FAQ

### Q1. 왜 기본 생성자(`new ConcurrentIndexedCollection<>()`)가 실패하나요?

A. 3.6.2부터 PK 없는 persistence/object store 구성을 허용하지 않기 때문입니다. `onPrimaryKey(...)`를 지정하세요.

### Q2. 같은 쿼리인데 결과 순서나 성능 지표가 왜 달라졌나요?

A. `orderBy(...)` 미지정 조회에도 기본 PK 정렬이 적용되기 때문입니다. 결과/비용을 고정하려면 `orderBy(...)`를 명시하세요.

### Q3. 기존 SQLite 파일이 왜 갑자기 열리지 않나요?

A. identity table가 있는 파일의 `user_version`이 새 정책과 불일치하면 로드가 거부될 수 있습니다. export/import 기반 재구축을 권장합니다.

### Q4. SQLite 내부 row 순서를 신뢰해도 되나요?

A. 안 됩니다. 내부 row 순서는 계약이 아니며, 외부 관찰값은 항상 명시적 `orderBy(...)`로 고정해야 합니다.
