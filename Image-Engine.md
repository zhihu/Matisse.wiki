## Built-in Image Engines
There are two built-in image engines:
- GlideEngine
- PicassoEngine

Use any image engine like this:

```java
Matisse.from(MainActivity.this)
    ...
    .imageEngine(new GlideEngine() | new PicassoEngine());
    .forResult(REQUEST_CODE_CHOOSE);
```
Proguard rules are listed in the README.

## Custom Image Engine
Implement `ImageEngine` to create your own image engine.