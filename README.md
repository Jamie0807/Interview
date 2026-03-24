# 📚 2026 前端大厂面试题 · 知识点全景总结

> **来源**：135 份大厂面试题 PDF（字节跳动 / 腾讯 / 阿里 / 美团 / 京东 / 快手 / 小红书 / 蚂蚁 / 高德 / 滴滴 / 百度 / 蚂蚁 / 携程等）  
> **更新时间**：2026 年 3 月  
> 🔥 = 高频（5次以上）｜⭐ = 频率较高（3-4次）

---

## 📁 文件目录

```
面试题/
├── 前端/                          # 通用前端面试题
│   ├── 2025年前端最新场景题面试攻略.pdf
│   ├── 2025最新React 面试题(65题).pdf
│   ├── 【精】2025字节前端面试题（45题）.pdf
│   └── 前端面试高频考点题.pdf
│
├── 前端AI大厂面试题/               # AI 方向专项面试题
│   ├── 2026Newsbreak AI全栈工程师.pdf
│   ├── 2026美团前端全栈开发.pdf
│   ├── 2026蚂蚁AI_前端开发.pdf
│   ├── 2026阿里云前端技术专家-AI领域.pdf
│   ├── 2026阿里前端开发-AI平台.pdf
│   └── 2026阿里妈妈高级前端工程师-AI产品方向.pdf
│
└── 大厂面试题/                     # 大厂真实面经（60+ 份）
    ├── 字节 / 腾讯 / 阿里 / 美团 / 京东 ...
    └── 2026各大厂 AI 方向面经
```

---

## 📊 高频考点 Top 15

| 排名 | 知识点 | 约出现次数 | 类别 |
|:----:|--------|:---------:|------|
| 🥇 1 | Event Loop（宏任务/微任务） | 30+ | JS 基础 |
| 🥈 2 | SSE vs WebSocket（AI流式） | 20+ | 网络/AI |
| 🥉 3 | AI Agent 前端架构设计 | 15+ | 系统设计 |
| 4 | React Fiber 架构 | 15+ | React |
| 5 | `interface` vs `type`（TS） | 15+ | TypeScript |
| 6 | HTTP 缓存（强缓存/协商缓存） | 15+ | 网络 |
| 7 | 虚拟滚动（长列表） | 12+ | 性能优化 |
| 8 | 手写并发调度器 Scheduler | 12+ | JS 异步 |
| 9 | Prompt 模板管理工程化 | 12+ | AI 工程 |
| 10 | 手写深拷贝 | 10+ | JS 基础 |
| 11 | 手写 Promise.all | 10+ | JS 异步 |
| 12 | 数组转树（Map O(n) 方案） | 10+ | 算法 |
| 13 | Web Worker 使用场景 | 10+ | 性能/AI |
| 14 | Vue 3 响应式原理（Proxy） | 12+ | Vue |
| 15 | Vite 为什么比 Webpack 快 | 8+ | 工程化 |

---

## 一、JavaScript 基础

### 🔥 异步与事件循环

- **Event Loop 机制**（出现 30+ 次，最高频考点）
  - 微任务：`Promise.then`、`MutationObserver`、`queueMicrotask`、`process.nextTick`
  - 宏任务：`setTimeout`、`setInterval`、`I/O`、`MessageChannel`
  - 浏览器 Event Loop vs Node.js Event Loop 差异（Node.js 多了 timers/poll/check 阶段）
  - `requestAnimationFrame` 在事件循环中的位置
- **Promise 原理**
  - 三种状态（Pending/Fulfilled/Rejected），状态不可逆
  - `Promise.all`（原子性失败） vs `Promise.allSettled`（容忍失败）vs `Promise.race` vs `Promise.any`
  - 🔥 手写 `Promise.all` polyfill（出现 10+ 次）
  - 手写完整 Promise 实现（链式调用 `.then`）
- **async/await**
  - 与 Generator + Promise 的语法糖关系
  - `await` 后代码属于微任务
  - 在 `forEach` 中用 `await` 的串行陷阱（应改用 `for...of`）
  - 错误处理：`try/catch` vs `.catch()`
- **🔥 并发控制**（出现 12+ 次）
  - 手写带并发限制的异步调度器 `Scheduler`
  - 带超时重试的请求控制器
  - `AbortController` 实现请求取消

### 🔥 作用域、闭包与原型

- **闭包**：内存泄漏场景、`var` 循环闭包陷阱、GC 无法回收的原因
- **原型链**：`__proto__` / `prototype` / `Object.create` 关系，寄生组合继承
- **作用域**：词法作用域、`let/const` 暂时性死区（TDZ）、变量提升
- **this 指向**：箭头函数 vs 普通函数，🔥 手写 `bind`/`call`/`apply`

### 🔥 深拷贝与数据处理

- **手写深拷贝**（10+ 次）：WeakMap 处理循环引用、Date/RegExp/Map/Set 特殊类型
- `JSON.parse(JSON.stringify())` 局限性（丢失 Function/Symbol/undefined）
- `structuredClone` 的能力与局限
- 数据类型判断：`typeof` / `instanceof` / `Object.prototype.toString.call()`
- 浮点数精度问题（0.1 + 0.2 的处理方案）

### ⭐ 函数与高阶特性

- 🔥 防抖（debounce）/ 节流（throttle）手写（8+ 次）
- 函数柯里化（Currying）：`add(1)(2)(3) = 6`
- ES6+：解构、Symbol、Iterator、Generator、`Proxy/Reflect`
- `new` 操作符执行过程（手写 `myNew`）
- **ES Module vs CommonJS**：值引用 vs 值拷贝，编译时 vs 运行时加载
- 大数相加/相乘（字符串模拟）

---

## 二、CSS 布局与样式

### 🔥 布局模型

- **Flex 布局**：容器属性（`flex-direction/justify-content/align-items`）+ 项目属性（`flex-grow/shrink/basis`）
  - 🔥 水平垂直居中至少3种方案（出现 15+ 次）：Flex / Grid / 定位+transform
- **Grid 布局**：`grid-template-columns`、`auto-fill`、`minmax`、`place-items`
- **🔥 BFC 块级格式化上下文**（10+ 次）：触发条件、解决高度塌陷/Margin重叠/两栏布局
- **盒模型**：`content-box` vs `border-box`，`box-sizing` 作用
- **定位**：`relative/absolute/fixed/sticky` 区别，层叠上下文（z-index）

### ⭐ CSS 进阶

- 响应式设计：媒体查询、`rem/em/vw/vh`、移动端适配方案（postcss-px2rem）
- **动画**：`@keyframes`、`transition`、`steps()` 函数
  - 🔥 **AI 打字机光标闪烁效果**（`::after` + `opacity` 动画）
  - `transform/opacity` 不触发重排（性能优化关键）
- CSS 变量（`--var`）、`backdrop-filter`、`clip-path`
- 选择器优先级：`!important` > 行内 > id > 类/伪类 > 标签

---

## 三、浏览器原理

### 🔥 核心原理

- **浏览器渲染流程**：HTML 解析→DOM树 → CSS 解析→CSSOM → 渲染树 → Layout → Paint → Composite
  - 重排（Reflow）vs 重绘（Repaint）触发场景
  - GPU 加速（合成层）：`will-change`、`transform3d`
- **🔥 浏览器缓存机制**（15+ 次）
  - 强缓存：`Cache-Control`（`max-age/no-cache/no-store`）> `Expires`
  - 协商缓存：`ETag/If-None-Match` > `Last-Modified/If-Modified-Since`
  - 刷新 vs 强刷新 vs 地址栏回车的缓存行为差异
- **JavaScript 内存管理**
  - 垃圾回收：标记清除算法、引用计数
  - WeakMap/WeakRef 弱引用特性
  - 内存泄漏场景：闭包、未清除定时器、脱离 DOM 的引用

### ⭐ 进阶原理

- 前端路由：`History API`（`pushState/popstate`）vs `Hash` 模式（`hashchange`）
- Cookie / Session / LocalStorage / SessionStorage / IndexedDB 对比
  - Cookie 属性：`HttpOnly/Secure/SameSite/Domain/Path/Expires`
- DOM 事件：捕获与冒泡、`stopPropagation()` / `preventDefault()`、事件委托
- 虚拟 DOM：Diff 算法策略（同层比较、key 的作用）

---

## 四、网络协议与 HTTP

### 🔥 HTTP 核心

- **HTTP/1.1 vs HTTP/2 vs HTTP/3**
  - HTTP/2：多路复用、头部压缩（HPACK）、服务器推送、二进制帧
  - HTTP/3：基于 QUIC（UDP），解决队头阻塞
- **HTTPS 工作原理**：TLS 握手、对称加密 + 非对称加密 + 证书验证
- **🔥 跨域解决方案**（12+ 次）
  - CORS（预检请求 OPTIONS 的触发条件）
  - JSONP（仅 GET，`<script>` 标签原理）
  - Nginx 反向代理、BFF 层转发
- **TCP 三次握手 / 四次挥手**：TIME_WAIT 状态意义

### 🔥 AI 场景网络协议（2026 新高频）

- **🔥 SSE（Server-Sent Events）**（出现 20+ 次，AI 方向必考）
  - 单向通信（服务端→客户端），基于 HTTP
  - HTTP/1.1 下同域最多 6 个连接限制与解决方案
  - 自动重连机制（`EventSource API`）
  - Nginx 缓存导致 SSE 失效的问题与解决
  - **SSE vs WebSocket 对比**（AI 场景选型核心原因）
  - `fetch + ReadableStream` 实现 POST 方式流式接收
- **WebSocket**：全双工通信、握手升级过程、心跳检测
- **ReadableStream / TextDecoder**：流式解析 `Uint8Array` → 字符串
- **Chunked Transfer Encoding**：HTTP/1.1 分块传输编码原理

---

## 五、React 框架

### 🔥 核心原理

- **🔥 Fiber 架构**（出现 15+ 次，AI 方向必考）
  - 解决问题：React 15 同步递归更新导致页面卡顿（掉帧）
  - 核心机制：可中断的增量渲染，链表结构 Fiber 节点
  - 两阶段：Render 阶段（可中断）+ Commit 阶段（不可中断）
  - 优先级调度 / 时间切片（Time Slicing）/ 双缓存技术
  - React 18 Concurrent Mode 的基础
- **虚拟 DOM 与 Diff 算法**
  - `key` 的作用，用 `index` 做 key 的问题（列表反转/状态错乱）
  - 同层比较策略
- **🔥 React Hooks**
  - `useMemo` / `useCallback` 缓存原理与使用场景
  - `useEffect` 依赖数组、闭包陷阱（stale closure）
  - `useRef` vs `useState` 的区别
  - 自定义 Hook 的设计原则
  - Hooks 规则（不能在条件/循环中调用）
- **setState 批量更新**：React 18 自动批处理，原生事件/setTimeout 中的表现

### ⭐ React 生态

- 生命周期：`getDerivedStateFromProps`、`getSnapshotBeforeUpdate`、错误边界（`componentDidCatch`）
- 性能优化：`React.memo`、`React.lazy + Suspense`、虚拟列表（`react-window`）
- **Redux**：Store/Action/Reducer 核心概念、中间件原理（`redux-thunk`/`redux-saga`）
- React Router v6：`useNavigate/useParams`、嵌套路由、路由守卫

---

## 六、Vue 框架

### 🔥 响应式原理

- **Vue 2**：`Object.defineProperty` getter/setter，无法检测属性新增（需 `$set`），数组重写7方法
- **🔥 Vue 3**（出现 12+ 次）
  - `Proxy + Reflect` 替代 `Object.defineProperty` 的优势
  - `reactive` / `ref` / `computed` / `watch` / `watchEffect` 的区别
  - 依赖收集（`track`）与触发更新（`trigger`）核心实现
- **Composition API vs Options API**：逻辑复用（自定义组合函数），代码组织

### ⭐ Vue 进阶

- **Vue 3 优化**：静态提升、`patchFlag` 动态标记、Block Tree，Tree-shaking
- Vue 3 新特性：`Teleport/Fragments/Suspense`
- 组件通信：`props/emit`、`provide/inject`、`Pinia`
- **Vuex vs Pinia**：Pinia 无 Mutation 设计、模块化
- `keep-alive` 缓存机制、LRU 算法
- `v-model` 双向绑定原理（编译为 `:value` + `@input`）

---

## 七、TypeScript

### 🔥 类型系统基础

- **🔥 `interface` vs `type`**（出现 15+ 次）
  - `interface`：支持声明合并，适合面向对象接口设计
  - `type`：支持联合类型（`|`）、交叉类型（`&`）、元组、基本类型别名
  - 最佳实践：对象形状用 `interface`，复杂类型关系用 `type`
- **🔥 泛型（Generics）**（出现 10+ 次）
  - 泛型函数、泛型接口、泛型类，`extends` 约束
  - 封装 AI 接口响应：`ApiResponse<T>`
- **🔥 高级工具类型**（出现 8+ 次）
  - `Partial<T>` / `Required<T>` / `Readonly<T>`
  - `Pick<T, K>` / `Omit<T, K>` / `Record<K, V>`
  - `ReturnType<T>` / `Parameters<T>` / `Exclude<T, U>` / `NonNullable<T>`

### ⭐ TypeScript 进阶

- 辨析联合类型（Discriminated Unions）、类型守卫（`is` 谓词函数）
- 映射类型（Mapped Types）与条件类型（Conditional Types）
- `as const` 常量断言，`readonly` 与 `const` 的区别
- `strict` 模式：`strictNullChecks`、`noImplicitAny`
- 使用 **Zod** 对 AI 返回 JSON 进行 Schema 校验

---

## 八、前端工程化

### 🔥 Webpack

- **构建流程**（出现 10+ 次）：初始化参数 → 编译模块（Loader）→ 完成编译 → 输出资源
- **Loader vs Plugin**：Loader 转换文件，Plugin 扩展 Webpack 功能
- **常用优化手段**
  - Tree Shaking 原理（ESM 静态分析，`sideEffects` 配置）
  - Code Splitting：`import()` 动态导入、`SplitChunksPlugin`
  - 热模块替换（HMR）原理
  - 打包速度：`thread-loader`（多进程）、持久化缓存 `cache`

### 🔥 Vite

- **🔥 Vite 为什么比 Webpack 快**（出现 8+ 次）
  - 开发环境：基于 ESM 的 No-Bundle 模式，浏览器直接请求模块
  - 预构建：`esbuild`（Go 编写，比 JS 快 10-100 倍）
  - 生产环境：Rollup 打包

### ⭐ Babel 与编译

- **Babel 工作原理**：Parsing（AST）→ Transforming（遍历转换）→ Generating（代码生成）
- AST 抽象语法树：前端工具链核心（代码转换/分析/生成文档）
- Babel vs SWC（Rust 编写）对比

### ⭐ 工程化实践

- **微前端**（出现 8+ 次）：`qiankun` Proxy 沙箱隔离、Module Federation（Webpack 5）
- Monorepo：pnpm workspace / Nx / Turborepo
- 代码规范：ESLint + Prettier + Husky + lint-staged
- CI/CD：GitHub Actions、自动化测试、构建部署
- 包管理器：pnpm 解决幽灵依赖问题

---

## 九、性能优化

### 🔥 加载性能

- **Core Web Vitals**：LCP（最大内容绘制）、INP（交互延迟）、CLS（累积布局偏移）
- 图片：WebP 格式、懒加载（`IntersectionObserver`）、`srcset` 响应式图片
- 压缩：Gzip/Brotli、代码压缩（Terser）
- CDN：静态资源分发，地理位置就近
- 加载策略：路由懒加载、`preload/prefetch/preconnect`、关键 CSS 内联、`defer/async`
- 页面秒开：SSR/SSG、骨架屏、预渲染

### 🔥 运行时性能

- **🔥 虚拟滚动（长列表）**（出现 12+ 次）
  - 固定高度：可视区域 + startIndex/endIndex
  - **动态高度**：`ResizeObserver` 监听真实高度、预估 + 修正偏移量
  - 缓冲区设计（减少白屏）、滚动锚定（`scroll-anchor`）
  - AI 对话场景特殊性：消息高度动态、Markdown 渲染复杂
- **🔥 Web Worker**（出现 10+ 次）
  - 大数据传输：`Transferable Objects`（`ArrayBuffer` 转移所有权）
  - `OffscreenCanvas` 离屏渲染
  - AI 场景：模型推理（`Transformers.js`）、Token 估算、大文件 MD5 计算
- **大文件上传**（出现 6+ 次）：`Blob.slice` 分片 + 并发控制 + 断点续传 + 秒传（MD5）
- 减少重排：`DocumentFragment` 批量操作、`contain: layout/paint` CSS 属性
- `requestAnimationFrame` 批量更新、时间节流

---

## 十、🤖 AI/大模型前端技术（2026 全新核心大类）

> ⚠️ 这是 2026 届校招/社招 **AI 方向职位**的全新核心大类，频率极高。

### 🔥 AI 交互与流式渲染

- **🔥 流式输出（Streaming）实现**（出现 20+ 次）
  - `fetch + ReadableStream + TextDecoder` 实现流式接收
  - SSE `EventSource` API 的使用
  - 🔥 **打字机效果实现**（DOM 追加 vs React state 更新策略）
  - 流式 Markdown 渲染：处理未闭合标签/代码块的闪烁问题
- **🔥 Markdown / LaTeX 渲染**（出现 10+ 次）
  - 解析引擎：`markdown-it`、`micromark`
  - 代码高亮：`prism.js` / `highlight.js`（流式场景下的增量高亮）
  - 数学公式：`KaTeX`（更快）vs `MathJax`
  - **XSS 安全**：`DOMPurify` 过滤 AI 输出（`dangerouslySetInnerHTML` 陷阱）
- 自动滚动逻辑：用户手动上滚时停止自动跟随、新消息提示、滚动锚定

### 🔥 AI 应用架构设计

- **🔥 AI Agent 前端架构**（出现 15+ 次，三面核心题）
  - 通信层：封装 SSE/WebSocket，多模型适配器（Adapter 模式）
  - 状态管理层：对话树（非线性）、Token 计数、上下文管理
  - 渲染引擎：可插拔的多 MediaType 组件（文本/图表/代码/地图卡片）
  - 工具/插件系统：标准化 Tool Call UI 协议
  - 监控：TTFT、TPS、用户反馈（👍/👎）收集
- **🔥 Agent 状态机**（出现 6+ 次）
  - 状态：`Idle → Thinking → Calling_Tool → Responding → Error`
  - 使用 XState 或自实现状态机
  - IndexedDB 序列化存储，支持刷新后恢复
  - `AbortController` 中断任务
- **🔥 Function Calling / Tool Call**（出现 8+ 次）
  - 工具调用 UI 状态展示（Thinking/Calling/Responding）
  - 敏感操作的用户确认拦截
  - 思维链（Chain of Thought）展示

### 🔥 Prompt 工程前端化

- **🔥 Prompt 模板管理**（出现 12+ 次）
  - 结构化分层：SystemPrompt / Context / UserInput
  - 变量注入：`{{placeholder}}` 占位符可视化替换
  - 版本控制：A/B 测试、Prompt 效果对比
  - 后台静默拼接 System Prompt 防违规
- **🔥 Token 管理**（出现 8+ 次）
  - Token ≠ 字符数（汉字约 1.5 个 Token）
  - `tiktoken` 库前端离线估算
  - Context Window 溢出预警与历史记录截断策略
  - API 调用成本控制
- **Prompt 注入（Prompt Injection）防范**：输入校验、特殊字符过滤、后端 Guardrails

### 🔥 RAG 前端交互

- **RAG（检索增强生成）前端职责**（出现 8+ 次）
  - 引用来源标注（Citation）：点击锚点跳转原始文档/PDF 高亮
  - 文档上传、分片预览、向量化进度展示
  - 检索结果反馈（点赞/踩）辅助优化 Embedding
  - 状态展示：搜索中/阅读文档/生成回答
  - Hover 预览来源摘要（Popover）

### ⭐ AI 性能指标

- **TTFT（Time to First Token）**（出现 8+ 次）：感知响应速度核心指标
  - 优化：`<link rel="preconnect">`、减少 Payload、Edge Functions、视觉占位动画
- **TPS（Tokens Per Second）**：衡量生成速度
- 请求成功率、流式连接稳定性
- Evals 闭环：前端收集用户评价驱动模型优化

### ⭐ 端侧 AI（Local LLM）

- **WebGPU**：浏览器端硬件加速 AI 推理（`WebLLM`）
- **WebAssembly（Wasm）**：在浏览器端运行 C++/Rust 模型
- **Transformers.js**：在 Web Worker 中运行 ONNX 格式轻量模型
- 模型文件缓存策略（Cache API，GB 级别）
- 端侧 AI 优势（低延迟/隐私/离线）与挑战（体积/算力/兼容性）

### ⭐ AI 代码执行沙箱（Artifacts 类功能）

- `<iframe sandbox>` 属性的安全隔离
- `postMessage` 双向通信协议
- 动态加载依赖：ESM CDN（`esm.sh`）
- AI 生成代码的 CSS 样式隔离（Shadow DOM / 作用域注入）

---

## 十一、前端安全

### 🔥 经典安全

- **🔥 XSS（跨站脚本攻击）**（出现 15+ 次）
  - 存储型 / 反射型 / DOM 型
  - 防御：输出编码/转义、CSP、`HttpOnly` Cookie、`DOMPurify`
- **🔥 CSRF（跨站请求伪造）**（出现 12+ 次）
  - 原理：利用 Cookie 自动携带伪造请求
  - 防御：CSRF Token、`SameSite` Cookie、验证 Referer/Origin
- **点击劫持**：`X-Frame-Options` / CSP `frame-ancestors`

### ⭐ 现代安全

- **CSP（内容安全策略）**：限制外部脚本加载
- **HTTPS / HSTS**：强制安全连接
- **API Key 安全**：禁止前端硬编码，BFF 层转发，临时凭证（短期 Token）
- **数据隐私 / GDPR**：PII 数据最小化、Cookie Consent、被遗忘权

---

## 十二、算法与数据结构

### 🔥 高频手写题汇总

| 题目 | 出现次数 | 核心考点 |
|------|:-------:|---------|
| 手写并发调度器 Scheduler | 12+ | Promise、异步控制 |
| Event Loop 输出顺序题 | 20+ | 宏/微任务顺序 |
| 手写深拷贝 | 10+ | WeakMap、递归、特殊类型 |
| 手写 Promise.all | 10+ | Promise 原理、计数器 |
| 数组转树形结构 | 10+ | Map O(n) 哈希 |
| 有效括号（栈） | 10+ | 栈数据结构 |
| 防抖/节流函数 | 8+ | 闭包、定时器 |
| LRU Cache 实现 | 6+ | Map 保证插入顺序 |
| 实现 bind/call/apply | 6+ | this 指向、原型 |
| async/await Generator polyfill | 5+ | Generator 原理 |

### ⭐ 算法题型

- **滑动窗口**：最长无重复子串、子数组最大和
- **链表操作**：反转链表、判断环形链表（快慢指针）
- **树的遍历**：DFS（前/中/后序）、BFS（层序）
- **动态规划**：爬楼梯、背包问题（基础）
- **大数处理**：大数相加/相乘（字符串模拟）
- **排序算法**：快速排序、归并排序手写

---

## 十三、系统设计与架构

### 🔥 高频系统设计题

- **🔥 设计 AI Agent 平台前端架构**（出现 15+ 次，三面核心题）
  - 分层设计：Core 通信层 / UI 组件层 / 插件系统 / 监控工程化
  - 多模型适配（OpenAI / Anthropic / 本地模型），避免强耦合
- **设计前端监控 SDK**（出现 6+ 次）
  - 采集层（错误/性能/行为）+ 插件架构 + `sendBeacon` 上报
  - 白屏检测、卡顿检测、AI 专项指标（TTFT/TPS）
- **微前端架构**：主/子应用通信、路由分发、样式隔离、JS 沙箱

### ⭐ 其他设计题

- 大文件分片上传系统（断点续传/秒传/并发控制）
- 通用 AI 组件库设计（流式渲染、多模态输入、可扩展性）
- 支持撤销重做的状态管理（命令模式 / 不可变数据）
- **BFF（Backend for Frontend）**：Node.js 中间层在 AI 应用中的角色
- GraphQL vs RESTful API 对比（单端点、精确查询）

---

## 十四、Node.js 与全栈

### ⭐ Node.js 核心

- Node.js Event Loop 阶段（timers/poll/check），`process.nextTick` vs `setImmediate`
- Express/Koa 洋葱模型中间件原理
- **SSR**：`Next.js` SSR/SSG/ISR 区别，Hydration（注水）过程
- Edge Runtime：Vercel Edge Functions、Cloudflare Workers 降低 TTFT
- 数据库基础：MySQL 索引优化、分表/分库

---

## 十五、跨端与小程序

### ⭐ 跨端方案

- **小程序**：双线程架构（渲染线程 + 逻辑线程），性能局限
- **React Native**：Bridge 通信机制，Fabric 新架构
- **Electron**：主进程 + 渲染进程通信（`ipcMain/ipcRenderer`）
- **Taro / uni-app**：多端编译原理

---

## 十六、前端监控

### ⭐ 监控体系

- **错误监控**：`window.onerror`、`unhandledrejection`、白屏检测
- **性能监控**：`PerformanceObserver` API、Navigation/Resource Timing
- **行为监控**：PV/UV、用户点击热力图、会话录制
- **AI 专项指标**：TTFT、TPS、流式连接稳定率、用户评价率
- **上报策略**：批量上报、`navigator.sendBeacon`（页面卸载不丢失）、采样率控制
- **SDK 架构**：Core 内核 + Plugin 插件，多平台（Web/Node/小程序）

---

## 十七、无障碍 & 国际化

### ⭐ 可访问性（A11y）

- 语义化 HTML（正确使用 `<header>/<nav>/<main>/<article>`）
- ARIA 属性（`aria-label/aria-hidden/role`）
- 键盘可访问性（Tab 顺序、Focus 管理）
- 颜色对比度（WCAG 标准）

### ⭐ 国际化（i18n）

- 多语言方案（`react-intl`/`vue-i18n`）
- RTL（从右到左）布局适配
- GDPR 合规（数据最小化、Cookie 同意、被遗忘权）

---

## 十八、软技能与综合能力

### ⭐ 高频主观题（三面必考）

- **项目难点与亮点**：用 STAR 原则量化描述（如"性能提升 50%"、"TTFT 降低 30%"）
- **技术选型决策**：如何推动新框架落地（灰度/微前端试点）
- **AI 如何改变前端开发工作流**：Copilot 写测试/重构/代码审查
- **端侧 AI 的前景判断**（开放题）：WebGPU 普及、模型压缩、隐私优势
- **职业规划**：在 AI 领域的持续学习计划

---

## 💡 复习备考建议

| 职位方向 | 重点复习模块 |
|---------|------------|
| **AI 方向职位** | 第十章 AI 技术全部 + Fiber + SSE + 虚拟滚动 + 系统设计 |
| **通用前端职位** | JS 基础（一）+ 浏览器（三）+ 网络（四）+ React 或 Vue 深入一个 |
| **高级/架构职位** | 系统设计（十三）+ 监控 SDK（十六）+ 微前端 + 性能优化量化 |
| **全栈工程师** | Node.js（十四）+ 数据库基础 + SSR/Edge Runtime + AI 应用架构 |

### 🖊️ 手写代码必练清单

1. ✅ 深拷贝（WeakMap 处理循环引用）
2. ✅ 并发调度器 Scheduler（限制并发数）
3. ✅ Promise.all 实现
4. ✅ 防抖（debounce）/ 节流（throttle）
5. ✅ 有效括号（栈）
6. ✅ 数组转树形结构（Map O(n)）
7. ✅ LRU Cache（Map 实现）
8. ✅ 手写 bind / call / apply
9. ✅ 虚拟滚动核心逻辑
10. ✅ 打字机效果（流式输出模拟）

---

> 📌 **持续更新中**，如有补充欢迎 PR。祝面试顺利！ 🎉
