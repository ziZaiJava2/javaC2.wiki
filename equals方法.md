### `==`和`equals`

### `equals`方法要满足的约定

* 自反性： `x.equals(x)`
* 对称性: 对于非`null`值，`x.equals(y)`, `y.equals(x)`
* 传递性： `x.equals(y)`, `y.equals(z)`, `x.equals(z)`
* 一致性：多次调用`x.equals(y)`
* `x.equals(null)`

### `equals`方法和`hashCode`方法

