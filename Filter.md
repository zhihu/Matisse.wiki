You can apply multiply filters against some set of type:

```java
Matisse.from(MainActivity.this)
    ...
    .addFilter(Filter filter)
    .forResult(REQUEST_CODE_CHOOSE);
```

There is a filter implementation in the sample.