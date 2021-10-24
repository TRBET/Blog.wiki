# `async  await`

使用 `Promise` 来实现回调操作，使用 `Promise` 能很好地解决回调地狱的问题，但是这种方式充满了 `Promise` 的 `then()` 方法，如果处理流程比较复杂的话，那么整段代码将充斥着 `then`，语义化不明显，代码不能很好地表示执行流程。

**基于这个原因，`ES7` 引入了 `async/await`，这是 `JavaScript` 异步编程的一个重大改进，提供了在不阻塞主线程的情况下使用同步代码实现异步访问资源的能力，并且使得代码逻辑更加清晰**。

```javascript
async function foo() {
  try{
    let response1 = await fetch('https://www.geekbang.org')
    console.log('response1')
    console.log(response1)
    let response2 = await fetch('https://www.geekbang.org/test')
    console.log('response2')
    console.log(response2)
  }catch(err) {
    console.log(err)
  }
}
foo()
```

###  一、生成器  vs  协程

**生成器函数是一个带星号函数，而且是可以暂停执行和恢复执行的**。

```javascript
function* genDemo() {
  console.log("开始执行第一段")
  yield 'generator 2'
  
  console.log("开始执行第二段")
  yield 'generator 2'
  
  console.log("开始执行第三段")
  yield 'generator 2'
  
  console.log("执行结束")
  return 'generator 2'
}
console.log("main 0")
let gen = genDemo()
console.log(gen.next().value)
console.log("main 1")
console.log(gen.next().value)
console.log("main 2")
console.log(gen.next().value)
console.log("main 3")
console.log(gen.next().value)
console.log("main 4")
```

执行上面这段代码，观察输出结果，你会发现函数 genDemo 并不是一次执行完的，全局代码和 genDemo 函数交替执行。其实这就是生成器函数的特性，可以暂停执行，也可以恢复执行。

生成器函数的具体使用方式：

1. 在生成器函数内部执行一段代码，如果遇到 yield 关键字，那么 JavaScript 引擎将返回关键字后面的内容给外部，并暂停该函数的执行。

2. 外部函数可以通过 next 方法恢复函数的执行。

**协程是一种比线程更加轻量级的存在**。

你可以把协程看成是跑在线程上的任务，一个线程上可以存在多个协程，但是在线程上同时只能执行一个协程，比如当前执行的是 A 协程，要启动 B 协程，那么 A 协程就需要将主线程的控制权交给 B 协程，这就体现在 A 协程暂停执行，B 协程恢复执行；同样，也可以从 B 协程中启动 A 协程。通常，**如果从 A 协程启动 B 协程，我们就把 A 协程称为B 协程的父协程**。

协程的四点规则：

1. 通过调用生成器函数 genDemo 来创建一个协程 gen，创建之后，gen 协程并没有立即执行。

2. 要让 gen 协程执行，需要通过调用 gen.next。

3. 当协程正在执行的时候，可以通过 yield 关键字来暂停 gen 协程的执行，并返回主要信息给父协程。

4. 如果协程在执行期间，遇到了 return 关键字，那么 JavaScript 引擎会结束当前协程，并将 return 后面的内容返回给父协程。

**生成器就是协程的一种实现方式**

用生成器和  `Promise`  来改造开头的代码：

```javascript
//foo 函数
function* foo() {
	let response1 = yield fetch('https://www.geekbang.org')
	console.log('response1')
	console.log(response1)
	let response2 = yield fetch('https://www.geekbang.org/test')
	console.log('response2')
	console.log(response2)
}

// 执行 foo 函数的代码
let gen = foo()
function getGenPromise(gen) {
  return gen.next().value
}
getGenPromise(gen).then((response) => {
	console.log('response1')
	console.log(response)
	return getGenPromise(gen)
}).then((response) => {
	console.log('response2')
	console.log(response)
})
```

从图中可以看到，foo 函数是一个生成器函数，在 foo 函数里面实现了用同步代码形式来实现异步操作；但是在 foo 函数外部，我们还需要写一段执行 foo 函数的代码

### 二、`async  await`

#### 1、`async`

`async`   是一个通过**异步执行**并**隐式返回 Promise** 作为结果的函数。

`async`   修饰的函数可以隐式的返回一个  `Promise`  对象，虽然返回的不是，但是可以隐士的包装成，打印函数的返回结果是，显示的是  `Promise`  对象

#### 2、`await` 

```javascript
async function foo() {
	console.log(1)
	let a = await 100
	console.log(a)
	console.log(2)
}
console.log(0)
foo()
console.log(3)
```

执行流程:

- 首先，执行console.log(0)这个语句，打印出来 0。紧接着就是执行 foo 函数，由于 foo 函数是被 async 标记过的，所以当进入该函数的时候，JavaScript 引擎会保存当前的调用栈等信息，然后执行 foo 函数中的console.log(1)语句，并打印出 1。

- 接下来就执行到 foo 函数中的await 100这个语句了，这里是我们分析的重点，因为在执行await 100这个语句时，JavaScript 引擎在背后为我们默默做了太多的事情，那么下面我们就把这个语句拆开，来看看 JavaScript 到底都做了哪些事情.

  + 当执行到await 100时，会默认创建一个 Promise 对象，代码如下所示：

    ```javascript
    let promise_ = new Promise((resolve,reject){
    	resolve(100)
    })
    ```

- + 在这个 promise_ 对象创建的过程中，我们可以看到在 executor 函数中调用了 resolve 函数，JavaScript 引擎会将该任务提交给微任务队列。
  + 然后 JavaScript 引擎会暂停当前协程的执行，将主线程的控制权转交给父协程执行，同时会将 promise_ 对象返回给父协程。
  + 主线程的控制权已经交给父协程了，这时候父协程要做的一件事是调用 promise_.then 来监控 promise 状态的改变。
  + 接下来继续执行父协程的流程，这里我们执行console.log(3)，并打印出来 3。随后父协程将执行结束，在结束之前，会进入微任务的检查点，然后执行微任务队列，微任务队列中有resolve(100)的任务等待执行，执行到这里的时候，会触发 promise_.then 中的回调函数,

- 该回调函数被激活以后，会将主线程的控制权交给 foo 函数的协程，并同时将 value 值传给该协程。

- foo 协程激活之后，会把刚才的 value 值赋给了变量 a，然后 foo 协程继续执行后续语句，执行完成之后，将控制权归还给父协程。

以上就是 await/async 的执行流程。正是因为 async 和 await 在背后为我们做了大量的工

作，所以我们才能用同步的方式写出异步代码来。