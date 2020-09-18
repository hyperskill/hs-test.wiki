### About

The testing library provides a powerful tool to test JSON objects based on static `expect` method described in the [Presentation error section](https://github.com/hyperskill/hs-test/wiki/Presentation-error). To test JSON, you need to write `expect(string).asJosn().check(template)`

### Creating templates


### Building template for an object

To test the following JSON object:
```
{
    "date": "2019-10-11",
    "time": "20:11",
    "cost": 12.32,
    "pic": "qwe.png"
}
```

You can use the following template:
```
isObject()
    .value("date", compile("\\d{4}-\\d{2}-\\d{2}"))
    .value("time", compile("\\d{2}:\\d{2}"))
    .value("cost", isNumber())
    .value("pic", isString(s -> s.endsWith(".png"))
```

### Building template for an array

`isArray(...)` returns `JsonArrayBuilder` and can be configured using `.item(...)` methods described below.

Available methods to create JSON object template:
1. `isArray()` without configuration matches an empty array
2. `isArray(int length)` matches an array of `length` elements
3. `isArray(JsonBaseBuilder itemsTemplate)` matches an array whose elements match `itemsTemplate`. Example: `isArray(isInteger())` matches an array of any integers, `isArray(any())` matches any array.
4. `isArray(int length, JsonBaseBuilder itemsTemplate)` matches an array of `length` elements and all of them should match `itemsTemplate`
5. `isArray(int... values)` matches an array of `values`
6. `isArray(double... values)` same as 5
7. `isArray(boolean... values)` same as 5
8. `isArray(String... values)` same as 5
9. `isArray(ArrayLengthChecker lengthChecker)` matches an array whose length matches `lengthChecker`. For example `isArray(len -> len < 10)` matches an array with less than 10 elements.
10. `isArray(ArrayLengthChecker lengthChecker, JsonBaseBuilder itemsTemplate)` matches an array whose length matches `lengthChecker` and items match `itemsTemplate` template.

Available methods to configure JSON object template:
1. `.item(int value)` matches array whose next element is equal to `value`
2. `.item(double value)` same as 1
3. `.item(boolean value)` same as 1
4. `.item(String value)` same as 1
5. `.item(Pattern regex)` matches array whose next element is a string that matches pattern `regex`.
7. `.item(JsonBaseBuilder value) `matches array whose next element matches template `value`. Example: `.item(isInteger())` matches any integer item, `.item(any())` matches any item.
8. `.anyOtherItems()` in case you allow any other values in a JSON object besides those that you have already configured. After calling this method you can't configure other values so this method should be last to call.

To test the following JSON array:
```
[
    {
        "num": 12,
        "why": "flew high"
    },
    {
        "number": 23,
        "reason": "flew fast"
    },
    45,
    null,
    false
]
```

You can use the following template:
```
isArray()
    .item(isObject()
        .value("num", isInteger(i -> i == 12 || i == 13))
        .value(compile("..y"), "flew high"))
    .item(isObject()
        .value("number", 23)
        .value("reason", "flew fast"))
    .item(45)
    .anyOtherItems())
```

### Checking integers