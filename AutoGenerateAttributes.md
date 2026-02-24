CQEngine는 속성을 자동 생성하는 두 가지 방법을 제공합니다: **바이트코드** 또는 **소스 코드**.



# AttributeBytecodeGenerator #

다음 예제는 [AttributeBytecodeGenerator](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/codegen/AttributeBytecodeGenerator.html)를 사용해 속성 바이트코드를 자동으로 생성한 뒤, 런타임 쿼리에서 생성된 속성을 사용하는 방법을 보여줍니다.

```java
package com.googlecode.cqengine.examples.codegen;

import com.googlecode.cqengine.ConcurrentIndexedCollection;
import com.googlecode.cqengine.IndexedCollection;
import com.googlecode.cqengine.attribute.SimpleAttribute;
import com.googlecode.cqengine.codegen.AttributeBytecodeGenerator;
import com.googlecode.cqengine.resultset.ResultSet;
import com.googlecode.cqengine.testutil.Car;
import com.googlecode.cqengine.testutil.CarFactory;
import static com.googlecode.cqengine.query.QueryFactory.equal;

/**
 * Demonstrates how to auto-generate bytecode for CQEngine attributes which access fields in a given class, which
 * can then be used directly at runtime.
 *
 * @author Niall Gallagher
 */
public class GenerateAttributeByteCode {

    public static void main(String[] args) throws Exception {
        // Generate an attribute from bytecode to read the Car.model field...
        Class<? extends SimpleAttribute<Car, String>> carModelAttributeClass = AttributeBytecodeGenerator.generateSimpleAttributeForField(Car.class, String.class, "model", "model");
        SimpleAttribute<Car, String> MODEL = carModelAttributeClass.newInstance();

        // Create a collection of 10 Car objects (Ford Focus, Honda Civic etc.)...
        IndexedCollection<Car> cars = new ConcurrentIndexedCollection<Car>();
        cars.addAll(CarFactory.createCollectionOfCars(10));

        // Retrieve the cars whose Car.model field is "Civic" (i.e. the Honda Civic)...
        ResultSet<Car> results = cars.retrieve(equal(MODEL, "Civic"));
        for (Car car : results) {
            System.out.println(car);
        }
        // ..prints:
        // Car{carId=3, manufacturer='Honda', model='Civic', color=WHITE, doors=5, price=4000.0, features=[grade b]}
    }
}
```

# AttributeSourceGenerator #
CQEngine는 [AttributeSourceGenerator](http://htmlpreview.github.io/?http://raw.githubusercontent.com/npgall/cqengine/master/documentation/javadoc/apidocs/com/googlecode/cqengine/codegen/AttributeSourceGenerator.html)도 제공합니다. 이 생성기는 대상 클래스를 입력받아, 그 클래스의 필드에 접근하는 CQEngine 속성의 소스 코드를 자동으로 생성할 수 있습니다.

속성 소스 코드는 대상 클래스에 복사하여 붙여넣기하기 위한 용도로 생성할 수도 있고, 별도의 companion 클래스에 생성할 수도 있습니다.

아래 예제는 `Car` 클래스에 대한 속성을 생성합니다. 일부 필드는 기본형이고, 다른 필드는 객체, 배열 또는 리스트입니다. 필드의 타입에 따라 AttributesGenerator가 생성하는 속성 타입이 결정됩니다. 또한 AttributesGenerator는 각 속성에 대해 소스 코드에 주석을 생성하며, 각 필드의 null 허용 여부에 따라 성능을 어떻게 튜닝할 수 있는지 안내합니다.
```java
public class Car {
    final int carId;
    final String manufacturer;
    final String model;
    final double[] prices;
    final String[] extras;
    final List<String> features;

    public Car(int carId, String manufacturer, String model, double[] prices, String[] extras, List<String> features) {
        this.carId = carId;
        this.manufacturer = manufacturer;
        this.model = model;
        this.prices = prices;
        this.extras = extras;
        this.features = features;
    }
}
```

## 옵션 1: 복사 & 붙여넣기용 속성만 생성 ##
사용법:
```java
package com.googlecode.cqengine.examples.codegen;
import com.googlecode.cqengine.codegen.AttributeSourceGenerator;

public class GenerateAttributesForCopyPaste {
    public static void main(String[] args) {
        System.out.println(AttributeSourceGenerator.generateAttributesForPastingIntoTargetClass(Car.class));
    }
}
```
Car 클래스에 직접 복사해 붙여넣을 수 있는 속성 소스 코드를 출력합니다.
```java
    /**
     * CQEngine attribute for accessing field {@code Car.carId}.
     */
    public static final Attribute<Car, Integer> CAR_ID = new SimpleAttribute<Car, Integer>("CAR_ID") {
        public Integer getValue(Car car, QueryOptions queryOptions) { return car.carId; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.manufacturer}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this SimpleNullableAttribute with a SimpleAttribute
    public static final Attribute<Car, String> MANUFACTURER = new SimpleNullableAttribute<Car, String>("MANUFACTURER") {
        public String getValue(Car car, QueryOptions queryOptions) { return car.manufacturer; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.model}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this SimpleNullableAttribute with a SimpleAttribute
    public static final Attribute<Car, String> MODEL = new SimpleNullableAttribute<Car, String>("MODEL") {
        public String getValue(Car car, QueryOptions queryOptions) { return car.model; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.prices}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, Double> PRICES = new MultiValueNullableAttribute<Car, Double>("PRICES", false) {
        public Iterable<Double> getNullableValues(final Car car, QueryOptions queryOptions) {
            return new AbstractList<Double>() {
                public Double get(int i) { return car.prices[i]; }
                public int size() { return car.prices.length; }
            };
        }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.extras}.
     */
    // Note: For best performance:
    // - if the array cannot contain null elements change true to false in the following constructor, or
    // - if the array cannot contain null elements AND the field itself cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, String> EXTRAS = new MultiValueNullableAttribute<Car, String>("EXTRAS", true) {
        public Iterable<String> getNullableValues(Car car, QueryOptions queryOptions) { return Arrays.asList(car.extras); }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.features}.
     */
    // Note: For best performance:
    // - if the list cannot contain null elements change true to false in the following constructor, or
    // - if the list cannot contain null elements AND the field itself cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, String> FEATURES = new MultiValueNullableAttribute<Car, String>("FEATURES", true) {
        public Iterable<String> getNullableValues(Car car, QueryOptions queryOptions) { return car.features; }
    };
```

## 옵션 2: companion 클래스 생성 ##
사용법:
```java
package com.googlecode.cqengine.examples.codegen;
import com.googlecode.cqengine.codegen.AttributeSourceGenerator;

public class GenerateSeparateAttributesClass {

    public static void main(String[] args) {
        System.out.println(AttributeSourceGenerator.generateSeparateAttributesClass(Car.class, Car.class.getPackage()));
    }
}
```
생성된 속성이 포함된 companion 클래스의 소스 코드를 출력합니다.
```java
package com.googlecode.cqengine.examples.codegen;

import com.googlecode.cqengine.attribute.*;
import com.googlecode.cqengine.query.option.QueryOptions;
import java.util.*;
import com.googlecode.cqengine.examples.codegen.Car;

/**
 * CQEngine attributes for accessing fields in class {@code com.googlecode.cqengine.examples.codegen.Car}.
 * <p/>.
 * Auto-generated by CQEngine's {@code AttributeSourceGenerator}.
 */
public class CQCar {

    /**
     * CQEngine attribute for accessing field {@code Car.carId}.
     */
    public static final Attribute<Car, Integer> CAR_ID = new SimpleAttribute<Car, Integer>("CAR_ID") {
        public Integer getValue(Car car, QueryOptions queryOptions) { return car.carId; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.manufacturer}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this SimpleNullableAttribute with a SimpleAttribute
    public static final Attribute<Car, String> MANUFACTURER = new SimpleNullableAttribute<Car, String>("MANUFACTURER") {
        public String getValue(Car car, QueryOptions queryOptions) { return car.manufacturer; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.model}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this SimpleNullableAttribute with a SimpleAttribute
    public static final Attribute<Car, String> MODEL = new SimpleNullableAttribute<Car, String>("MODEL") {
        public String getValue(Car car, QueryOptions queryOptions) { return car.model; }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.prices}.
     */
    // Note: For best performance:
    // - if this field cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, Double> PRICES = new MultiValueNullableAttribute<Car, Double>("PRICES", false) {
        public Iterable<Double> getNullableValues(final Car car, QueryOptions queryOptions) {
            return new AbstractList<Double>() {
                public Double get(int i) { return car.prices[i]; }
                public int size() { return car.prices.length; }
            };
        }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.extras}.
     */
    // Note: For best performance:
    // - if the array cannot contain null elements change true to false in the following constructor, or
    // - if the array cannot contain null elements AND the field itself cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, String> EXTRAS = new MultiValueNullableAttribute<Car, String>("EXTRAS", true) {
        public Iterable<String> getNullableValues(Car car, QueryOptions queryOptions) { return Arrays.asList(car.extras); }
    };

    /**
     * CQEngine attribute for accessing field {@code Car.features}.
     */
    // Note: For best performance:
    // - if the list cannot contain null elements change true to false in the following constructor, or
    // - if the list cannot contain null elements AND the field itself cannot be null, replace this
    //   MultiValueNullableAttribute with a MultiValueAttribute (and change getNullableValues() to getValues())
    public static final Attribute<Car, String> FEATURES = new MultiValueNullableAttribute<Car, String>("FEATURES", true) {
        public Iterable<String> getNullableValues(Car car, QueryOptions queryOptions) { return car.features; }
    };
}
```
