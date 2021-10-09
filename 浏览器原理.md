# `this`

### 一、 什么是  `this` ?

- 执行上下文中包含了变量环境，词法环境，外部环境，还有一个  `this`；

- 执行上下文分为三种，那么  `this`  也有三种：全局执行上下文中的  `this`  ，函数中的  `this`  ，`eval`  中的  `this`  

#### 全局执行上下文中的  `this`  

全局执行上下文中的  `this`  是指向  `window`  对象

#### 函数执行上下文中的  `this`

```javascript
function foo() {
  console.log(this);
}
foo()
```

- 以上代码打印出来也是  `window`  ，这说明在默认情况下调用一个函数，其执行上下文中的  `this`  也是指向  `window`  对象的

#### 通过以下方式来设置函数执行上下文中的  `this`  值：

**1. 通过函数  `call `  方法设置**

```javascript
let bar = {
  myName: "yjw",
  test1: 1
}
function foo() {
  this.myName = "TRBET"
}
foo.call(bar)
console.log(bar)
console.log(myName)
```

并没有直接调用  `foo`  函数，而是调用了  `foo`  的  `call`  方法，并将 `bar`  对象作为  `call`  方法的参数，参数就是函数中的  `this`  指向

**2. 通过对象调用方法设置**

```javascript
var myObj = {
  name: "YJW"
  showThis: function() {
    console.log(this)
  }
}
myObj.showThis()
```

输出是  `myObj`

使用对象来调用其中的方法，该方法的  `this`  指向该对象

```javascript
var myObj = {
  name: "YJW"
  showThis: function() {
    this.name = "TRBET"
    console.log(this)
  }
}
var foo = myObj.showThis
foo()
```

这段代码的  `this`  又指向了  `window`  对象

- 在全局环境中调用一个函数，函数内部的  `this`  指向是  `window`  
- 通过对象来调用其内部的一个方法，该方法的执行上下文中的  `this`  指向对象本身

**3. 通过构造函数中设置**

```javascript
function CreateObj() {
  this.name = "yjw"
}
var myObj = new CreateObj()
```

执行  `new CreateObj()  `  的时候，引擎做了以下四件事：

- 首先创建一个空对象  `tempObj`
- 接着调用  `CreateObj.call`  方法，并将创建的对象  `tempObj`作为  `call`  方法的参数
- 然后执行  `CreateObj`  函数，此时  `CreateObj`  函数执行上下文中的  `this`  就指向了  `tempObj`
- 最后返回  `tempObj ` 对象



### 二、 `this`  的设计缺陷以及应对方案

#### 1. 嵌套函数中的  `this`  不会从外层函数中继承

```javascript
var myObj = {
  name: "YJW"
  showThis: function() {
    console.log(this)
    function bar() {
      console.log(this)
    }
    bar()
  }
}
myObj.showThis()
```

`bar`  函数中的  `this`  指向的是全局  `window`  对象，而函数  `showThis`  中的指向  `myObj`  对象

解决方法：

- 在外层函数中保存当前的  `this`    

```javascript
var myObj = {
  name: "YJW"
  showThis: function() {
    console.log(this)
    var _this = this;
    function bar() {
      _this.name = "TRBET"
    }
    bar()
  }
}
myObj.showThis()
console.log(myObj.name)
console.log(window.name)
```

最终  `myName`  中的  `name`  为  `TRBET`

- 也可以用箭头函数

```javascript
var myObj = {
  name: "YJW"
  showThis: function() {
    console.log(this)
    var bar = () => {
      this.name = "TRBET"
      console.log(this)
    }
    bar()
  }
}
myObj.showThis()
console.log(myObj.name)
console.log(window.name)
```

`bar`  函数中的  `this`  指向的是  `myObj`  对象

这是因为箭头函数不会创建其自身的执行上下文，所以箭头函数的  `this`  取决于他外部的函数

#### 2. 普通函数中的  `this`  在非严格模式下指向全局对象 `window` 

