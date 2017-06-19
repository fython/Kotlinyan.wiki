## 快速获得 Service

例如：

Java:
```java
InputMethodManager imm = (InputMethodManager) context.getSystemService(Context.INPUT_METHOD_SERVICE);
```

Kotlinyan:
```kotlin
val imm = context.inputMethodManager
```
或者
```kotlin
val imm = context.services[Context.INPUT_METHOD_SERVICE]
```