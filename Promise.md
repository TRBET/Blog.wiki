# `Promise`  

### 一、异步编程的问题：代码逻辑不连续

页面主线程发起了一个耗时的任务，并将任务交给另外一个进程去处理，这时页面主线程会继续执行消息队列中的任务。等该进程处理完这个任务后，会将该任务添加到渲染进程的消息队列中，并排队等待循环系统的处理。排队结束之后，循环系统会取出消息队列中的任务进行处理，并触发相关的回调操作。这就是页面编程的一大特点：**异步回调**

```javascript
// 执行状态
function onResolve(response){console.log(response) }
function onReject(error){console.log(error) }
let xhr = new XMLHttpRequest()
xhr.ontimeout = function(e) { onReject(e)}
xhr.onerror = function(e) { onReject(e) }
xhr.onreadystatechange = function () { onResolve(xhr.response) }
// 设置请求类型，请求 URL，是否同步信息
let URL = 'https://time.geekbang.com'
xhr.open('Get', URL, true);
// 设置参数
xhr.timeout = 3000 // 设置 xhr 请求的超时时间
xhr.responseType = "text" // 设置响应返回的数据格式
xhr.setRequestHeader("X_TEST","time.geekbang")
// 发出请求
xhr.send();
```

上面这段代码可以正常输出结果，但是出现了五次回调。这么多的回调会导致代码的逻辑不连贯、不线性，非常不符合人的直觉，这就是异步回调影响到我们的编码方式。

### 二、封装异步代码，让处理流程变得线性

由于我们重点关注的是**输入内容（请求信息）和输出内容（回复信息）**，至于中间的异步请求过程，我们不想在代码里面体现太多，因为这会干扰核心的代码逻辑。

我们将 XMLHttpRequest 请求过程的代码封装起来了，重点关注输入数据和输出结果

- 首先，我们把输入的 HTTP 请求信息全部保存到一个request 的结构中，

```javascript
//makeRequest 用来构造 request 对象
function makeRequest(request_url) {
	let request = {
     method: 'Get',
     url: request_url,
     headers: '',
     body: '',
     credentials: false,
     sync: true,
     responseType: 'text',
     referrer: ''
    }
 return request
}
```

- 然后就可以封装请求过程了，这里我们将所有的请求细节封装进  ` XFetch`   函数，

```javascript
//[in] request，请求信息，请求头，延时值，返回类型等
//[out] resolve, 执行成功，回调该函数
//[out] reject 执行失败，回调该函数
function XFetch(request, resolve, reject) {
	let xhr = new XMLHttpRequest()
  xhr.ontimeout = function (e) { reject(e) }
  xhr.onerror = function (e) { reject(e) }
  xhr.onreadystatechange = function () {
  	if (xhr.status = 200)
   		resolve(xhr.response)
	}
 	xhr.open(request.method, URL, request.sync);
 	xhr.timeout = request.timeout;
 	xhr.responseType = request.responseType;
 	// 补充其他请求信息
 	//...
 	xhr.send();
}
```

- 这个  ` XFetch`   函数需要一个   `request`   作为输入，然后还需要两个回调函数   `resolve`   和  `reject` ，当请求成功时回调   `resolve` 函数，当请求出现问题时回调  ` reject` 函数。

```javascript
XFetch(makeRequest('https://time.geekbang.org'),
	function resolve(data) {
		console.log(data)
 	}, function reject(e) {
 		console.log(e)
	})
```

那么会出现新的问题：回调地狱。因为存在嵌套调用和任务的不确定性（每个任务都有两种可能的结果）

### 三、`	Promise`  ：消灭嵌套调用和多次错误处理

解决嵌套回调问题：

- 首先，`Promise`  实现了回调函数的延时绑定。回调函数的延时绑定在代码上体现的就是先创建  `Promise`  对象，通过构造函数  `executor`  来执行业务逻辑；创建好  `Promise`  对象之后，在使用  `.then`  来设置回调函数

  ```javascript
  function executor(resolve, reject) {
    resolve(100)
  }
  let x1 = new Promise(executor)
  function onResolve(value) {
    console.log(value)
  }
  x1.then(onResolve)
  ```

- 其次，需要将回调函数  `onResolve`  的返回值穿透到外层。因为我们需要根据该函数的传入的值来决定创建什么类型  `Promise`  任务，创建好的  `Promise`  对象需要返回到最外层，这样就可以摆脱嵌套循环了

  ```javascript
  function executor(resolve, reject) {
    resolve(100)
  }
  let x1 = new Promise(executor)
  function onResolve(value) {
    console.log(value)
    let x2 = new Promise((resolve, reject) => {
      resolve(value + 1)
    })
    console.log(x2)
    return x2
  }
  let x2 = x1.then(onResolve)
  console.log(x2)
  x2.then((value) => {
    console.log(value)
    console.log(x2)
  })
  ```

处理异常：

由于  `Promise`  对象的错误具有“冒泡的性质”，所以它会一直向后传递，直到被  `onResolve`  函数处理或者  `catch`  语句捕获为止，具备冒泡性质，所以就不需要在每个对象中单独去处理异常了，可以合并成一个

### 四、`Promise`  与微任务

```javascript
function executor(resolve, reject) {
  resolve(100)
}
let x1 = new Promise(executor)
function onResolve(value) {
  console.log(value)
}
x1.then(onResolve)
```

上面这段代码的执行顺序：

- 首先执行  `new Promise`  时，`Promise`  的构造函数会被执行
- 接下来，构造函数会调用  `executor`  函数，然后再该函数中执行  `resolve`  ，执行  `resolve`    函数，会触发  `.then`  设置的回调函数  `onResolve`  。因此是在  `resolve`  函数内部调用了  `onResolve`  。

