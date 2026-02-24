# 인덱스 세분성과 양자화, 연속 값 인덱싱 #

[양자화(Quantization)](http://en.wikipedia.org/wiki/Quantization_(signal_processing))는 세밀한 값 또는 연속 값을 이산적이거나 더 거친 값으로 변환하는 과정입니다. Quantizer는 입력으로 세밀한 값을 받아 일부 정밀도를 버리고, 출력으로 더 거친 대응 값에 매핑하는 _함수_ 입니다.

이산 값(예: `Integer`, `Long`, `BigInteger`)은 가능한 값의 수가 유한하거나, 가능한 값 사이의 간격이 고정된 값입니다. 연속 값(예: `Float`, `Double`, `BigDecimal`)은 간격이 고정되어 있지 않기 때문에 임의로 높은 정밀도를 가질 수 있는 값입니다.

연속 값에 인덱스를 구축하는 것은 까다로울 수 있습니다.

## 예시 ##

`Car.price` 값이 `5000.00`, `5000.000001`, `5000.0000011`인 `Car` 객체 컬렉션을 생각해 봅시다.

`Car.price`에 전체 정밀도로 인덱스를 구축하면 - `cars.addIndex(NavigableIndex.onAttribute(Car.PRICE))` - 다음과 같은 형태가 됩니다:
```
5000.00 -> { Car{name=A, price=5000.00} }
5000.000001 -> { Car{name=B, price=5000.000001} }
5000.0000011 -> { Car{name=C, price=5000.0000011} }
```
이 인덱스는 `Car.price`의 미세한 차이만 반영하기 위해 많은 엔트리를 포함하게 되어, 많은 메모리를 소비합니다.

같은 인덱스를 quantizer로 구축하면 - `cars.addIndex(NavigableIndex.withQuantizerOnAttribute(DoubleQuantizer.withCompressionFactor(1), Car.Price))` - 다음과 같은 형태가 됩니다:
```
5000.0 -> { Car{name=A, price=5000.00}, Car{name=B, price=5000.000001}, Car{name=C, price=5000.0000011} }
```
위에서 `DoubleQuantizer`의 _압축 계수 1_ 은 _"소수점 이하를 모두 잘라낸다"_ 는 의미입니다. 압축 계수 5는 소수점 이하를 잘라내는 것에 더해, 인덱스에서 인접한 값 5개를 하나의 엔트리로 묶는다는 의미입니다.

## 양자화된 인덱스에서 객체 조회 ##

CQEngine은 양자화된 인덱스에서 쿼리와 일치하는 객체를 조회할 때 다음 알고리즘을 사용합니다:
  1. 인덱스 생성에 사용한 것과 동일한 양자화 함수를 쿼리에 포함된 값에 적용합니다
  1. 양자화된 값과 일치하는 객체의 _후보 집합(candidate set)_ 을 인덱스에서 조회합니다
  1. 결과 집합에 지연 평가 필터를 적용합니다. 이 필터는 결과 집합을 순회하거나 조회할 때 _원래 쿼리_ 와 일치하지 않는 객체를 걸러내어, 반환 객체의 전체 정밀도를 복원합니다
    * `equal`, `in` 같은 _동등성 유형(equality-type)_ 쿼리에서는, 쿼리와 일치하는 모든 후보 집합에 필터를 적용합니다
    * `NavigableIndex`가 지원하는 `between`, `lessThan`, `greaterThan` 같은 _범위 유형(range-type)_ 쿼리에서는, 범위 _양 끝_ 의 후보 집합에만 필터를 적용합니다. 범위 중간의 후보 집합에 있는 객체는 본질적으로 필터링이 필요 없으므로 최고 속도로 조회할 수 있습니다

따라서 양자화는 인덱스의 메모리 요구량을 크게 줄일 수 있으며, 많은 경우 CPU 오버헤드 증가도 크지 않습니다.

## 제공되는 Quantizer ##

CQEngine은 다음 Quantizer들을 제공합니다:

[IntegerQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/IntegerQuantizer.html), [LongQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/LongQuantizer.html), [BigIntegerQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/BigIntegerQuantizer.html), [FloatQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/FloatQuantizer.html), [DoubleQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/DoubleQuantizer.html), [BigDecimalQuantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/BigDecimalQuantizer.html)

추가 Quantizer는 [Quantizer](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/quantizer/Quantizer.html) 인터페이스를 구현해 사용할 수 있습니다.
