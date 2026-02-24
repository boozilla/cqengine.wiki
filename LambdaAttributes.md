# CQEngine 람다 속성 #

Java 8 람다 표현식과 메서드 참조로 CQEngine 속성을 생성하는 방법 예제입니다.

CQEngine 속성은 `attribute()` 또는 `nullableAttribute()`로 시작하는 [QueryFactory](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/query/QueryFactory.html)의 정적 팩토리 메서드를 통해 람다 표현식에서 생성할 수 있습니다.
* 이 메서드를 사용하려면 클래스에 import 구문을 추가하세요: `import static com.googlecode.cqengine.query.QueryFactory.*`

*권장 사항:*
 * 속성은 람다 표현식으로 즉석 생성할 수 있지만, 성능상의 이유로 다른 CQEngine 예제처럼 `static` `final` 변수에 캐시하는 것을 권장합니다.
 * 필수는 아니지만, 람다 표현식으로 생성한 속성에는 이름을 지정하는 것을 권장합니다. 이름을 지정하지 않으면 JVM이 부여한 람다 표현식 이름이 사용되며, 이는 애플리케이션 버전이나 인스턴스마다 달라질 수 있습니다.
 * 애플리케이션이 서버용이 아니거나 덜 일반적인 JVM을 대상으로 한다면, 람다 표현식의 제네릭 타입을 명시하는 것을 권장합니다(아래 참조).

*Java 8 타입 추론의 한계*
  * `QueryFactory`의 일부 메서드는 속성의 제네릭 타입을 지정하지 않고도 람다 표현식에서 속성을 생성할 수 있게 해줍니다. CQEngine은 런타임에 이 람다 표현식의 제네릭 타입을 동적으로 감지하려고 시도합니다.
  * 다만 Java 8 기준으로 런타임에서 람다 표현식의 제네릭 타입을 감지하는 기능에는 일반적인 제약이 있으므로, 모든 플랫폼에서 항상 올바르게 동작하지 않을 수 있습니다. 지원은 JVM 구현에 다소 의존적이지만, 적어도 OpenJDK와 Oracle JDK는 지원됩니다. CQEngine은 제네릭 타입 추론에 [TypeTools](https://github.com/jhalterman/typetools)를 사용하며, 자세한 내용은 해당 라이브러리를 참고하세요.
  * 특정 플랫폼의 런타임에서 람다 표현식으로부터 제네릭 타입 정보를 추론할 수 없는 경우, CQEngine은 문제를 설명하는 예외를 발생시킵니다.
  * 우회 방법으로 QueryFactory 정적 팩토리 메서드의 추가 오버로드 버전이 제공되며, 애플리케이션이 제네릭 타입을 명시적으로 지정할 수 있습니다. 예제는 아래에 있습니다.
  * 자세한 내용은 [QueryFactory](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/query/QueryFactory.html#attribute-com.googlecode.cqengine.attribute.support.SimpleFunction-) JavaDoc을 참고하세요.

# 일반 속성 #

## SimpleAttribute ##

POJO의 getter 메서드에 대한 메서드 참조로 [SimpleAttribute](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/attribute/SimpleAttribute.html)를 생성합니다:
```java
public static final Attribute<Car, Double> PRICE = attribute(Car::getPrice);
```

또는 이름을 함께 지정합니다:
```java
public static final Attribute<Car, Double> PRICE = attribute("price", Car::getPrice);
```

## SimpleNullableAttribute ##
getter 메서드를 호출해 POJO 필드에서 값을 읽는 속성을 생성합니다.

POJO의 getter 메서드에 대한 메서드 참조로 [SimpleNullableAttribute](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/attribute/SimpleNullableAttribute.html)를 생성합니다:
```java
public static final Attribute<Car, Double> PRICE = nullableAttribute(Car::getPrice);
```

또는 이름을 함께 지정합니다:
```java
public static final Attribute<Car, Double> PRICE = nullableAttribute("price", Car::getPrice);
```

## MultiValueAttribute ##

POJO의 getter 메서드에 대한 메서드 참조로 [MultiValueAttribute](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/attribute/MultiValueAttribute.html)를 생성합니다:
```java
public static final Attribute<Car, String> FEATURES = attribute(String.class, Car::getFeatures);
```

또는 이름을 함께 지정합니다:
```java
public static final Attribute<Car, String> FEATURES = attribute(String.class, "features", Car::getFeatures);
```

## MultiValueNullableAttribute ##

POJO의 getter 메서드에 대한 메서드 참조로 [MultiValueNullableAttribute](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/attribute/MultiValueNullableAttribute.html)를 생성합니다:
```java
public static final Attribute<Car, String> FEATURES = nullableAttribute(String.class, Car::getFeatures);
```

또는 이름을 함께 지정합니다:
```java
public static final Attribute<Car, String> FEATURES = nullableAttribute(String.class, "features", Car::getFeatures);
```

# 제네릭 타입 명시적으로 지정하기 #

다음 예제는 속성(이 경우 `SimpleAttribute`)의 제네릭 타입을 명시적으로 지정하는 방법을 보여줍니다.
이 속성은 따라서 모든 플랫폼에서 동작합니다.

```java
public static final Attribute<Car, Double> PRICE = attribute(Car.class, Double.class, "price", Car::getPrice);
```

# 가상 속성 #
POJO 또는 기타 데이터 소스에서 읽은 값에 함수를 적용하는 속성을 생성합니다.

```java
Attribute<Car, Boolean> IS_CHEAP = attribute(car -> car.getPrice() < 4000);

```
