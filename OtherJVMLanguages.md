이 페이지는 Java 외의 다른 JVM 언어에서 CQEngine을 사용할 때의 팁을 모아둔 것입니다.

# Scala #

## Scala에서 CQEngine 속성 정의하기 ##

다음은 포럼의 [논의](https://groups.google.com/forum/#!topic/cqengine-discuss/PDodDlYBNOY)를 요약한 내용입니다. 자세한 내용은 전체 토론을 참고하세요.

다음 Scala 코드는 필드 접근용 CQEngine 속성과 함께 간단한 클래스를 정의합니다:

```scala
class TestClass {
  private var _x1: Int = 0
  private var _x2: Int = 1

  def x1 = _x1
  def x2 = _x2

  def this(y1: Int, y2: Int) {
    this()
    this._x1 = y1
    this._x2 = y2
  }
}

object TestClass {
  def doSomething(x: Int, y: Int): Int = x * y

  final val X_1: Attribute[TestClass, Int] = new SimpleAttribute[TestClass,Int]("X_1") {
    def getValue(testClass: TestClass, queryOptions: QueryOptions): Int = testClass.x1
  }

  final val X_2: Attribute[TestClass, Int] = new SimpleAttribute[TestClass,Int]("X_2") {
    def getValue(testClass: TestClass, queryOptions: QueryOptions): Int = testClass.x2
  }
}
```

**문제**

다른 클래스에서 다음처럼 해당 속성에 인덱스를 추가하려고 하면:

```scala
val testClasses: IndexedCollection[TestClass] = new ConcurrentIndexedCollection[TestClass]()
testClasses.addIndex(NavigableIndex.onAttribute(TestClass.X_1))
```

컴파일러가 다음과 같은 오류를 낼 수 있습니다: _"Cannot resolve reference onAttribute with such signature"_
`TestClass.X_1`의 타입이 `Attribute[TestClass, Int]`(또는 Java에서 `Attribute<O, A>`)임에도 불구하고 발생할 수 있습니다.

또한 위 코드를 다음처럼 바꾸면:
```scala
testClasses.addIndex(NavigableIndex.onAttribute(TestClass.X_1()));
```

좀 더 자세한 컴파일 오류가 발생합니다: _"no instance(s) of type variable(s) A exist so that Object confirms to Comparable<A>"_.

**해결 방법**

위 오류는 Scala의 `Int`가 Java의 `Integer`와 동일하지 않다는 점을 보여줍니다.

하지만 Scala의 `Integer`는 Java의 `Integer`와 동일하므로, 해결 방법으로 `TestClass` companion object의 `X_1` 속성 정의를 다음과 같이 변경할 수 있습니다:

```scala
final val X_1: Attribute[TestClass, Integer] = new SimpleAttribute[TestClass, Integer]("X_1") {
  def getValue(testClass: TestClass, queryOptions: QueryOptions): Integer = testClass.x1
}
```
코드는 이후 정상적으로 컴파일 및 실행되어야 합니다.

### 대안 워크어라운드 ###

다른 사용자가 [언급](https://groups.google.com/d/msg/cqengine-discuss/PDodDlYBNOY/NUuWJ43lAQAJ)한 내용에 따르면, Scala가 Scala 타입 대신 Java 타입을 사용하도록 조정해 이 문제를 우회할 수도 있습니다. Scala 메인 클래스에 다음을 설정하세요:

```scala
type jLong = java.lang.Long
type jInt = java.lang.Integer
```

# Kotlin #

## Kotlin에서 CQEngine 속성 정의하기 ##

**문제**

`QueryFactory.attribute(Foo::bar)`를 사용해 속성을 생성할 때,
내부적으로 호출되는 `TypeResolver.resolveRawArguments`가 Kotlin이 생성한 함수 호출에서 타입 정보를 추출하지 못할 수 있습니다.

**해결 방법**

Kotlin의 inline helper 메서드를 사용하면 동일한 기능을 간단한 한 줄 형태로 얻을 수 있습니다:

```kotlin
inline fun <reified O, reified A> attribute(accessor: KProperty1<O, A>): FunctionalSimpleAttribute<O, A> {
    return FunctionalSimpleAttribute(O::class.java, A::class.java, accessor.javaClass.simpleName, SimpleFunction { accessor.get(it) })
}
```
그러면 다음과 같이 사용할 수 있습니다:
```kotlin
class Foo(
    val bar: Int
) {
    companion object {
        val BAR = attribute(Foo::bar)
    }
}
```
