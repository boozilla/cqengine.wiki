# CQEngine 벤치마크 #

CQEngine의 조회 성능(지연 시간)을 두 가지 반복 방식인 _단순 반복(naive iteration)_ 과 _최적화된 반복(optimized iteration)_ 과 비교하는 벤치마크입니다. 이 내용은 앞서 [여기](TheLimitsOfIteration)에서 다뤘습니다.

마이크로벤치마크에 익숙하지 않다면, 아래 결과는 접근 방식 간 _상대적_ 지연 시간을 비교하는 데에만 유용하며(그마저도 주의사항이 있음), _절대_ 지연 시간은 실제 운영 환경에서 더 높을 가능성이 크다는 점에 유의해야 합니다:  [Myths, Lies and Microbenchmarks](FrequentlyAskedQuestions)

---


# 벤치마크 방법론 #

이 벤치마크는 온라인 자동차 딜러십 예시를 기반으로 합니다. 딜러십은 100,000대 차량 카탈로그를 제공하는 웹사이트를 운영합니다. 즉 100,000개의 `Car` 객체 컬렉션을 보유합니다. 사이트는 쿼리로 캡슐화된 기준에 맞는 차량을 조회해야 합니다.

벤치마크 내의 여러 개별 테스트는 다양한 쿼리와 다양한 CQEngine 인덱스 조합을 사용해 차량을 조회하는 상황을 시뮬레이션합니다. 이 테스트들은 동일한 쿼리에 대해 _단순 반복_, _최적화된 반복_, _CQEngine_ 사용 시의 조회 시간(지연 시간)을 측정합니다.

테스트는 추가로 _"CQEngine 통계(CQEngine Statistics)"_ 지연 시간도 측정합니다. 이는 CQEngine이 가속된 `ResultSet.size()` 메서드를 이용해 쿼리와 일치할 _예정인_ 객체 수를 얼마나 빠르게 계산할 수 있는지를 뜻합니다. 이 메서드는 테스트 케이스에 따라, 인덱스에 포함된 통계를 바탕으로 객체 수를 매우 빠르게 계산할 수 있습니다.

클래스 [Car (소스)](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/testutil/Car.java)는 `carId`, `manufacturer`, `model`, `color`, `doors`, `price` 필드에 대한 CQEngine 속성이 정의된 단순 불변 객체입니다.

클래스 [CarFactory (소스)](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/testutil/CarFactory.java)는 임의 크기의 차량 컬렉션을 생성하는 메서드를 포함합니다. 이 메서드는 10개의 템플릿 집합으로 컬렉션을 만듭니다. 첫 번째 차량은 Ford Focus, 두 번째는 Ford Fusion이며 이런 식으로 이어집니다. 메서드는 생성하는 모든 차량에 대해 단조 증가하는 고유 `carId`를 부여합니다. 10대보다 많은 차량이 요청되면 템플릿 순환을 다시 시작합니다. 따라서 0번 차량과 10번 차량은 모두 Ford Focus이고, 1번 차량과 11번 차량은 모두 Ford Fusion입니다.

따라서 차량 컬렉션 구성 통계는 다음과 같습니다:

| **색상** | **차량 비율** | **제조사** | **차량 비율** | **도어 수** | **차량 비율** |
|:----------|:--------------|:-----------------|:--------------|:--------------------|:--------------|
| 빨강      | 30%           | Ford             | 30%           | 5                   | 50%           |
| 초록      | 30%           | Honda            | 30%           | 4                   | 20%           |
| 파랑      | 20%           | Toyota           | 30%           | 3                   | 20%           |
| 검정      | 10%           | BMW              | 10%           | 2                   | 10%           |
| 흰색      | 10%           |                  |               |                     |               |

벤치마크는 100,000대 차량 컬렉션을 생성하므로, 예를 들어 그중 30,000대는 Ford 제조 차량이며, 10,000대는 정확히 Ford Focus 모델이고, 이들은 컬렉션 전체에 고르게 분포합니다.

이 문서의 조회 벤치마크 현재 수치는 2026-03-20 기준 macOS 26.3, Apple M1 Max(10코어, 32GB RAM), Azul OpenJDK 25.0.2 LTS 환경에서 수행했습니다. 조회 벤치마크는 워밍업 10,000회 후 측정 10,000회로 실행했고, 각 측정 전에 가비지 컬렉션을 수행했습니다. 벤치마크 프레임워크 로직의 소스 코드는 [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/testutil/)와 [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/BenchmarkRunner.java)에서 확인할 수 있습니다. 개별 테스트 소스 코드는 아래 각 테스트 항목에서 참조합니다.

`BenchmarkRunner`와 `IndexingBenchmarkRunner`는 이제 `--task`, `--warmup`, `--measurement` 인자를 지원합니다. 전체 스위트를 다 돌리지 않고도 특정 benchmark task만 빠르게 재측정할 수 있어, 이 문서의 후속 성능 검증에도 동일한 러너를 그대로 사용했습니다.

아래 각 결과에는 `boozilla/cqengine` 현재 측정값과, 같은 머신에서 다시 측정한 `npgall/cqengine` 비교 수치를 함께 표기합니다. 즉 비교 열도 현재 문서와 동일한 macOS 26.3 / Apple M1 Max / Azul OpenJDK 25.0.2 LTS 환경에서 재측정한 값입니다.

벤치마크의 원본 탭 구분 출력은 스프레드시트 [여기](documents/benchmark-results.ods)에서 확인할 수 있습니다.

CQEngine은 전반적으로 _지연 평가(lazy evaluation)_ 를 사용하므로 모든 쿼리에 대해 거의 즉시 `ResultSet`을 반환합니다. CQEngine의 성능을 측정하기 위해, 이 벤치마크는 CQEngine에서 `ResultSet`을 조회한 뒤 결과 집합의 모든 차량을 순회하며 결과 수만 단순 집계합니다. 아래 일부 예시에서 설명하듯, 실제 애플리케이션이 이런 방식으로 동작할 가능성은 낮으므로 이 측정은 CQEngine에 다소 _가혹_ 하며 CQEngine의 장점을 _과소평가_ 합니다. 그러나 이 마이크로벤치마크 시나리오에서 반복 방식과 공정한 기준으로 성능을 비교하려면 이 방식이 사실상 유일합니다.

이 결과에서 CQEngine이 기준선이며, _"as fast as"_ 가 아니라 _"faster"_ 를 사용한 점에 유의하십시오. 예를 들어 CQEngine이 반복보다 1600% 더 빠르다고 하면, 단위 시간당 반복보다 1600% _더 많은_ 요청을 처리한다는 의미입니다(즉 1700%, 다시 말해 17배 _as fast_ 입니다).

이 벤치마크는 처리량이 아니라 지연 시간을 측정하기 위해 단일 스레드로 실행되었고, CPU 코어 하나만 사용했습니다. CQEngine이 지원하는 멀티스레드 접근을 사용하면 처리량이 훨씬 높아질 것이므로, **처리량 수치는 코어 수(최대)만큼 크게 과소평가되어 있습니다**.

# 벤치마크 및 결과 #


---


## `UniqueIndex`: _고유 키로 조회_ ##

`Car.carId` 값이 500인 조건으로 컬렉션에서 단일 `Car` 객체를 조회합니다. 이 값은 차량을 고유하게 식별합니다. `Car.CAR_ID`에 `UniqueIndex`를 사용합니다.

이 예시는 컬렉션 크기와 무관하게 CQEngine이 _상수_ 시간 조회를 지원함을 보여줍니다.

  * CQEngine 쿼리: `equal(Car.CAR_ID, 500)`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE carId = 500`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/UniqueIndex_CarId.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 12,048,193 / `npgall/cqengine` 4,000,000
  * `쿼리당 지연 시간`: `boozilla/cqengine` 0.083 마이크로초 / `npgall/cqengine` 0.250 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 820748.19% 더 빠름 / `npgall/cqengine` 280053.20% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 766681.93% 더 빠름 / `npgall/cqengine` 279848.00% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 681.304 | 700.383 |
| 최적화된 반복 | 636.429 | 699.870 |
| CQEngine | 0.083 | 0.250 |
| CQEngine 통계 | 0.087 | 0.238 |

```mermaid
xychart-beta
    title "UniqueIndex: 고유 키로 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 750
    bar "boozilla/cqengine" [681.304, 636.429, 0.083, 0.087]
    bar "npgall/cqengine" [700.383, 699.870, 0.250, 0.238]
```


---


## `HashIndex`: _제조사 "Ford" 조회(큰 결과 집합)_ ##

`Car.manufacturer` 값이 "`Ford`"인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.MANUFACTURER`에 `HashIndex`를 사용합니다.

이 쿼리는 30,000대 차량과 일치하며, 100,000대 컬렉션의 30%입니다. 이 벤치마크 예시는 대부분의 애플리케이션에서 그렇게 많은 결과를 요구하지 않더라도 CQEngine이 30,000대를 모두 순회하도록 강제합니다. 반면 반복 방식은 일치 결과가 컬렉션 뒤쪽에 있을 수 있으므로 _전체_ 컬렉션 순회가 _필요_ 할 수 있습니다. CQEngine `ResultSet`은 의도적으로 결과 _페이징_ 을 지원하며, _지연 평가_ 특성상 애플리케이션이 순회를 중단하면 불필요한 계산은 수행되지 않습니다. 그럼에도 이 예시는 컬렉션의 큰 비율을 요청하고 처리할 때 CQEngine 성능을 보여주기 위한 것입니다.

  * CQEngine 쿼리: `equal(Car.MANUFACTURER, "Ford")`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE manufacturer = 'Ford'`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/HashIndex_ManufacturerFord.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 3,329 / `npgall/cqengine` 3,206
  * `쿼리당 지연 시간`: `boozilla/cqengine` 300.385 마이크로초 / `npgall/cqengine` 311.917 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 294.97% 더 빠름 / `npgall/cqengine` 260.95% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 129.08% 더 빠름 / `npgall/cqengine` 108.27% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 1186.428 | 1125.870 |
| 최적화된 반복 | 688.130 | 649.636 |
| CQEngine | 300.385 | 311.917 |
| CQEngine 통계 | 0.159 | 0.349 |

```mermaid
xychart-beta
    title "HashIndex: 제조사 Ford 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 1200
    bar "boozilla/cqengine" [1186.428, 688.130, 300.385, 0.159]
    bar "npgall/cqengine" [1125.870, 649.636, 311.917, 0.349]
```


---


## `HashIndex`: _모델 "Focus" 조회(더 작은 결과 집합)_ ##

`Car.model` 값이 "`Focus`"인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.MODEL`에 `HashIndex`를 사용합니다.

이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다. CQEngine은 위 예시보다 불이익이 덜하지만, 여전히 큰 비율입니다. 이 경우 CQEngine은 더 큰 폭으로 반복 방식을 앞섭니다.

  * CQEngine 쿼리: `equal(Car.MODEL, "Focus")`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE model = 'Focus'`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/HashIndex_ModelFocus.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 11,943 / `npgall/cqengine` 11,707
  * `쿼리당 지연 시간`: `boozilla/cqengine` 83.730 마이크로초 / `npgall/cqengine` 85.420 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 855.06% 더 빠름 / `npgall/cqengine` 782.54% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 696.01% 더 빠름 / `npgall/cqengine` 664.65% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 799.675 | 753.866 |
| 최적화된 반복 | 666.503 | 653.167 |
| CQEngine | 83.730 | 85.420 |
| CQEngine 통계 | 0.158 | 0.358 |

```mermaid
xychart-beta
    title "HashIndex: 모델 Focus 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 800
    bar "boozilla/cqengine" [799.675, 666.503, 83.730, 0.158]
    bar "npgall/cqengine" [753.866, 653.167, 85.420, 0.358]
```


---


## `NavigableIndex`: _가격 범위 조회_ ##

`Car.price`가 3000.00 _이상_ 이고 4000.00 _미만_ 인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.PRICE`에 `NavigableIndex`를 사용합니다.

이 쿼리는 20,000대 차량과 일치하며, 100,000대 컬렉션의 20%입니다.

  * CQEngine 쿼리: `between(Car.PRICE, 3000.0, true, 4000.0, false)`
    * _참고: true = 포함, false = 제외_
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE price >= 3000.0 AND price < 4000.0`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/NavigableIndex_PriceBetween.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 5,059 / `npgall/cqengine` 5,017
  * `쿼리당 지연 시간`: `boozilla/cqengine` 197.678 마이크로초 / `npgall/cqengine` 199.327 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 393.84% 더 빠름 / `npgall/cqengine` 344.59% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 210.08% 더 빠름 / `npgall/cqengine` 219.91% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 976.206 | 886.184 |
| 최적화된 반복 | 612.966 | 637.659 |
| CQEngine | 197.678 | 199.327 |
| CQEngine 통계 | 0.243 | 0.374 |

```mermaid
xychart-beta
    title "NavigableIndex: 가격 범위 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 1000
    bar "boozilla/cqengine" [976.206, 612.966, 197.678, 0.243]
    bar "npgall/cqengine" [886.184, 637.659, 199.327, 0.374]
```


---


## `RadixTreeIndex`: _로 시작하는 모델 조회_ ##

`Car.model`이 "`P`"로 시작하는 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.model`에 `RadixTreeIndex`를 사용합니다.

이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다. 참고: _ends with_ 유형 쿼리를 지원하는 `ReversedRadixTreeIndex`도 있습니다. 이 `RadixTreeIndex`와 성능 특성이 동일하므로 별도로 벤치마크하지 않았습니다.

  * CQEngine 쿼리: `startsWith(Car.MODEL, "P")`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE model LIKE 'P%'`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/RadixTreeIndex_ModelStartsWithP.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 8,816 / `npgall/cqengine` 8,248
  * `쿼리당 지연 시간`: `boozilla/cqengine` 113.430 마이크로초 / `npgall/cqengine` 121.248 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 612.68% 더 빠름 / `npgall/cqengine` 552.77% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 466.74% 더 빠름 / `npgall/cqengine` 436.04% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 808.396 | 791.468 |
| 최적화된 반복 | 642.851 | 649.935 |
| CQEngine | 113.430 | 121.248 |
| CQEngine 통계 | 0.317 | 0.356 |

```mermaid
xychart-beta
    title "RadixTreeIndex: prefix 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 850
    bar "boozilla/cqengine" [808.396, 642.851, 113.430, 0.317]
    bar "npgall/cqengine" [791.468, 649.935, 121.248, 0.356]
```


---


## `SuffixTreeIndex`: _포함하는 모델 조회_ ##

`Car.model`이 "`g`"를 포함하는 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.model`에 `SuffixTreeIndex`를 사용합니다.

이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다.

  * CQEngine 쿼리: `contains(Car.MODEL, "g")`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE model LIKE '%g%'`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/SuffixTreeIndex_ModelContainsG.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 8,831 / `npgall/cqengine` 8,162
  * `쿼리당 지연 시간`: `boozilla/cqengine` 113.237 마이크로초 / `npgall/cqengine` 122.512 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 745.47% 더 빠름 / `npgall/cqengine` 649.49% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 582.64% 더 빠름 / `npgall/cqengine` 539.44% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 957.380 | 918.216 |
| 최적화된 반복 | 772.997 | 783.388 |
| CQEngine | 113.237 | 122.512 |
| CQEngine 통계 | 0.457 | 0.497 |

```mermaid
xychart-beta
    title "SuffixTreeIndex: contains 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 1000
    bar "boozilla/cqengine" [957.380, 772.997, 113.237, 0.457]
    bar "npgall/cqengine" [918.216, 783.388, 122.512, 0.497]
```


---


## 인덱스 없음: _모델 "Focus" 조회_ ##

`Car.model` 값이 "`Focus`"인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. 인덱스는 없습니다.

이 예시는 인덱스를 추가하지 않은 **잘못 구성된 애플리케이션**을 보여줍니다. CQEngine은 어떤 쿼리든 처리할 수 있지만, 적절한 인덱스가 없으면 CQEngine이 쿼리를 가속할 수 없고 반복 방식보다 _느려질_ 수 있습니다. 애플리케이션은 적절한 인덱스를 추가해야 합니다. 이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다.

  * CQEngine 쿼리: `equal(Car.MODEL, "Focus")`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE model = 'Focus'`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/NoIndexes_ModelFocus.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 690 / `npgall/cqengine` 556
  * `쿼리당 지연 시간`: `boozilla/cqengine` 1448.942 마이크로초 / `npgall/cqengine` 1800.054 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 에서는 단순 반복이 46.37% 더 빠름 / `npgall/cqengine` 에서는 단순 반복이 56.61% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 에서는 최적화된 반복이 55.37% 더 빠름 / `npgall/cqengine` 에서는 최적화된 반복이 64.85% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 777.080 | 781.104 |
| 최적화된 반복 | 646.601 | 632.680 |
| CQEngine | 1448.942 | 1800.054 |
| CQEngine 통계 | 1389.844 | 1722.196 |

```mermaid
xychart-beta
    title "No Indexes: 모델 Focus 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 1900
    bar "boozilla/cqengine" [777.080, 646.601, 1448.942, 1389.844]
    bar "npgall/cqengine" [781.104, 632.680, 1800.054, 1722.196]
```


---


## 비최적 인덱스: _3도어 파란색 Toyota 차량 조회_ ##

`Car.manufacturer` 값이 "`Toyota`"이고 `Car.color` 값이 `Car.Color.BLUE`이며 `Car.doors` 값이 3인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다.

`Car.DOORS`에 `HashIndex`를 사용합니다. _Manufacturer 또는 Color 인덱스는 없음_.

이 예시는 최적 인덱스가 없는 쿼리를 CQEngine이 처리하는 방식을 보여줍니다. 이런 유형의 쿼리에 대한 이상적인 구성은 위 세 필드에 `CompoundIndex`를 두어 상수 시간 조회를 가능하게 하는 것입니다. 하지만 이 경우에는 `Car.DOORS`에 대한 `HashIndex`만 추가되었습니다. CQEngine은 사용 가능한 인덱스를 최대한 활용합니다. 이 경우 `Car.DOORS` 인덱스를 사용해 _후보 집합_ 을 100,000대에서 20,000대로 줄인 다음, 후보 집합을 _순회_ 하면서 _즉시(on-the-fly)_ 필터링을 적용해 쿼리의 나머지 조건과 일치하는 차량만 반환합니다. 이 쿼리는 최종적으로 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다.

또한 이 예시에서 **CQEngine 통계** 조회가 다른 예시보다 훨씬 느리다는 점에 유의하십시오. CQEngine 통계는 CQEngine이 반환한 `ResultSet`에서 실제로 결과를 순회하고 세는 대신 **`resultSet.size()`** 를 호출하는 것을 의미합니다.

CQEngine은 인덱스 엔트리 내부의 카운트를 바탕으로, 실제 객체를 순회하지 않고도 쿼리와 _일치할_ 객체 수를 계산할 수 있는 경우가 많습니다. 이 예시에서는 완전한 통계를 제공할 인덱스가 없으므로 CQEngine이 후보 집합에 _즉시_ 필터링을 적용해 객체 수를 세는 방식으로 폴백하며, 이로 인해 비용이 더 높아집니다.

CQEngine은 비슷한 방식으로 **`resultSet.contains()`** 메서드도 _가속_ 할 수 있는 경우가 많습니다(인덱스 내부 개별 집합에 대한 집합 포함 검사를 적용). 이 예시에서는 이 메서드도 유사하게 영향을 받아 내부적으로 후보 집합의 즉시 필터링으로 폴백합니다.

  * CQEngine 쿼리:
```
and(
    equal(Car.MANUFACTURER, "Toyota"),
    equal(Car.COLOR, Car.Color.BLUE),
    equal(Car.DOORS, 3)
)
```
  * SQL 동등 쿼리:
```
SELECT * FROM cars
WHERE
    manufacturer = 'Toyota'
    AND color = 'blue'
    AND doors = 3
```
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/NonOptimalIndexes_ManufacturerToyotaColorBlueDoorsThree.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 1,482 / `npgall/cqengine` 1,327
  * `쿼리당 지연 시간`: `boozilla/cqengine` 674.800 마이크로초 / `npgall/cqengine` 753.779 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 47.80% 더 빠름 / `npgall/cqengine` 3.14% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 에서는 최적화된 반복이 24.15% 더 빠름 / `npgall/cqengine` 에서는 최적화된 반복이 12.99% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 997.320 | 777.478 |
| 최적화된 반복 | 890.059 | 655.872 |
| CQEngine | 674.800 | 753.779 |
| CQEngine 통계 | 646.671 | 764.196 |

```mermaid
xychart-beta
    title "비최적 인덱스: Toyota/Blue/3 Doors"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 1000
    bar "boozilla/cqengine" [997.320, 890.059, 674.800, 646.671]
    bar "npgall/cqengine" [777.478, 655.872, 753.779, 764.196]
```


---


## 최적 인덱스 - `CompoundIndex`: _3도어 파란색 Toyota 차량 조회_ ##

`Car.manufacturer` 값이 "`Toyota`"이고 `Car.color` 값이 `Car.Color.BLUE`이며 `Car.doors` 값이 3인 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다. `Car.MANUFACTURER`, `Car.COLOR`, `Car.DOORS`에 `CompoundIndex`를 사용합니다.

이 예시는 위 비최적 인덱스 예시와 _동일한 쿼리_ 에 대해 **최적** 인덱스를 추가했을 때의 성능 향상을 보여줍니다. 이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다.

  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/CompoundIndex_ManufacturerToyotaColorBlueDoorsThree.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 11,923 / `npgall/cqengine` 11,745
  * `쿼리당 지연 시간`: `boozilla/cqengine` 83.871 마이크로초 / `npgall/cqengine` 85.142 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 862.47% 더 빠름 / `npgall/cqengine` 848.00% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 656.36% 더 빠름 / `npgall/cqengine` 680.57% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 807.235 | 807.146 |
| 최적화된 반복 | 634.366 | 664.593 |
| CQEngine | 83.871 | 85.142 |
| CQEngine 통계 | 0.170 | 0.289 |

```mermaid
xychart-beta
    title "CompoundIndex: Toyota/Blue/3 Doors"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 850
    bar "boozilla/cqengine" [807.235, 634.366, 83.871, 0.170]
    bar "npgall/cqengine" [807.146, 664.593, 85.142, 0.289]
```


---


## `StandingQueryIndex`: _5도어가 아닌 파란색 Toyota 차량 조회_ ##

`Car.manufacturer` 값이 "`Toyota`"이고 `Car.color` 값이 `Car.Color.BLUE`이며 `Car.doors` 값이 5가 **아닌** 조건으로 컬렉션에서 `Car` 객체를 조회하고 순회합니다.

쿼리에 `StandingQueryIndex`를 사용합니다. 다른 인덱스는 없습니다.

이 예시는 `StandingQueryIndex`를 보여줍니다. 이 인덱스 유형은 _쿼리_ 또는 쿼리 일부와 일치하는 객체 집합을 유지합니다. 객체가 컬렉션에 추가되거나 제거될 때 쿼리 일치 여부를 검사하여 필요 시 이 집합에 추가하거나 제거합니다. CQEngine이 스탠딩 쿼리 인덱스가 존재하는 쿼리(또는 쿼리 일부)를 만나면, 해당 쿼리(또는 일부 쿼리)에 대해 상수 시간 복잡도로 일치 객체를 조회할 수 있습니다. 이 쿼리는 10,000대 차량과 일치하며, 100,000대 컬렉션의 10%입니다.

  * CQEngine 쿼리:
```
and(
    equal(Car.MANUFACTURER, "Toyota"),
    equal(Car.COLOR, Car.Color.BLUE),
    not(equal(Car.DOORS, 5))
)
```
  * SQL 동등 쿼리:
```
SELECT * FROM cars
WHERE
    manufacturer = 'Toyota'
    AND color = 'blue'
    AND doors <> 3
```
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/StandingQueryIndex_ManufacturerToyotaColorBlueDoorsNotFive.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 12,000 / `npgall/cqengine` 11,841
  * `쿼리당 지연 시간`: `boozilla/cqengine` 83.330 마이크로초 / `npgall/cqengine` 84.454 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 886.37% 더 빠름 / `npgall/cqengine` 841.83% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 685.43% 더 빠름 / `npgall/cqengine` 669.81% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 821.942 | 795.415 |
| 최적화된 반복 | 654.495 | 650.133 |
| CQEngine | 83.330 | 84.454 |
| CQEngine 통계 | 0.034 | 0.231 |

```mermaid
xychart-beta
    title "StandingQueryIndex: Toyota/Blue/not 5 Doors"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 850
    bar "boozilla/cqengine" [821.942, 654.495, 83.330, 0.034]
    bar "npgall/cqengine" [795.415, 650.133, 84.454, 0.231]
```


---


## Quantized `HashIndex`: _고유 키로 조회_ ##

`Car.carId` 값이 500인 조건으로 컬렉션에서 단일 `Car` 객체를 조회합니다. 이 값은 차량을 고유하게 식별합니다. 압축 계수 5를 가진 _양자화된_ `HashIndex`를 `Car.CAR_ID`에 사용합니다.

이 예시는 인덱스에서 **_양자화(quantization)_** 효과를 보여줍니다. 양자화는 인덱스의 _세분성(granularity)_ 을 제어할 수 있게 합니다. 이 예시에서 인덱스는 압축 계수 5의 `IntegerQuantizer`로 생성되었습니다. 이는 연속된 `carId` 5개마다 하나의 그룹으로 묶어 인덱스에 단일 엔트리로 저장한다는 뜻입니다. 이 방식은 인덱스 _크기_ 를 줄여(메모리 오버헤드 감소) 조회 시 _CPU 사용량_ 을 약간 높이는 트레이드오프를 가집니다. 인덱스는 조회된 엔트리 결과에 대해 _즉시_ 필터링을 적용해 실제로 쿼리와 일치하는지 확인해야 합니다.

  * CQEngine 쿼리: `equal(Car.CAR_ID, 501)`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE carId = 501`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/Quantized_HashIndex_CarId.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 3,521,127 / `npgall/cqengine` 2,386,635
  * `쿼리당 지연 시간`: `boozilla/cqengine` 0.284 마이크로초 / `npgall/cqengine` 0.419 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 227560.21% 더 빠름 / `npgall/cqengine` 155673.27% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 224304.23% 더 빠름 / `npgall/cqengine` 155051.55% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 646.555 | 652.690 |
| 최적화된 반복 | 637.308 | 650.085 |
| CQEngine | 0.284 | 0.419 |
| CQEngine 통계 | 0.259 | 0.415 |

```mermaid
xychart-beta
    title "Quantized HashIndex: 고유 키 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 700
    bar "boozilla/cqengine" [646.555, 637.308, 0.284, 0.259]
    bar "npgall/cqengine" [652.690, 650.085, 0.419, 0.415]
```


---


## Quantized `NavigableIndex`: _CarId 범위 조회_ ##

`Car.carId` 값이 500과 502 사이인 조건으로 컬렉션에서 `Car` 객체 3개를 조회합니다. 압축 계수 5를 가진 _양자화된_ `NavigableIndex`를 `Car.CAR_ID`에 사용합니다.

이 예시는 _양자화_ 를 네비게이션 인덱스에도 적용할 수 있으며, _범위(range)_ 유형 쿼리에서는 오버헤드가 매우 작음을 보여줍니다. CQEngine은 범위의 _시작_ 및/또는 _끝_ 에 해당하는 양자화 엔트리에만 _즉시_ 필터링을 적용합니다.

  * CQEngine 쿼리: `between(Car.CAR_ID, 500, 502)`
  * SQL 동등 쿼리: `SELECT * FROM cars WHERE carId BETWEEN 500 AND 502`
  * 소스 코드: [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/benchmark/tasks/Quantized_NavigableIndex_CarId.java)

**벤치마크 결과**

  * `초당 쿼리`: `boozilla/cqengine` 2,087,683 / `npgall/cqengine` 744,602
  * `쿼리당 지연 시간`: `boozilla/cqengine` 0.479 마이크로초 / `npgall/cqengine` 1.343 마이크로초
  * `단순 반복 대비`: `boozilla/cqengine` 135041.54% 더 빠름 / `npgall/cqengine` 48090.69% 더 빠름
  * `최적화된 반복 대비`: `boozilla/cqengine` 134618.79% 더 빠름 / `npgall/cqengine` 48082.20% 더 빠름

**차트 데이터**

| **접근 방식** | **boozilla/cqengine** | **npgall/cqengine** |
|:--|--:|--:|
| 단순 반복 | 647.328 | 647.201 |
| 최적화된 반복 | 645.303 | 647.087 |
| CQEngine | 0.479 | 1.343 |
| CQEngine 통계 | 0.413 | 1.290 |

```mermaid
xychart-beta
    title "Quantized NavigableIndex: carId 범위 조회"
    x-axis ["단순 반복", "최적화된 반복", "CQEngine", "CQEngine 통계"]
    y-axis "마이크로초" 0 --> 700
    bar "boozilla/cqengine" [647.328, 645.303, 0.479, 0.413]
    bar "npgall/cqengine" [647.201, 647.087, 1.343, 1.290]
```


---


# 객체 삽입 속도 / 인덱싱 오버헤드 #

위 벤치마크는 객체 조회 시 CQEngine 성능을 측정합니다. 이 섹션은 객체에 인덱스를 처음 구축할 때 CQEngine의 성능과 오버헤드를 측정합니다.

이 벤치마크의 소스 코드는 [여기](https://github.com/boozilla/cqengine/blob/main/src/test/java/com/googlecode/cqengine/indexingbenchmark/)에서 확인할 수 있습니다. 벤치마크의 원본 탭 구분 출력은 스프레드시트 [여기](documents/indexing-benchmark-results.ods)에서 확인할 수 있습니다.

이 인덱싱 벤치마크 현재 수치는 같은 macOS 26.3 / Apple M1 Max / Azul OpenJDK 25.0.2 LTS 환경에서 수행했습니다. 이 섹션은 워밍업 50회 후 측정 50회로 실행했습니다.

아래 표에는 `boozilla/cqengine` 현재 수치와, 같은 머신에서 `v3.6.1` 태그로 다시 측정한 `npgall/cqengine` 비교 수치를 함께 표기합니다.

벤치마크는 100,000개의 자동차 객체 컬렉션으로 실행되었으며, 컬렉션에 대해 아래 인덱스 유형들을 구축하는 데 걸리는 시간을 측정했습니다.

일반적으로 전체 컬렉션 인덱싱 오버헤드는 객체를 처음 `IndexedCollection`에 대량 추가할 때만 발생합니다. 그 이후에는 객체를 `IndexedCollection`에 직접 추가/제거할 수 있으므로, 객체당 오버헤드만 발생합니다.

모든 인덱스를 객체 대량 추가 전에 `IndexedCollection`에 먼저 추가하면, 모든 인덱스는 _단일 패스_ 로 구축된다는 점에 유의해야 합니다. 따라서 여러 인덱스를 사전에 추가하는 경우 오버헤드는 아래 표시된 값들의 합보다 _작습니다_.

**결과**

| **인덱스** | **컬렉션 전체(boozilla, 마이크로초)** | **컬렉션 전체(npgall, 마이크로초)** | **객체당(boozilla, 마이크로초)** | **객체당(npgall, 마이크로초)** | **초당 삽입 수(boozilla)** | **초당 삽입 수(npgall)** |
|:----------|--:|--:|--:|--:|--:|--:|
| CarId의 `UniqueIndex` | 5726.597 | 6377.805 | 0.057 | 0.063 | 17,543,860 | 15,873,016 |
| CarId의 `HashIndex` | 14843.592 | 13475.433 | 0.148 | 0.134 | 6,756,757 | 7,462,687 |
| CarId의 양자화 `HashIndex` (압축 계수 10) | 5060.580 | 5340.712 | 0.050 | 0.053 | 20,000,000 | 18,867,925 |
| Manufacturer의 `HashIndex` | 6912.371 | 7333.623 | 0.069 | 0.073 | 14,492,754 | 13,698,630 |
| Model의 `HashIndex` | 5966.654 | 6216.864 | 0.059 | 0.062 | 16,949,153 | 16,129,032 |
| Manufacturer, Color, Doors의 `CompoundIndex` | 21206.110 | 22657.958 | 0.212 | 0.226 | 4,716,981 | 4,424,779 |
| Price의 `NavigableIndex` | 8084.673 | 7296.102 | 0.080 | 0.072 | 12,500,000 | 13,888,889 |
| Model의 `RadixTreeIndex` | 10452.661 | 12549.505 | 0.104 | 0.125 | 9,615,385 | 8,000,000 |
| Model의 `SuffixTreeIndex` | 6193.656 | 6161.869 | 0.061 | 0.061 | 16,393,443 | 16,393,443 |

```mermaid
xychart-beta
    title "인덱싱 시간 비교(100,000개 컬렉션, 마이크로초)"
    x-axis ["Unique", "Hash(CarId)", "QHash(CarId)", "Hash(Manufacturer)", "Hash(Model)", "Compound", "Navigable", "Radix", "Suffix"]
    y-axis "마이크로초" 0 --> 23000
    bar "boozilla/cqengine" [5726.597, 14843.592, 5060.580, 6912.371, 5966.654, 21206.110, 8084.673, 10452.661, 6193.656]
    bar "npgall/cqengine" [6377.805, 13475.433, 5340.712, 7333.623, 6216.864, 22657.958, 7296.102, 12549.505, 6161.869]
```

**주요 관찰**

  * 연관 속성이 객체별 고유값이고 고유 인덱스를 사용할 때, 100,000개 객체 대량 인덱싱은 `boozilla/cqengine` 약 5.7밀리초 / `npgall/cqengine` 약 6.4밀리초입니다
  * 연관 속성이 객체별 고유값이지만 비고유 인덱스를 사용할 때(최악의 경우), 100,000개 객체 대량 인덱싱은 `boozilla/cqengine` 약 14.8밀리초 / `npgall/cqengine` 약 13.5밀리초입니다
  * 비고유 인덱스를 사용하고 연관 속성의 고유값 종류가 컬렉션 전체에서 10개뿐일 때, 100,000개 객체 대량 인덱싱은 `boozilla/cqengine` 약 6.0밀리초 / `npgall/cqengine` 약 6.2밀리초입니다
  * 비고유 인덱스에서는 인덱싱 속도가 인덱스를 구축한 속성의 고유값 개수와 밀접하게 상관됩니다
  * 비고유 인덱스에 Quantizer를 제공하면 인덱스에 필요한 고유 엔트리 수가 줄어들어, 인덱스 구축 시간이 크게 감소합니다
  * 인덱싱 속도는 Quantizer에 제공한 압축 계수에 대체로 비례해 증가합니다
  * 기존 인덱스에 개별 객체를 추가/제거하는 데에는 대체로 수십~수백 나노초 정도가 걸립니다
  * 전반적으로 CQEngine은 인덱스 구축에서 매우 낮은 지연 시간을 보입니다
