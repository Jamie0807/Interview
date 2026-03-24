# 前端高频考点 · 问题与答案

> 来源：`前端/前端面试高频考点题.pdf` 及工作区所有面试资料  
> 共覆盖 **JavaScript 基础、浏览器原理、性能优化、框架、网络协议、数据结构与算法、设计模式** 等七大核心模块

---

## 目录

1. [JavaScript 基础](#1-javascript-基础)
2. [浏览器原理](#2-浏览器原理)
3. [安全](#3-安全)
4. [性能优化](#4-性能优化)
5. [工程化（Webpack）](#5-工程化webpack)
6. [Virtual DOM 与前端路由](#6-virtual-dom-与前端路由)
7. [Vue 高频考点](#7-vue-高频考点)
8. [React 高频考点](#8-react-高频考点)
9. [网络协议（TCP/UDP/HTTP）](#9-网络协议tcpudphttp)
10. [设计模式](#10-设计模式)
11. [数据结构与算法](#11-数据结构与算法)

---

## 1. JavaScript 基础

### 1.1 typeof 与 instanceof 的区别？

**typeof** 能判断的类型：

| 值 | 返回 |
|---|---|
| `undefined` | `"undefined"` |
| `null` | ⚠️ `"object"`（历史 Bug） |
| `boolean` | `"boolean"` |
| `number` | `"number"` |
| `string` | `"string"` |
| `symbol` | `"symbol"` |
| `function` | `"function"` |
| 对象/数组 | `"object"` |

```js
typeof null       // "object"  ← 特殊记忆
typeof undefined  // "undefined"
typeof []         // "object"
typeof {}         // "object"
```

**instanceof** 通过原型链判断对象类型：

```js
[] instanceof Array    // true
{} instanceof Object   // true
```

**手写 instanceof：**

```js
function myInstanceof(left, right) {
  let proto = Object.getPrototypeOf(left);        // 获取对象的原型
  const prototype = right.prototype;
  while (true) {
    if (!proto) return false;
    if (proto === prototype) return true;
    proto = Object.getPrototypeOf(proto);         // 继续向上查找
  }
}
```

> 📌 **面试要点：** typeof null === "object" 是历史 Bug；instanceof 无法判断基本类型。

---

### 1.2 类型转换规则

类型转换主要发生在三种场景：

**1. 转 Boolean**
- `false`：`0 / -0 / NaN / "" / null / undefined`
- 其余均为 `true`（包括空对象 `{}`、空数组 `[]`）

**2. 对象转基本类型 `ToPrimitive`**
- 优先调用 `Symbol.toPrimitive(hint)`
- 无则 `hint = "number"` 时调 `valueOf()` → `toString()`
- `hint = "string"` 时调 `toString()` → `valueOf()`

**3. == 运算时的隐式转换**
- `null == undefined` → `true`
- `string == number` → string 转 number
- `boolean == 其他` → boolean 先转 number
- `object == string/number` → 对象调 ToPrimitive

```js
'1' == 1            // true
null == undefined   // true
null == 0           // false
[] == false         // true
[] == ![]           // true  ← 经典陷阱
```

---

### 1.3 this 绑定的四条规则？

| 规则 | 场景 | this 指向 |
|---|---|---|
| 默认绑定 | `foo()` 独立调用 | 严格模式 `undefined`；非严格 `window` |
| 隐式绑定 | `obj.foo()` | `obj` |
| new 绑定 | `new Foo()` | 新创建的实例 |
| 显式绑定 | `call/apply/bind` | 第一个参数 |

> ⚠️ **箭头函数没有自己的 this**，继承外层词法作用域的 this，且无法被 call/apply/bind 改变。

---

### 1.4 闭包是什么？常见应用场景？

**定义：** 函数 A 内部有函数 B，B 可以访问 A 中的变量，B 就是闭包。

```js
function A() {
  let a = 1;
  function B() {
    console.log(a);   // 访问 A 的变量 a
  }
  return B;
}
```

**经典问题：循环中的闭包**

```js
// 错误：所有定时器都打印 6
for (var i = 1; i <= 5; i++) {
  setTimeout(() => console.log(i), i * 1000);
}

// 解法 1：使用 IIFE
for (var i = 1; i <= 5; i++) {
  (function(j) {
    setTimeout(() => console.log(j), j * 1000);
  })(i);
}

// 解法 2：使用 let（块级作用域）
for (let i = 1; i <= 5; i++) {
  setTimeout(() => console.log(i), i * 1000);
}
```

**常见应用：**
- 防抖/节流
- 模块化封装私有变量
- 函数柯里化

---

### 1.5 深拷贝与浅拷贝的区别？如何实现深拷贝？

| | 浅拷贝 | 深拷贝 |
|---|---|---|
| 嵌套对象 | 拷贝引用 | 递归拷贝值 |
| 常用方式 | `Object.assign()` / `...` | `JSON.parse(JSON.stringify())` |

**`JSON.parse(JSON.stringify())` 的局限：**
- 忽略 `undefined`、`Symbol`、`Function`
- 不能处理循环引用
- 不能拷贝 `RegExp`、`Date` 等特殊对象

**手写深拷贝（支持循环引用）：**

```js
function deepClone(obj, map = new WeakMap()) {
  if (!obj || typeof obj !== 'object') return obj;
  if (map.has(obj)) return map.get(obj);        // 处理循环引用

  let clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);

  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepClone(obj[key], map);
    }
  }
  return clone;
}
```

---

### 1.6 原型链是什么？

每个对象都有 `__proto__` 属性指向其原型，原型也有 `__proto__`，层层向上直到 `null`，这条链就是原型链。

```
实例 → 构造函数.prototype → Object.prototype → null
```

**关键结论：**
- `Object` 是所有对象的祖先
- `Function` 是所有函数的祖先
- `Function.__proto__ === Function.prototype`（自引用）

---

### 1.7 var / let / const 的区别？

| | var | let | const |
|---|---|---|---|
| 作用域 | 函数级 | 块级 | 块级 |
| 变量提升 | ✅ 提升并初始化为 undefined | ✅ 提升但不初始化（TDZ） | ✅ 提升但不初始化（TDZ） |
| 重复声明 | ✅ 允许 | ❌ 不允许 | ❌ 不允许 |
| 挂载 window | ✅ | ❌ | ❌ |
| 重新赋值 | ✅ | ✅ | ❌ |

> **TDZ（暂时性死区）：** 从作用域顶部到 `let/const` 声明之前，访问该变量会抛 `ReferenceError`。

**变量提升优先级：**
```js
console.log(fn)  // function fn(){}   ← 函数声明优先于变量声明
var fn = 'xxx'
function fn() {}
```

---

### 1.8 继承的几种方式？

**1. 组合继承（最常见）**
```js
function Parent(name) {
  this.name = name;
}
Parent.prototype.getName = function() { return this.name; };

function Child(name, age) {
  Parent.call(this, name);   // 继承属性
  this.age = age;
}
Child.prototype = new Parent();   // 继承方法（缺点：调用了两次 Parent）
```

**2. 寄生组合继承（最优，ES5 推荐）**
```js
Child.prototype = Object.create(Parent.prototype);
Child.prototype.constructor = Child;
```

**3. ES6 Class**
```js
class Child extends Parent {
  constructor(name, age) {
    super(name);      // 必须先调用 super
    this.age = age;
  }
}
```

---

### 1.9 模块化发展历史

| 规范 | 特点 | 代表 |
|---|---|---|
| IIFE | 利用函数作用域封装 | 早期 jQuery |
| AMD | 异步加载，依赖前置 | RequireJS |
| CMD | 异步加载，依赖就近 | SeaJS |
| CommonJS | **同步加载**，值的拷贝 | Node.js |
| ESM | **静态分析**，值的引用，支持 Tree Shaking | 浏览器/现代打包工具 |

```js
// CommonJS
const { a } = require('./module');   // 值的拷贝，运行时确定

// ESM
import { a } from './module';        // 值的引用，编译时确定
```

---

### 1.10 Promise 原理与手写实现

**三种状态：** `PENDING` → `RESOLVED` 或 `REJECTED`（不可逆）

```js
const PENDING = 'pending';
const RESOLVED = 'resolved';
const REJECTED = 'rejected';

function MyPromise(fn) {
  const that = this;
  that.state = PENDING;
  that.value = null;
  that.resolvedCallbacks = [];
  that.rejectedCallbacks = [];

  function resolve(value) {
    if (that.state === PENDING) {
      that.state = RESOLVED;
      that.value = value;
      that.resolvedCallbacks.forEach(cb => cb(value));
    }
  }

  function reject(value) {
    if (that.state === PENDING) {
      that.state = REJECTED;
      that.value = value;
      that.rejectedCallbacks.forEach(cb => cb(value));
    }
  }

  try {
    fn(resolve, reject);
  } catch (e) {
    reject(e);
  }
}

MyPromise.prototype.then = function(onFulfilled, onRejected) {
  const that = this;
  onFulfilled = typeof onFulfilled === 'function' ? onFulfilled : v => v;
  onRejected = typeof onRejected === 'function' ? onRejected : r => { throw r; };

  if (that.state === PENDING) {
    that.resolvedCallbacks.push(onFulfilled);
    that.rejectedCallbacks.push(onRejected);
  }
  if (that.state === RESOLVED) onFulfilled(that.value);
  if (that.state === REJECTED) onRejected(that.value);
};
```

---

### 1.11 Event Loop（事件循环）

**浏览器执行顺序：**
```
同步代码 → 微任务队列（清空） → 宏任务（取一个） → 微任务（清空） → ...
```

| 微任务（Microtask） | 宏任务（Macrotask） |
|---|---|
| `Promise.then` | `setTimeout` |
| `MutationObserver` | `setInterval` |
| `queueMicrotask` | `setImmediate`（Node） |
| `process.nextTick`（Node，优先级最高） | I/O、UI 渲染 |

```js
console.log('1');                              // 同步
setTimeout(() => console.log('2'), 0);         // 宏任务
Promise.resolve().then(() => console.log('3')); // 微任务
console.log('4');                              // 同步

// 输出顺序：1 → 4 → 3 → 2
```

**Node.js 事件循环六个阶段：**
`timers` → `I/O callbacks` → `idle/prepare` → `poll` → `check(setImmediate)` → `close callbacks`

---

### 1.12 手写 call / apply / bind

```js
// call
Function.prototype.myCall = function(context, ...args) {
  context = context || window;
  context.fn = this;
  const result = context.fn(...args);
  delete context.fn;
  return result;
};

// apply
Function.prototype.myApply = function(context, args = []) {
  context = context || window;
  context.fn = this;
  const result = context.fn(...args);
  delete context.fn;
  return result;
};

// bind（支持 new 调用）
Function.prototype.myBind = function(context, ...bindArgs) {
  const fn = this;
  function F(...callArgs) {
    // 如果通过 new 调用，this 指向新实例
    return fn.apply(this instanceof F ? this : context, [...bindArgs, ...callArgs]);
  }
  F.prototype = Object.create(fn.prototype);
  return F;
};
```

---

### 1.13 手写 new 操作符

```js
function myNew(Constructor, ...args) {
  // 1. 创建新对象，原型指向构造函数 prototype
  const obj = Object.create(Constructor.prototype);
  // 2. 执行构造函数，绑定 this
  const result = Constructor.apply(obj, args);
  // 3. 如果构造函数返回对象则返回该对象，否则返回新建的 obj
  return result instanceof Object ? result : obj;
}
```

---

### 1.14 0.1 + 0.2 !== 0.3 的原因与解决方案

**原因：** IEEE 754 64 位双精度浮点数，0.1 和 0.2 的二进制是无限循环小数，存储时截断造成精度丢失。

```js
0.1 + 0.2 === 0.3   // false
0.1 + 0.2           // 0.30000000000000004
```

**解决方案：**
```js
// 方案 1：toFixed + parseFloat
parseFloat((0.1 + 0.2).toFixed(10)) === 0.3  // true

// 方案 2：整数运算
(0.1 * 10 + 0.2 * 10) / 10 === 0.3  // true

// 方案 3：误差比较
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON  // true
```

---

### 1.15 事件机制（捕获、冒泡、委托）

**事件流三阶段：**
```
捕获阶段（window → document → ... → target）
→ 目标阶段
→ 冒泡阶段（target → ... → document → window）
```

```js
// addEventListener 第三个参数
element.addEventListener('click', handler, true);   // 捕获阶段触发
element.addEventListener('click', handler, false);  // 冒泡阶段触发（默认）
```

**事件委托：**
```js
// 不给每个 <li> 绑定事件，而是委托给父节点
document.querySelector('ul').addEventListener('click', e => {
  if (e.target.tagName === 'LI') {
    console.log(e.target.innerText);
  }
});
```

> `stopPropagation` 阻止冒泡；`stopImmediatePropagation` 阻止其他同类事件；`preventDefault` 阻止默认行为。

---

### 1.16 跨域的解决方案

| 方案 | 原理 | 限制 |
|---|---|---|
| JSONP | `<script>` 标签无跨域限制 + 回调函数 | 仅 GET，需服务端配合 |
| CORS | 服务端设置 `Access-Control-Allow-Origin` | 简单请求直接过；复杂请求先发 OPTIONS 预检 |
| `document.domain` | 设置同一主域 | 仅适用于主域相同的子域 |
| `postMessage` | 跨窗口/iframe 通信 | 双方都需监听 |
| 代理服务器 | 同源请求转发 | 需要中间层 |

---

### 1.17 存储（Cookie / LocalStorage / SessionStorage / IndexDB）

| | Cookie | LocalStorage | SessionStorage | IndexDB |
|---|---|---|---|---|
| 大小 | 4KB | 5MB | 5MB | 无限制 |
| 失效时间 | 可设置 | 永久 | 标签页关闭 | 永久 |
| 随请求发送 | ✅ | ❌ | ❌ | ❌ |
| 作用域 | 全部标签页 | 全部标签页 | 当前标签页 | 全部标签页 |

**Cookie 安全属性：**
- `HttpOnly`：禁止 JS 读取，防 XSS
- `Secure`：仅 HTTPS 传输
- `SameSite`：防 CSRF（`Strict/Lax/None`）

---

## 2. 浏览器原理

### 2.1 浏览器缓存机制

**缓存位置优先级（由高到低）：**
1. Service Worker
2. Memory Cache（内存）
3. Disk Cache（磁盘）
4. Push Cache（HTTP/2，会话级）
5. 网络请求

**强缓存（不发请求）：**

| 字段 | 说明 |
|---|---|
| `Cache-Control: max-age=秒数` | 优先级更高，相对时间 |
| `Expires: 时间戳` | HTTP 1.0，绝对时间，受客户端时钟影响 |

**协商缓存（发请求，304 则使用缓存）：**

| 请求头 | 响应头 | 说明 |
|---|---|---|
| `If-None-Match` | `ETag` | 优先级更高，文件 hash |
| `If-Modified-Since` | `Last-Modified` | 精度只到秒 |

---

### 2.2 浏览器渲染流程

```
字节流 → 字符 → Token → DOM 树
                  ↓
                CSS → CSSOM 树
                  ↓
            DOM + CSSOM → Render Tree（去除 display:none）
                  ↓
                Layout（计算位置大小）
                  ↓
                Paint（绘制像素）
                  ↓
                Composite（合成层）
```

**为什么操作 DOM 慢？**
JS 引擎和渲染引擎是两个独立线程，通过"桥"通信，频繁跨线程调用有额外开销，且 DOM 操作可能触发重排重绘。

---

### 2.3 重绘（Repaint）与回流（Reflow）

| | 触发条件 | 代价 |
|---|---|---|
| **重绘** | 元素样式改变（颜色、背景），不影响布局 | 较小 |
| **回流** | 元素几何属性改变（大小、位置）、DOM 增删、窗口 resize | 大（必触发重绘） |

**减少回流的方法：**
```js
// ❌ 每次循环都读取 offsetTop 会强制同步布局
for (let i = 0; i < 1000; i++) {
  el.style.top = el.offsetTop + 10 + 'px';
}

// ✅ 先读取后批量写入
const top = el.offsetTop;
for (let i = 0; i < 1000; i++) {
  el.style.top = top + i * 10 + 'px';
}
```

- 使用 `transform` 代替 `top/left`（触发 GPU 合成层，跳过 Layout/Paint）
- 使用 `visibility: hidden` 代替 `display: none`（前者只重绘，后者触发回流）
- 批量修改 DOM：`DocumentFragment` 或先隐藏再修改
- 使用 `will-change: transform` 开启 GPU 加速

---

## 3. 安全

### 3.1 XSS（跨站脚本攻击）

**类型：**
- **持久型（存储型）：** 恶意脚本存入数据库，其他用户读取时执行
- **非持久型（反射型）：** 恶意参数通过 URL 注入，服务端直接回显

**防御：**
```js
// 1. 转义特殊字符
function escape(str) {
  str = str.replace(/&/g, '&amp;');
  str = str.replace(/</g, '&lt;');
  str = str.replace(/>/g, '&gt;');
  str = str.replace(/"/g, '&quot;');
  str = str.replace(/'/g, '&#39;');
  return str;
}

// 2. 白名单过滤（使用 js-xss 库）
// 3. CSP（Content Security Policy）响应头
// Content-Security-Policy: default-src 'self'
```

---

### 3.2 CSRF（跨站请求伪造）

**原理：** 攻击者诱导用户访问恶意页面，利用用户已登录的 Cookie 发起伪造请求。

**防御：**
1. `SameSite` Cookie 属性（`Strict` 或 `Lax`）
2. 验证 `Referer` / `Origin` 请求头
3. **CSRF Token**（最常用）：服务端生成 token，提交时一并发送
4. **GET 请求不能修改数据**

---

### 3.3 点击劫持（Clickjacking）

**原理：** 在页面上覆盖一个透明的 iframe，诱导用户点击。

**防御：**
```
X-Frame-Options: DENY           # 禁止被任何 iframe 嵌套
X-Frame-Options: SAMEORIGIN     # 只允许同域嵌套
```
```js
// JS 检测
if (self !== top) top.location = self.location;
```

---

## 4. 性能优化

### 4.1 图片优化

| 格式 | 适用场景 |
|---|---|
| JPEG | 颜色丰富的照片（有损压缩） |
| PNG | 需要透明通道的图片（无损） |
| GIF | 动图（颜色少） |
| WebP | 比 JPEG 小 30%，优先使用 |
| SVG | 图标、矢量图 |

- 小图标 → **Base64**（减少 HTTP 请求）
- 多小图 → **CSS Sprites**
- 大图 → **CDN** + **懒加载**

---

### 4.2 防抖（Debounce）与节流（Throttle）

**防抖：** 频繁触发时只执行最后一次（如搜索框输入）

```js
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```

**节流：** 规定时间内只执行一次（如滚动事件、窗口 resize）

```js
function throttle(fn, wait) {
  let lastTime = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= wait) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```

---

### 4.3 懒加载（Lazy Loading）

```js
// 方案 1：IntersectionObserver（推荐）
const io = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;     // 真实地址存在 data-src
      io.unobserve(img);
    }
  });
});

document.querySelectorAll('img[data-src]').forEach(img => io.observe(img));
```

---

### 4.4 其他常见优化手段

- **DNS 预解析：** `<link rel="dns-prefetch" href="//cdn.example.com">`
- **预加载：** `<link rel="preload" as="script" href="main.js">`
- **CDN：** 静态资源分发，就近访问
- **gzip 压缩：** 服务端开启 `Content-Encoding: gzip`
- **减少重绘回流：** 使用 `transform`/`opacity` 代替几何属性动画
- **代码分割：** Webpack `splitChunks` + 按需加载

---

## 5. 工程化（Webpack）

### 5.1 减少构建时间

```js
// 1. Babel loader：限制转译范围
{
  test: /\.js$/,
  include: path.resolve('src'),
  exclude: /node_modules/,
  use: [{
    loader: 'babel-loader',
    options: { cacheDirectory: true }   // 开启缓存
  }]
}

// 2. HappyPack：多线程并行构建
// 3. DllPlugin：预编译不常变的第三方库
```

### 5.2 减少包体积

| 优化方式 | 说明 |
|---|---|
| Tree Shaking | 基于 ESM 静态分析，删除未引用代码（生产模式自动开启） |
| Scope Hoisting | 将模块合并到同一作用域，减少函数闭包（`ModuleConcatenationPlugin`） |
| Code Splitting | 按路由/按功能拆包，配合动态 `import()` |
| 压缩 | JS（TerserPlugin）、CSS（cssnano）、图片（imagemin） |

```js
// 动态导入（按需加载）
const module = await import('./heavy-module.js');
```

---

## 6. Virtual DOM 与前端路由

### 6.1 Virtual DOM 的原理与意义

**本质：** 用 JS 对象描述 DOM 结构

```js
const vNode = {
  tag: 'div',
  props: { id: 'app', class: 'container' },
  children: [
    { tag: 'p', props: {}, children: ['Hello World'] }
  ]
};
```

**Diff 算法（O(n) 复杂度）：**
- 只比较同层节点（不跨层比较）
- 通过 `key` 识别节点，提高复用效率
- `key` 相同 → 更新；`key` 不同 → 销毁重建

**意义：**
- 批量 DOM 操作，减少重绘回流次数
- 实现跨平台（RN、SSR、Weex）
- 支持服务端渲染

---

### 6.2 前端路由：Hash vs History

| | Hash 路由 | History 路由 |
|---|---|---|
| URL 形式 | `example.com/#/home` | `example.com/home` |
| 实现 API | `hashchange` 事件 | `pushState` / `replaceState` + `popstate` 事件 |
| 服务器配合 | 不需要（`#` 后不发送给服务器） | 需要（刷新时服务器要返回同一 HTML） |
| SEO | 差 | 好 |

```js
// History 路由刷新需要服务端配置（Nginx 示例）
location / {
  try_files $uri $uri/ /index.html;
}
```

---

## 7. Vue 高频考点

### 7.1 Vue 生命周期

```
beforeCreate → created → beforeMount → mounted
     ↓
  数据变化
     ↓
beforeUpdate → updated
     ↓
  组件销毁
     ↓
beforeDestroy → destroyed
```

- `keep-alive`：额外触发 `activated` / `deactivated`
- **父子挂载顺序：** 父 `beforeMount` → 子 `beforeMount` → 子 `mounted` → 父 `mounted`

---

### 7.2 Vue 组件通信方式

| 场景 | 方式 |
|---|---|
| 父 → 子 | `props` |
| 子 → 父 | `$emit` |
| 双向绑定语法糖 | `v-model` |
| 父子直接访问 | `$parent` / `$children` / `$refs` |
| 透传属性 | `$attrs` + `$listeners`（Vue2） |
| 跨层级传递 | `provide` / `inject` |
| 任意组件 | `Vuex` / `Event Bus` / `Pinia`（Vue3） |

---

### 7.3 computed vs watch

| | computed | watch |
|---|---|---|
| 使用场景 | 依赖其他属性**派生**新值 | 监听值变化后执行**副作用** |
| 缓存 | ✅ 依赖不变则缓存 | ❌ 每次都执行 |

```js
// watch 高级写法
vm.$watch('obj', {
  deep: true,       // 深度监听
  immediate: true,  // 立即触发
  handler(val, oldVal) {}
});
```

---

### 7.4 v-show vs v-if

| | v-show | v-if |
|---|---|---|
| 原理 | 切换 `display: none` | 条件为 false 时不创建 DOM |
| 初始渲染 | 总是渲染（开销大） | 惰性渲染（false 时不渲染） |
| 切换开销 | 小 | 大（销毁/挂载） |
| 适用场景 | 频繁切换 | 不常切换 |

---

### 7.5 Vue 响应式原理（Object.defineProperty）

```js
function defineReactive(obj, key, val) {
  let dep = new Dep();
  Object.defineProperty(obj, key, {
    get() {
      if (Dep.target) dep.addSub(Dep.target);  // 依赖收集
      return val;
    },
    set(newVal) {
      val = newVal;
      dep.notify();                             // 派发更新
    }
  });
}
```

**缺陷：**
- 不能检测数组下标修改和对象属性新增
- 解决：`Vue.set(target, key, val)` + 重写数组 7 个方法（push/pop/shift/unshift/splice/sort/reverse）

> Vue 3 使用 `Proxy` 代替 `Object.defineProperty`，彻底解决上述问题。

---

### 7.6 组件中 data 为什么必须是函数？

组件会被复用，若 `data` 是对象，所有实例共享同一份数据，互相污染。  
`data` 是函数时，每次调用返回新对象，保证各实例数据隔离。

> **例外：** `new Vue()` 根实例不会复用，可以使用对象。

---

## 8. React 高频考点

### 8.1 React 生命周期（16+ Fiber 架构）

**Reconciliation 阶段（可被打断，不建议使用）：**
- `componentWillMount`（弃用）
- `componentWillReceiveProps` → 替换为 `getDerivedStateFromProps`
- `shouldComponentUpdate`
- `componentWillUpdate`（弃用）

**Commit 阶段（不可打断）：**
- `componentDidMount`
- `componentDidUpdate`
- `componentWillUnmount`

```js
// getDerivedStateFromProps：替代 componentWillReceiveProps
static getDerivedStateFromProps(nextProps, prevState) {
  if (prevState.someMirroredValue !== nextProps.someValue) {
    return { derivedData: computeDerivedState(nextProps) };
  }
  return null;
}
```

---

### 8.2 setState 是异步的

```js
// 问题：多次 setState 会被合并
this.setState({ count: this.state.count + 1 });
this.setState({ count: this.state.count + 1 });
// count 只 +1（Object.assign 合并）

// 解法：使用函数式 setState
this.setState(prev => ({ count: prev.count + 1 }));
this.setState(prev => ({ count: prev.count + 1 }));
// count +2 ✅

// 回调中获取最新 state
this.setState({ count: 1 }, () => console.log(this.state.count));
```

---

### 8.3 React 性能优化

```jsx
// 1. PureComponent（class 组件浅比较）
class MyComp extends React.PureComponent { ... }

// 2. React.memo（函数组件）
const MyComp = React.memo(() => <div>...</div>);

// 3. shouldComponentUpdate（自定义比较逻辑）
shouldComponentUpdate(nextProps, nextState) {
  return nextProps.data !== this.props.data;
}

// 4. useCallback / useMemo（Hooks）
const memoFn = useCallback(() => { ... }, [dep]);
const memoVal = useMemo(() => computeExpensive(data), [data]);
```

---

### 8.4 React 组件通信

| 场景 | 方式 |
|---|---|
| 父 → 子 | `props` |
| 子 → 父 | 父传回调函数，子调用 |
| 兄弟 | 提升到共同父组件 |
| 跨层级 | `Context API` |
| 全局 | `Redux` / `Zustand` / `Jotai` |

```jsx
// Context API
const ThemeContext = React.createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Child />
    </ThemeContext.Provider>
  );
}

function Child() {
  const theme = useContext(ThemeContext);   // Hooks 方式
  return <div>{theme}</div>;
}
```

---

### 8.5 HOC（高阶组件）vs Mixins

**HOC：** 函数接受组件，返回增强后的新组件

```js
function withLog(WrappedComponent) {
  return function EnhancedComponent(props) {
    console.log('render', WrappedComponent.name);
    return <WrappedComponent {...props} />;
  };
}
```

**Mixins 的问题：**
1. 隐含依赖（难以追踪来源）
2. 命名冲突
3. 维护成本高（被多个组件使用时难以修改）

> HOC 解决了 Mixins 的这些问题，且更加函数式。

---

### 8.6 React 合成事件

- React 所有事件统一代理到 `document`（React 17+ 改为根 DOM 节点）
- 封装为 `SyntheticEvent`（合成事件），抹平跨浏览器差异
- 事件池复用，减少内存分配
- 阻止冒泡：`e.stopPropagation()` 只能阻止 React 合成事件，若要阻止原生事件冒泡需在原生事件上处理

---

## 9. 网络协议（TCP/UDP/HTTP）

### 9.1 UDP vs TCP 的区别

| | UDP | TCP |
|---|---|---|
| 连接 | 无连接 | 面向连接（三次握手） |
| 可靠性 | 不可靠（不重传） | 可靠（ARQ 超时重传） |
| 顺序 | 不保证 | 有序（序号机制） |
| 速度 | 快 | 相对慢 |
| 头部大小 | 8 字节 | 最少 20 字节 |
| 流量控制 | 无 | 滑动窗口 |
| 拥塞控制 | 无 | 慢开始/拥塞避免/快重传/快恢复 |
| 适用场景 | 直播、游戏、DNS | HTTP、FTP、邮件 |

---

### 9.2 TCP 三次握手 / 四次挥手

**三次握手：**
```
Client  --SYN(seq=x)-->            Server
Client  <--SYN+ACK(seq=y,ack=x+1)-- Server
Client  --ACK(ack=y+1)-->          Server
连接建立 ✅
```

**为什么是三次而不是两次？**  
防止失效的连接请求报文到达服务端，导致服务端误以为需要建立连接而浪费资源。

**四次挥手（全双工，双方都需要关闭）：**
```
Client --FIN--> Server
Client <--ACK-- Server
Client <--FIN-- Server
Client --ACK--> Server（等待 2MSL 后 CLOSED）
```

**为什么 TIME_WAIT 要等 2MSL？**  
保证对方能收到最后的 ACK，若 ACK 丢失对方会重发 FIN，2MSL 内能处理。

---

### 9.3 HTTP/1.1 vs HTTP/2 vs HTTP/3

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| 底层 | TCP | TCP | UDP（QUIC） |
| 传输格式 | 文本 | 二进制帧 | 二进制 |
| 多路复用 | ❌ 队头阻塞 | ✅ 同一连接并行 | ✅ 独立数据流 |
| 头部压缩 | ❌ | ✅ HPACK | ✅ QPACK |
| 服务端推送 | ❌ | ✅ | ✅ |
| 0-RTT | ❌ | ❌ | ✅ |

---

### 9.4 GET vs POST 的区别

| | GET | POST |
|---|---|---|
| 语义 | 获取资源（无副作用、幂等） | 提交数据（有副作用、非幂等） |
| 数据位置 | URL 参数 | 请求体 |
| 缓存 | 可缓存 | 不缓存 |
| 安全性 | 参数暴露在 URL | 相对安全 |
| 长度限制 | 浏览器限制 URL 长度 | 无限制 |

---

### 9.5 HTTPS / TLS 握手过程

```
1. Client Hello（支持的加密算法、随机数 A）
2. Server Hello（选定算法、随机数 B、证书）
3. Client 验证证书，生成随机数 C，用服务端公钥加密发送
4. 双方用 A+B+C 生成对称密钥
5. 后续通信使用对称加密
```

---

## 10. 设计模式

### 10.1 常见设计模式速记

| 模式 | 核心思想 | 前端应用 |
|---|---|---|
| **工厂模式** | 封装对象创建逻辑 | Vue `createComponent`、React `createElement` |
| **单例模式** | 全局唯一实例 | Vuex store、全局弹窗 |
| **适配器模式** | 不改原接口，包装适配 | Vue computed 属性格式转换 |
| **装饰器模式** | 不改原对象，增加功能 | React HOC、ES Decorator |
| **代理模式** | 控制对象访问 | 事件委托、Vue Proxy |
| **发布-订阅模式** | 一对多依赖，解耦通知 | EventEmitter、Vue 响应式 |
| **外观模式** | 提供简单接口隐藏复杂逻辑 | jQuery `$.ajax` |

---

## 11. 数据结构与算法

### 11.1 时间复杂度速记

| 复杂度 | 说明 | 典型算法 |
|---|---|---|
| O(1) | 常数时间 | 哈希表查找 |
| O(log n) | 对数 | 二分搜索 |
| O(n) | 线性 | 遍历数组 |
| O(n log n) | | 快排、归并排序 |
| O(n²) | 平方 | 冒泡排序 |

---

### 11.2 栈的应用（括号匹配）

```js
var isValid = function(s) {
  const map = { '(': -1, ')': 1, '[': -2, ']': 2, '{': -3, '}': 3 };
  const stack = [];
  for (let c of s) {
    if (map[c] < 0) {
      stack.push(c);
    } else {
      if (map[stack.pop()] + map[c] !== 0) return false;
    }
  }
  return stack.length === 0;
};
```

---

### 11.3 二叉树遍历

```js
// 前序遍历：根 → 左 → 右（DFS，常用于打印树结构）
function preOrder(node) {
  if (!node) return;
  console.log(node.value);
  preOrder(node.left);
  preOrder(node.right);
}

// 中序遍历：左 → 根 → 右（BST 中序遍历结果有序）
function midOrder(node) {
  if (!node) return;
  midOrder(node.left);
  console.log(node.value);
  midOrder(node.right);
}

// 层序遍历（BFS，用队列）
function levelOrder(root) {
  const queue = [root];
  while (queue.length) {
    const node = queue.shift();
    console.log(node.value);
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
}
```

---

### 11.4 动态规划思路

```js
// 经典：斐波那契数列（O(n) 空间优化）
function fib(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}

// 思路：找状态转移方程 → 确定初始值 → 循环求解
// f(n) = f(n-1) + f(n-2)
```

---

## 📋 总结：高频必背清单

| 分类 | 必背知识点 |
|---|---|
| JS基础 | typeof/instanceof、== 隐式转换、this四规则、闭包、深拷贝、原型链、var/let/const、Promise |
| 异步 | Event Loop（微任务/宏任务顺序）、async/await原理 |
| 手写代码 | call/apply/bind、new、深拷贝、防抖/节流、Promise |
| 浏览器 | 缓存机制（强缓存/协商缓存）、渲染流程、重绘/回流 |
| 安全 | XSS/CSRF/点击劫持 及防御方案 |
| 网络 | TCP三次握手/四次挥手、HTTP/2新特性、GET/POST区别 |
| Vue | 响应式原理、生命周期、组件通信、computed vs watch |
| React | Fiber架构、setState异步、Hooks、性能优化 |
| 工程化 | Webpack Tree Shaking、Code Splitting、缓存优化 |

---

*文档生成自工作区所有面试题资料，完整覆盖前端高频考点。*
