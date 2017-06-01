ColorExtensions 提供了颜色数值相关的计算方法。

## 扩展方法

### 获取颜色中间值

- `Int.applyToMiddleColor(curColor: Int, factor: Float) : Int`

与另一个颜色混合，可调节透明度。

### 更改颜色透明度

- ` Int.applyColorAlpha(alphaPercent: Float) : Int`

更改当前颜色的透明度

### 根据内容生成 Material 色

- `Any.generateRandomColor()`

根据对象的 hashCode 随机生成一个 Material 色。