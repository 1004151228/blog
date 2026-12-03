# Vue2 源码面试题完整版（含追问 & 答案）

## 目录

- [第 1 题：数据响应式](#第-1-题数据响应式)
- [第 2 题：依赖收集](#第-2-题依赖收集)
- [第 3 题：nextTick 原理](#第-3-题nexttick-原理)
- [第 4 题：computed vs watch](#第-4-题computed-vs-watch)
- [第 5 题：v-for 的 key](#第-5-题v-for-的-key)
- [第 6 题：模板编译](#第-6-题模板编译)
- [第 7 题：异步更新队列](#第-7-题异步更新队列)
- [第 8 题：Virtual DOM 的价值](#第-8-题virtual-dom-的价值)
- [第 9 题：双端 diff vs 快速 diff](#第-9-题双端-diff-vs-快速-diff)
- [第 10 题：Vuex 原理](#第-10-题vuex-原理)

---

## 第 1 题：数据响应式

### 🎤 主问

> "Vue2 是如何实现数据响应式的？为什么 Vue3 要改用 Proxy？"

**答案**：
> "Vue2 用 `Object.defineProperty` 劫持对象的 get/set。在 getter 里收集依赖（把当前 Watcher 加进 Dep 的 subs 数组），在 setter 里派发更新（`dep.notify()` 通知所有 Watcher 重新执行）。
>
> Vue3 改用 Proxy 主要因为 Vue2 有三个缺陷：
> 1. **初始化性能差**：需要递归遍历整个 data，一次性把所有属性都装上 getter/setter。
> 2. **数组下标监听不到**：`arr[0] = x` 拦不住，只能魔改 push/pop 等 7 个原型方法。
> 3. **新增/删除属性监听不到**：`obj.newKey = x` 拦不住，需要用 `Vue.set` / `Vue.delete`。
>
> Proxy 拦截的是整个对象的所有操作，天然支持数组下标和动态属性；且是懒代理，访问到才递归，性能更好。"

### 🎤 追问 1

> "你说 getter 里收集依赖，那 Dep 是怎么知道当前是谁在读数据的？"

**答案**：
> "靠一个**全局变量 `Dep.target`**。
>
> Watcher 执行前，会把自己挂到 `Dep.target` 上，再执行 getter 求值。getter 触发时，Dep 就检查 `Dep.target`——如果有值，说明当前正有一个 Watcher 在执行，就把它收进 subs。Watcher 求值完成后立刻把 `Dep.target = null`。
>
> 这是一个'单线程收集'的巧妙设计——JS 是单线程的，同一时刻只有一个 Watcher 在执行，全局变量就够用了。"

### 🎤 追问 2

> "如果一个属性的值是对象，Vue2 怎么处理？"

**答案**：
> "**递归**。`defineReactive` 里在给属性装 getter/setter 之前，会先对 val 调一次 `observe(val)`，如果 val 是对象就再遍历它的每个属性装 getter/setter。
>
> 而且 setter 里也要处理——如果用户把某个属性重新赋值成一个新对象，新对象也要走一次 `observe`，否则新对象里的属性就不是响应式的了。
>
> 这也是 Vue2 初始化慢的原因：data 越大越深，递归开销越大。"

### 🎤 追问 3

> "Proxy 的懒代理具体懒在哪？"

**答案**：
> "Vue3 的 `reactive()` 只把最外层对象包成 Proxy，**不递归**。只有当你真的访问到某个属性、且这个属性是对象时，才把这个内层对象也包成 Proxy。
>
> 用一个 WeakMap 缓存已经代理过的对象，避免重复代理。
>
> 好处很明显：
> - 初始化只做一层，快。
> - 完全没被访问到的深层属性，永远不会被代理，省内存。
> - 大数据（比如一个几千项的 list）如果只用了几个字段，代理成本极低。"

---

## 第 2 题：依赖收集

### 🎤 主问

> "说说 Vue 依赖收集的过程。Dep 和 Watcher 分别是什么？"

**答案**：
> "**Dep** 是依赖收集器，每个响应式属性配一个，内部维护 `subs` 数组存订阅它的 Watcher。
> **Watcher** 是观察者，代表一个'关心某数据变化'的订阅者，有三种：渲染 Watcher（重新 render）、computed Watcher（重算派生值）、user Watcher（`watch` 里写的回调）。
>
> 收集过程：
> 1. Watcher 执行前把自己挂到全局 `Dep.target`。
> 2. 执行 getter 时，Dep 把 `Dep.target` 收进 subs。
> 3. Watcher 执行完清空 `Dep.target`。
> 4. setter 触发时 `dep.notify()` 遍历 subs 通知所有 Watcher。
>
> Dep 和 Watcher 是**双向记录**的——Watcher 也记住自己订阅了哪些 Dep，用于后续清除旧依赖。"

### 🎤 追问 1

> "为什么要双向记录？只让 Dep 记 Watcher 不行吗？"

**答案**：
> "**为了在 Watcher 重新求值时精确清除过期依赖。**
>
> 举个例子：
>
> ```js
> computed: {
>   info() {
>     return this.showAge ? `${this.name}:${this.age}` : this.name
>   }
> }
> ```
>
> 第一次 `showAge = true`，info 依赖 `showAge / name / age` 三个属性。
> 后来 `showAge = false`，info 只依赖 `showAge / name`，`age` 不再是依赖。
>
> 如果不双向记录，`age` 的 Dep 里还留着这个 Watcher，之后改 age 会白白触发 info 重算。
>
> 双向记录后，Watcher 每次重新求值时可以遍历自己的 `deps` 数组，把新一轮没收集到的 Dep 从 subs 里剔除掉，保证依赖精确。"

### 🎤 追问 2

> "一个 Watcher 会重复收集同一个 Dep 吗？比如模板里 `{{ msg }} {{ msg }}` 用了两次。"

**答案**：
> "不会。Watcher 内部用 `depIds`（一个 Set）做去重：
>
> ```js
> addDep(dep) {
>   if (!this.depIds.has(dep.id)) {
>     this.depIds.add(dep.id)
>     this.deps.push(dep)
>     dep.addSub(this)
>   }
> }
> ```
>
> 每个 Dep 有唯一 id，Watcher 收集时先查 Set，重复的直接跳过。这样即使模板里同一个数据用了 100 次，Dep 里也只有这个 Watcher 一份。"

### 🎤 追问 3

> "Watcher 和 Dep 谁先创建？在实例化过程中什么时候串起来的？"

**答案**：
> "**Dep 先创建**——`initState` 阶段把 data 变成响应式对象时，每个属性都会生成一个 Dep，此时还没有任何 Watcher。
>
> **Watcher 是在 `$mount` 阶段创建的**：
> - 渲染 Watcher 由 mountComponent 创建，构造时立刻执行 `render` 函数
> - render 里访问了响应式数据，触发 getter，才把当前渲染 Watcher 收进对应的 Dep
>
> computed Watcher 在 `initComputed` 里创建，user Watcher 在 `initWatch` 里创建，都遵循同样的模式：**创建 Watcher → 执行 getter → 触发依赖收集**。"

### 🎤 追问 4（进阶）

> "组件销毁时，Watcher 和 Dep 会被回收吗？"

**答案**：
> "**不会自动回收**，需要手动解绑，否则会内存泄漏。
>
> Vue 在组件 `$destroy` 时会执行 `teardown`：
>
> ```js
> teardown() {
>   let i = this.deps.length
>   while (i--) {
>     this.deps[i].removeSub(this)   // 从每个 Dep 的 subs 里移除自己
>   }
> }
> ```
>
> 这也是为什么组件里用 `setInterval`、`addEventListener`、`$on` 别的组件事件时，必须在 `beforeDestroy` 里手动清理——那些不是 Vue 管的依赖，Vue 不知道该怎么解绑。"

---

## 第 3 题：nextTick 原理

### 🎤 主问

> "`this.$nextTick` 的原理是什么？为什么优先用微任务？"

**答案**：
> "`nextTick` 内部维护一个回调队列 `callbacks`。第一次调用时通过 `Promise.resolve().then(flushCallbacks)` 开启一个微任务，把回调队列一次性 flush。
>
> ```js
> function nextTick(cb) {
>   callbacks.push(cb)
>   if (!pending) {
>     pending = true
>     Promise.resolve().then(flushCallbacks)
>   }
> }
> ```
>
> 用微任务是因为微任务在**当前同步代码结束后、浏览器渲染前**触发。所有数据改动 → 一次性算出最终视图 → 浏览器只渲染一次。如果用宏任务，中间会插入浏览器的渲染流程，多一次无谓的重绘。"

### 🎤 追问 1

> "如果宿主环境不支持 Promise（比如 IE），Vue 怎么降级？"

**答案**：
> "Vue2 有一套降级链：
>
> 1. **Promise**（微任务，首选）
> 2. **MutationObserver**（微任务，兼容老 iOS/Android）
> 3. **setImmediate**（宏任务，只有 IE 有）
> 4. **setTimeout(fn, 0)**（宏任务，兜底）
>
> 前两个是微任务，后两个是宏任务。Vue2.5 之前更激进地用宏任务（有点像 React），但发现在某些场景会引起状态不一致的 bug（比如事件冒泡时中间穿插了渲染），Vue2.5 之后改回了'优先微任务'。"

### 🎤 追问 2

> "为什么在数据变化后立刻 `console.log(this.$el.innerText)` 拿到的还是旧值？"

**答案**：
> "因为 Vue 的更新是异步的。你改数据的那一刻，setter 只是把渲染 Watcher 塞进了队列，DOM 还没更新。
>
> 你的 `console.log` 是同步代码，紧跟在赋值语句后面执行，此时微任务队列还没轮到 flush，DOM 还是旧的。
>
> 正确姿势是 `await this.$nextTick()` 或放到 `nextTick` 回调里：
>
> ```js
> this.msg = 'new'
> await this.$nextTick()
> console.log(this.$el.innerText)   // 现在是新值
> ```
>
> 因为 `nextTick` 的回调会**排在渲染 Watcher 之后**——它们都在同一个微任务队列，先入队的先执行。"

### 🎤 追问 3

> "既然 nextTick 和渲染 Watcher 都用微任务，怎么保证 nextTick 的回调一定在 DOM 更新之后？"

**答案**：
> "**靠入队顺序**。
>
> 你写 `this.msg = 'new'` 时，setter 触发 → 渲染 Watcher 入队 → 队列没启动就用 `nextTick(flushSchedulerQueue)` 启动一个微任务。这时 `flushSchedulerQueue` 是 nextTick 的第一个回调。
>
> 紧接着你写 `this.$nextTick(cb)`，`cb` 排在 `flushSchedulerQueue` 之后。
>
> 微任务开始执行时，先跑 `flushSchedulerQueue`（DOM 更新完成），再跑你的 `cb`——所以拿到的是新的 DOM。
>
> 本质上，Vue 复用了 nextTick 作为**唯一的调度入口**，通过入队顺序保证时序。"

### 🎤 追问 4（进阶）

> "Vue3 的 nextTick 和 Vue2 有区别吗？"

**答案**：
> "实现上更简单了。Vue3 直接用 Promise，不再有降级链（现代浏览器和 Node 都原生支持）：
>
> ```js
> const resolvedPromise = Promise.resolve()
> let currentFlushPromise = null
>
> function nextTick(fn) {
>   const p = currentFlushPromise || resolvedPromise
>   return fn ? p.then(fn) : p
> }
> ```
>
> 而且 Vue3 的 nextTick 返回一个 Promise，可以直接 `await`。行为上更纯粹：'等下一次 DOM flush 完成'。
>
> 概念完全一致，只是抛弃了老浏览器兼容代码。"

---

## 第 4 题：computed vs watch

### 🎤 主问

> "`computed` 和 `watch` 有什么区别？computed 为什么能'缓存'？"

**答案**：
> "**区别**：
> - `computed` 是**派生值**，返回一个计算结果，用在模板或其他 computed 里；有缓存。
> - `watch` 是**副作用监听**，数据变化后执行一段逻辑（发请求、改另一个数据等）；没有返回值，也没有缓存。
>
> **computed 缓存原理**：
> computed 的本质是一个 `lazy: true` 的 Watcher，有个 `dirty` 标记。
> - 依赖变化时，Watcher 的 `update` 只把 `dirty = true`，不立刻重算。
> - 有人真正读它时，才调用 `evaluate()`：如果 dirty 就重新求值，然后置 `dirty = false`；不 dirty 就直接返回上次的 value。
>
> 所以只有'**依赖变化 + 有人访问**'两个条件同时满足才重算。"

### 🎤 追问 1

> "什么时候用 computed？什么时候用 watch？给个判断原则。"

**答案**：
> "**判断原则：这段逻辑最终产出一个值，还是执行一段副作用？**
>
> - 产出值 → computed。比如全名 = 姓 + 名、过滤后的列表、总价 = 单价 × 数量。
> - 执行副作用 → watch。比如路由变了发请求、搜索框变了防抖发请求、某状态变了触发弹窗。
>
> 另一个原则：**能用 computed 就别用 watch**。computed 更声明式，依赖关系清晰；watch 是命令式，容易写出'一个 watch 改了 A，A 又触发另一个 watch 改 B'的连锁反应，难维护。"

### 🎤 追问 2

> "computed 是 lazy 的，那如果这个 computed 没有被任何模板或者 watch 使用，它的 getter 会执行吗？"

**答案**：
> "**不会执行**，这就是 lazy 的价值。
>
> computed Watcher 创建时不像渲染 Watcher 立刻执行 getter，只是初始化 `dirty = true`，等着有人读。
>
> 如果你定义了一个 computed 但没在任何地方用到，它的 getter 一辈子不会执行。这在做条件性显示时很有价值——一个 computed 只在某个 v-if 分支下被用到，另一个分支下它就是白的，零开销。
>
> 但要注意：即使不执行 getter，computed Watcher 本身还是会占内存，不用的 computed 定义了也是浪费。"

### 🎤 追问 3

> "watch 里的 `deep: true` 和 `immediate: true` 分别做什么？deep 有什么代价？"

**答案**：
> "**`immediate: true`**：让 watch 在初始化时立刻用当前值执行一次回调。默认情况下 watch 只在数据**变化时**触发，初始化不算。
>
> **`deep: true`**：监听对象内部深层属性的变化。默认情况下 watch 只监听引用变化——`this.user = newUser` 会触发，但 `this.user.name = 'x'` 不会。
>
> **deep 的代价**：
> Vue 会**递归遍历这个对象的所有属性**（借用 getter 触发依赖收集），把当前 Watcher 加到每一层每一个属性的 Dep 里。
>
> 后果：
> 1. **初始化开销大**：对象越深，遍历成本越高。
> 2. **触发过于频繁**：只要深层任何一个属性变了都会触发回调，可能不是你想要的。
>
> 如果对象层级深、字段多，宁可拆成多个精确的 watch，或者用 computed + 明确的 key 路径 watch。"

### 🎤 追问 4（进阶）

> "有一段代码：computed 里返回一个新数组 `return arr.filter(x => x > 0)`，Vue 会做缓存吗？"

**答案**：
> "**会缓存 computed 本身的 value，但每次重算都会返回一个新数组引用。**
>
> - 如果 `arr` 依赖没变，多次读 computed 返回的是同一个数组引用（缓存命中）。
> - 一旦 `arr` 变了，dirty 变 true，下次读就重算，返回一个**全新的数组**。
>
> 这个'新数组引用'会导致一个坑：如果把这个 computed 传给子组件的 props，即使内容不变，只要触发了重算，引用就变了，子组件的 watch 会误触发。
>
> 解决方案：
> 1. 用 `deep: false` 的 watch 但通过 `JSON.stringify` 比较内容
> 2. 或者在子组件里用 `computed` 二次派生，隔离引用变化
> 3. Vue3 里可以用 `shallowRef` / `customRef` 精确控制
>
> 这也是为什么大项目里推荐**尽量让 computed 返回原始值或不变引用**（比如 pinia getter 里返回 primitive）。"

---

## 第 5 题：v-for 的 key

### 🎤 主问

> "`v-for` 里为什么必须写 `key`？用 `index` 当 key 有什么问题？"

**答案**：
> "Vue 的 diff 靠 `sameVnode(oldVnode, newVnode)` 判断'能否复用节点'，判断标准是 `tag === tag && key === key`。
>
> **没写 key**：Vue 只能按位置比对，中间插入/删除会导致大量节点被误复用或重建。
>
> **用 index 当 key**：跟没写 key 效果几乎一样。因为 index 是位置编号，数据顺序变了，同一个位置的 index 依然是 '0, 1, 2, 3...'，Vue 依然认为'这个位置的节点是同一个'，只是内容更新了。
>
> 后果：
> 1. **状态错位**：列表里 `<input>` 的输入值、`<video>` 的播放进度、组件的内部状态会跟着位置跑，不跟着数据跑。
> 2. **性能反而更差**：Vue 以为'节点复用了'，实际上把每个位置的所有属性都重新赋值了一遍。
>
> 正确做法：用**数据本身的唯一稳定 id** 当 key。"

### 🎤 追问 1

> "举个 index 当 key 出 bug 的具体例子。"

**答案**：
> "经典场景：可编辑列表。
>
> ```html
> <div v-for="(item, i) in list" :key="i">
>   <input v-model="item.name" />
>   <button @click="remove(i)">删除</button>
> </div>
> ```
>
> 假设列表是 `[A, B, C]`，用户在 B 的 input 里打了 'hello'。这时点删除 A：
>
> - 期望：列表变成 `[B, C]`，B 位置的 input 还是 'hello'。
> - 实际（用 index）：Vue 看到 key 是 0、1，认为位置 0 的节点复用了（虽然内部数据 A→B），只是把 v-model 绑定的值刷新一下。用户在 B 的 input 里输入的 'hello' 因为是 DOM 状态（不是 Vue 管的），**留在了 DOM 上没被清掉，反而覆盖到了新的 B 上**。
>
> 现象：删除 A 后，B 的 input 里显示的是用户之前输入的内容，或者干脆错行。这类 bug 在生产环境很难排查，因为看数据都正常。"

### 🎤 追问 2

> "既然 index 有坑，那什么情况下用 index 当 key 是 OK 的？"

**答案**：
> "**满足以下所有条件时可以用 index**：
> 1. 列表**只读**，不做增删排序（比如展示一个静态字典）。
> 2. 列表项**没有内部状态**（不是组件，不含 `<input>` 之类的 DOM 状态）。
> 3. 列表项**没有独立的 key**可用。
>
> 或者：如果连 `:key` 都不想写，且满足以上条件，Vue 会警告但不影响运行。
>
> 实践中一个折中方案：如果数据没有 id，可以用**内容 hash** 或 `id || content` 组合，比 index 稳。
>
> 反过来，只要列表可能增删排序、列表项包含 input 或组件，就必须用稳定 id。"

### 🎤 追问 3

> "key 除了 v-for，还有什么用途？"

**答案**：
> "两个高阶用法：
>
> **1. 强制重建组件**：
> ```html
> <UserForm :key="userId" :user="user" />
> ```
> 切换 userId 时，Vue 判定为不同节点，会销毁旧组件重新创建，触发新的生命周期。这在'详情页切换数据但组件内部有大量状态'的场景很有用。
>
> **2. 优化过渡动画**：
> ```html
> <transition><span :key="text">{{ text }}</span></transition>
> ```
> text 变化时因为 key 变了，Vue 认为是不同节点，触发离开 + 进入过渡。没有 key 的话就是同一个节点更新文本，不触发动画。
>
> 本质上 key 是**告诉 Vue 节点身份**的手段，能控制'复用 vs 重建'的决策。"

### 🎤 追问 4（进阶）

> "key 有性能开销吗？大列表用 key 会不会更慢？"

**答案**：
> "**有一点开销，但整体是净收益。**
>
> diff 遇到 key 不匹配时，Vue 会为剩余的老 children 建一个 `key → index` 的 Map，用来快速查找。这个 Map 的构造有 O(n) 的初始化成本。
>
> 但没 key 的话，Vue 只能按位置比对，无法识别'节点只是移动了'，会大量重建 DOM——真实 DOM 操作的成本远高于建 Map。
>
> 唯一真的会更慢的场景是：**列表完全不变化的静态渲染**。这时 key 相关的判断和 Map 构造是纯浪费。但这种场景本来就应该用 `v-once` 或者根本不用 v-for。
>
> 结论：**只要列表有更新，用 key 就是净收益，且用 id 类唯一 key 比 index 快**。"

---

## 第 6 题：模板编译

### 🎤 主问

> "Vue 的模板编译分几个阶段？`with(this)` 起什么作用？"

**答案**：
> "**三个阶段**：
> 1. **parse**：模板字符串 → AST（抽象语法树）。用正则匹配开始标签、结束标签、文本、插值，构建一棵树。
> 2. **optimize**：遍历 AST，把纯静态节点（不依赖响应式数据）打上 `static: true` 标记，diff 时可直接跳过。
> 3. **generate**：AST → render 函数字符串，再用 `new Function` 编译成真正的函数。
>
> 生成的 render 长这样：`with(this){return _c('div',[_v(_s(msg))])}`，其中 `_c` 是 createElement、`_v` 是文本 VNode、`_s` 是 toString。
>
> **`with(this)` 的作用**：让模板里写的 `msg` 能直接查到 `this.msg`。因为 with 会把 `this` 加入作用域链顶端，未声明的变量会先去 `this` 上找。这样编译产物简洁，也贴近开发者写模板时的心智。"

### 🎤 追问 1

> "编译在什么时候发生？运行时编译和预编译的区别？"

**答案**：
> "取决于用哪个 Vue 版本：
>
> - **完整版（vue.js）**：包含编译器，运行时编译。体积约 90kb+，性能有开销。适合快速原型或 CDN 引入的小页面。
> - **运行时版（vue.runtime.js）**：不含编译器，只能用预编译好的 render 函数。体积约 60kb，性能更好。
>
> `.vue` 单文件组件 + `vue-loader` 的项目，编译在**构建阶段**完成——webpack 打包时 vue-loader 就把 `<template>` 编译成 render 函数字符串，生产环境用运行时版即可。
>
> 好处：
> 1. 运行时体积小
> 2. 启动快，不用编译
> 3. 可以做更激进的编译时优化（Vue3 尤其明显）
>
> 官方推荐生产环境总是用预编译 + 运行时版。"

### 🎤 追问 2

> "`with(this)` 有性能问题吗？为什么 Vue3 抛弃了它？"

**答案**：
> "**是的，`with` 有两个问题**：
>
> 1. **严格模式禁用**：ES Module 默认严格模式，with 会直接报语法错误。而现代前端项目基本都是 ES Module。
> 2. **性能问题**：with 让引擎无法静态分析变量来源。看到 `msg`，引擎不知道是 with 作用域里的 `this.msg`、还是外层的局部变量、还是全局变量——只能运行时动态查找，无法做 JIT 优化。
>
> Vue3 改成参数解构：
>
> ```js
> function render(_ctx, _cache) {
>   return _createVNode('div', null, _ctx.msg)
> }
> ```
>
> 上下文 `_ctx` 作为第一个参数传进来，模板里的 `msg` 编译成 `_ctx.msg`，完全静态化。既符合严格模式，引擎也能做完整优化。"

### 🎤 追问 3

> "optimize 阶段的静态节点标记有什么用？Vue3 在这块升级了什么？"

**答案**：
> "**Vue2 的 optimize**：给纯静态节点（不含插值、不含 v-if/v-for、子节点也都是静态）打 `static: true`。patch 时遇到静态节点直接 return，跳过 diff。
>
> **Vue3 把编译时优化推到了极致**，做了三件事：
>
> 1. **静态提升（hoistStatic）**：静态节点直接提到 render 函数外层，只创建一次 VNode，多次渲染复用同一个对象。
>
>    ```js
>    const _hoisted = _createVNode('h1', null, 'static title')
>    function render() {
>      return _createVNode('div', null, [_hoisted, _createVNode('p', null, _ctx.msg)])
>    }
>    ```
>
> 2. **PatchFlag**：给动态节点打标记，说明'只有 class 是动态的'或'只有 text 是动态的'。patch 时只对比 flag 指定的部分。
>
> 3. **Block Tree**：把动态节点收集到一个扁平数组里。diff 时不用递归整棵树，只遍历这个数组。
>
> 结果：Vue3 的 diff 复杂度从 O(树的所有节点) 降到 O(动态节点数)。静态内容越多，收益越大。"

### 🎤 追问 4（进阶）

> "如果我在项目里手写 render 函数（不写 template），性能会更好吗？"

**答案**：
> "**Vue2 里会略好，Vue3 里反而可能更差。**
>
> Vue2：手写 render 跳过了编译阶段的运行时开销，如果用运行时版本，还是 template 更简洁；如果用完整版，手写 render 能省掉这次编译。但生产环境本来就该用预编译，差别可以忽略。
>
> Vue3 尤其不推荐手写 render：因为 Vue3 编译器做了大量编译时优化（静态提升、PatchFlag、Block Tree），这些优化**只有 template 编译出来的 render 才有**。手写 render 或者 JSX 是拿不到这些优化的。
>
> 例外场景：某些高动态需求（比如根据配置动态生成组件树、递归组件树）用 render/JSX 更灵活。这时的性能损失是可以接受的权衡。
>
> **通用建议**：能用 template 就用 template，让编译器帮你优化。"

---

## 第 7 题：异步更新队列

### 🎤 主问

> "Vue2 的异步更新队列是怎么工作的？为什么 Watcher 要按 id 排序？"

**答案**：
> "**工作流程**：
> 1. Watcher 触发 update 时不立刻执行，先调 `queueWatcher` 入队。
> 2. 用 `has[id]` 做去重：同一 Watcher 在一轮里只入队一次，避免重复更新。
> 3. 第一次入队时通过 `nextTick(flushSchedulerQueue)` 启动一个微任务。
> 4. 微任务里 flush 队列前，先按 id 升序排序。
> 5. 遍历执行每个 Watcher.run()。
>
> **为什么按 id 升序**：
> Watcher 的 id 是**创建顺序**，父组件先创建 id 小，子组件后创建 id 大。父组件先更新有两个好处：
> 1. 父组件更新时可能通过 v-if 干掉子组件——那子组件根本不用更新。
> 2. 保证数据流从上到下，符合 Vue 的单向数据流约束。
> 3. user Watcher 通常先于 render Watcher 创建，能保证 watch 回调在视图更新前拿到最新数据。"

### 🎤 追问 1

> "flush 过程中如果又有新的 Watcher 入队，怎么处理？"

**答案**：
> "**继续处理**，但有防死循环机制。
>
> flush 时用一个 `flushing` 标记表示当前正在 flush。这时新入队的 Watcher：
> - 如果 id 大于当前正在处理的 Watcher，正常追加到队尾。
> - 如果 id 小于当前正在处理的 Watcher（罕见，比如 user Watcher 里改父组件数据触发父组件重渲），会插入到合适位置保证顺序。
>
> 同时用一个循环计数器 `circular[id]`：同一个 Watcher 在一次 flush 里入队超过 100 次，就报 `You may have an infinite update loop` 警告并跳出。
>
> 经典触发场景：在 `updated` 钩子里改自己依赖的数据，就会陷入死循环。"

### 🎤 追问 2

> "去重是怎么实现的？为什么用对象而不是 Set？"

**答案**：
> "Vue2 用的是普通对象：
>
> ```js
> const has = {}
> function queueWatcher(watcher) {
>   const id = watcher.id
>   if (has[id] != null) return
>   has[id] = true
>   queue.push(watcher)
> }
> ```
>
> 为什么不用 Set：
> 1. **历史原因**：Vue2 要兼容 IE9+，早期 Set 支持不完美。
> 2. **性能考虑**：以数字 id 作为对象 key，V8 会优化成快速属性访问，性能接近数组。Set 在小规模场景反而略慢。
>
> Vue3 也是类似做法——用 Set 存待执行的 job，因为 Set.has 更直观。
>
> 关键点是：**去重的对象是 Watcher（不是 Dep 也不是 update 函数）**，一个 Watcher 一轮只跑一次 run。"

### 🎤 追问 3

> "同一个数据在一次事件里改了 100 次，setter 触发了 100 次，视图会渲染几次？"

**答案**：
> "**渲染 1 次。**
>
> 每次 setter 都会调 `dep.notify()`，遍历 subs 让每个 Watcher 入队。但 `has[id]` 去重后，同一个渲染 Watcher 只入队一次。
>
> 100 次 setter → 100 次 notify → 但 Watcher 只入队 1 次 → 1 次微任务 → 1 次 render + patch → 1 次真实 DOM 更新。
>
> 但要注意，setter 本身的 100 次执行还是有开销的（每次都要遍历 subs），只是最终的 DOM 更新被合并了。
>
> 如果需要极端优化（比如高频拖拽），可以用防抖节流从源头限制 setter 触发次数。"

### 🎤 追问 4（进阶）

> "user Watcher（watch 回调）和渲染 Watcher，谁先执行？"

**答案**：
> "**默认情况下 user Watcher 先执行**，因为 user Watcher 通常在 `initWatch` 阶段（`created` 之前）创建，id 比渲染 Watcher（`$mount` 时创建）小。
>
> 好处：watch 回调可能会修改其他数据，希望这些修改反映到最终视图上。让 watch 先跑完，最后一次统一渲染。
>
> **但可以通过 `flush` 选项控制**（Vue3 更完善，Vue2.7+ 也支持）：
> - `flush: 'pre'`（默认）：DOM 更新前执行，watch 里访问 DOM 是旧的
> - `flush: 'post'`：DOM 更新后执行，watch 里访问 DOM 是新的
> - `flush: 'sync'`：同步执行，setter 触发时立刻跑，不进队列（慎用，可能引发死循环）
>
> 这是 Vue3 Composition API 里非常常用的一个选项，很多 UI 库的自动聚焦、滚动定位逻辑靠 `flush: 'post'` 实现。"

---

## 第 8 题：Virtual DOM 的价值

### 🎤 主问

> "Virtual DOM 一定比真实 DOM 操作快吗？它的价值到底在哪？"

**答案**：
> "**不一定更快，某些场景反而更慢。** VDOM 有生成 VNode + diff 的额外开销。单次精确的 DOM 操作，直接 `element.className = 'x'` 肯定比走 render + diff + patch 快。
>
> VDOM 的真正价值不在'比原生快'，而在于：
>
> 1. **批量合并更新**：一轮同步代码里改 100 次数据，最后只 patch 一次。手写 DOM 很难做到这种自动合并。
> 2. **精确 diff**：只更新变化部分，避免整体重绘或整棵子树重建。
> 3. **声明式编程**：开发者只描述'页面应该长啥样'，不用写'怎么从旧的变成新的'。心智负担极大降低。
> 4. **跨平台**：VNode 是纯 JS 对象，跟 DOM 解耦。换一套渲染器就能跑在 Weex、小程序、Canvas、终端。
> 5. **可维护性**：命令式 DOM 操作在大项目里维护成本极高，VDOM + 组件化让代码可测试、可组合。
>
> 一句话：**VDOM 是用可控的性能换来了开发效率、跨平台能力和可维护性。**"

### 🎤 追问 1

> "跨平台这个能不能展开讲？具体怎么跨的？"

**答案**：
> "核心是**渲染器和运行时解耦**。VDOM 描述的只是'页面结构'，把 VNode 变成真实节点由一个叫 `nodeOps` 的适配层决定。
>
> Web 平台的 nodeOps 大概长这样：
>
> ```js
> const nodeOps = {
>   createElement: tag => document.createElement(tag),
>   createText: text => document.createTextNode(text),
>   insert: (parent, node, ref) => parent.insertBefore(node, ref),
>   remove: (parent, node) => parent.removeChild(node),
>   setText: (node, text) => node.textContent = text,
> }
> ```
>
> Weex 平台就把这些接口换成 native 的 UI 组件操作；小程序平台换成小程序节点树 API。
>
> 同一份 render 函数、同一套 diff 算法、同一套响应式，换套 nodeOps 就能跑在任何平台。
>
> Vue3 把这个抽象做得更彻底，直接暴露了 `createRenderer` API，让第三方能自定义渲染器。React Native、uni-app、Taro、Ink（终端 UI）都是这个思路。"

### 🎤 追问 2

> "既然 VDOM 有开销，Svelte 这些无 VDOM 框架不是更好吗？"

**答案**：
> "**它们走的是另一条路——编译时确定更新路径**，各有利弊。
>
> **Svelte**：编译阶段就分析出'这个数据变化会影响哪个 DOM 节点'，直接生成精确的更新代码。运行时根本没有 diff 环节。
>
> **Solid**：细粒度响应式，每个 signal 直接绑定到对应的 DOM 操作。数据变了直接执行对应的更新，不重跑组件。
>
> **优势**：极致性能，尤其在细粒度更新场景下。
>
> **代价**：
> 1. **动态性受限**：编译时能分析的模式有限，很难支持 JSX 那种自由拼装组件的写法（Solid 通过 hyperscript 部分解决）。
> 2. **跨平台弱**：没有 VNode 这层中间表示，跨平台不容易。
> 3. **调试复杂**：编译产物远离源代码，出问题排查更难。
>
> **Vue3 的选择是中间路线**：保留 VDOM（灵活性 + 跨平台），用编译时优化（PatchFlag、静态提升）尽可能减少运行时 diff 开销。既有 Svelte 级别的性能，也保留了 React 级别的动态性。"

### 🎤 追问 3

> "手写 render 函数（h 函数）比 template 有优势吗？"

**答案**：
> "**灵活性有优势，性能反而可能更差。**
>
> **h 函数的场景**：
> - 递归组件（比如渲染树形结构）
> - 根据配置动态生成组件（比如 form generator）
> - 高阶组件、函数式组件
> - 需要完全掌控 render 逻辑（比如自定义 Provider）
>
> **性能上**：
> - Vue2：手写 render 跳过运行时编译，用完整版时略快；但生产环境本来就应该预编译，差别不大。
> - Vue3：手写 render 或 JSX **拿不到编译器优化**（静态提升、PatchFlag、Block Tree）。所有节点都被当动态节点处理，性能反而比 template 差。
>
> **推荐做法**：能用 template 就用 template，编译器会自动做优化。只有 template 表达不了的场景（真正动态生成）才用 h 函数。"

### 🎤 追问 4（进阶）

> "React 和 Vue 的 VDOM 有什么区别？"

**答案**：
> "**核心差异是更新粒度和策略**：
>
> **React**：
> - 组件级更新：一个组件状态变了，整个组件重新执行 render 函数，生成新的整棵子树 VDOM。
> - 靠 Fiber + 时间切片处理大更新
> - 手动优化：`memo`、`useMemo`、`useCallback` 避免不必要的重渲染
> - 优点：心智模型简单（每次都重跑），支持并发模式
> - 缺点：默认容易过度渲染
>
> **Vue**：
> - 组件级 + 依赖追踪：只有依赖的响应式数据变化时才重新 render。
> - 组件内部通过 diff 精确到节点
> - Vue3 的编译时优化直接把 diff 缩到最小
> - 优点：默认高性能，不需要手动 memo
> - 缺点：响应式系统本身有心智负担
>
> **本质**：React 是'重跑 + 手动优化'，Vue 是'追踪 + 编译优化'。两条路都能到达高性能，但开发体验差别很大。"

---

## 第 9 题：双端 diff vs 快速 diff

### 🎤 主问

> "Vue2 双端 diff 算法的核心思路是什么？说一下它比不上 Vue3 快速 diff 的地方。"

**答案**：
> "**双端 diff 的核心是四指针**：新旧 children 数组各设首尾两个指针（`oldStart / oldEnd / newStart / newEnd`）。
>
> 每一轮循环依次尝试四种命中：
> 1. `oldStart` vs `newStart` 相同 → 都往右挪
> 2. `oldEnd` vs `newEnd` 相同 → 都往左挪
> 3. `oldStart` vs `newEnd` 相同 → 老节点从头移到尾
> 4. `oldEnd` vs `newStart` 相同 → 老节点从尾移到头
>
> 都不命中 → 剩下的 old children 建 `key → index` Map，用 newStart 的 key 查找可复用节点。
>
> 循环结束：老的有剩全删，新的有剩全插。
>
> **双端 diff 的软肋**：**DOM 移动次数不是最优**。某些乱序场景下会做多次不必要的移动。
>
> **Vue3 快速 diff 的改进**：借鉴 ivi/inferno，先剥掉头尾公共部分，中间乱序用**最长递增子序列（LIS）** 算法找出'相对位置没变的节点',这些不用移动。最终 DOM 移动次数是理论最优。"

### 🎤 追问 1

> "为什么双端 diff 选择头尾夹逼？不是一个方向遍历更简单吗？"

**答案**：
> "**因为真实用户操作往往是从两端开始的**：
>
> - 头部插入（unshift）
> - 尾部追加（push）
> - 首尾对调
> - 反转列表
>
> 单端遍历（早期 React 或旧算法）遇到'头部插入一个元素'的场景，第一步比对就发现 old[0] ≠ new[0]，然后错位继续比 old[0] vs new[1]…最终判定'每个位置都变了'，触发 n 次 DOM 移动。
>
> 双端夹逼从两头同时试探，遇到'头部插入'时，尾部会立刻命中相同节点，直接把头部当成新增，一次搞定。
>
> 这是一个**基于常见用户操作模式的启发式优化**。虽然理论上不是最优，但在大多数真实场景下够快、够简单。"

### 🎤 追问 2

> "举个具体例子说明双端 diff 不是最优。"

**答案**：
> "看这个场景：
>
> ```
> 老：[A, B, C, D, E]
> 新：[A, B, E, C, D]
> ```
>
> 变化其实很简单——把 E 从末尾移到 C 之前，**理论上只需要 1 次 DOM 移动**。
>
> 但双端 diff 的执行过程：
> 1. oldStart=A vs newStart=A ✓ 都右移
> 2. oldStart=B vs newStart=B ✓ 都右移
> 3. oldStart=C vs newStart=E ✗
> 4. oldEnd=E vs newEnd=D ✗
> 5. oldStart=C vs newEnd=D ✗
> 6. oldEnd=E vs newStart=E ✓ 命中'尾头相同' → E 从尾移到头
> 7. 继续处理 C 和 D…
>
> 最终会多次移动 C、D、E，实际做了 3~4 次 DOM 操作。
>
> **理论最优只需要 1 次**，双端 diff 做不到这个最优。这就是 Vue3 引入 LIS 的动机。"

### 🎤 追问 3

> "Vue3 的快速 diff 算法完整流程讲一下。"

**答案**：
> "**分五步**：
>
> **1. 剥离公共前缀**：从左往右比，遇到不同的就停。
> ```
> 老：A B [C D E F]
> 新：A B [C E F D]     ← 剥掉 A B 后处理中间
> ```
>
> **2. 剥离公共后缀**：从右往左比，遇到不同的就停。
> ```
> 中间待处理：
> 老：[C D E F]
> 新：[C E F D]
> 剥后缀比不出公共部分（D ≠ F），继续第 3 步。
> ```
>
> **3. 处理简单情况**：
> - 老已处理完 → 剩下的新节点全部新增
> - 新已处理完 → 剩下的老节点全部删除
>
> **4. 中间乱序部分**：
> - 建 `key → newIndex` Map
> - 遍历老 children，构造 `newIndexToOldIndexMap[newIdx] = oldIdx + 1`（用 0 标记'没匹配到，要删除'）
> - 同时收集需要新增和删除的节点
>
> **5. 移动节点**：
> - 对 `newIndexToOldIndexMap` 跑一遍**最长递增子序列**算法
> - LIS 里的节点 = 相对位置没变的 = 不需要移动
> - 不在 LIS 里的节点 = 需要移动
>
> 最终 DOM 移动次数 = 中间节点数 - LIS 长度，理论最优。"

### 🎤 追问 4（进阶）

> "为什么'递增位置就不用移动'？直觉上讲讲。"

**答案**：
> "想象把节点排成一排，每个节点头上写着它在老数组里的下标：
>
> ```
> 新数组： B  C  E  A  D
> 老下标： 1  2  4  0  3
> ```
>
> 如果这些节点在老数组里也是按这个顺序排列的（下标递增），说明它们的**相对位置在两个数组里是一致的**。它们像一根不动的骨架，其他节点绕过它们插进来就行。
>
> 上面这个例子里，递增子序列是 `[1, 2, 4]`（对应新数组的 `B C E`）。意思是 B C E 三个的相对顺序在老数组和新数组里是一致的，它们**不用挪，只是被别的节点绕过**。
>
> 只需要移动 A 和 D 两个节点：
> - A（老下标 0）：从最前面移到 E 后面
> - D（老下标 3）：从 D 位置移到 A 后面
>
> 两次 DOM 移动搞定，比双端 diff 少。
>
> **LIS 越长，需要移动的节点越少**——所以要找最长的那个。这就是最长递增子序列在这里的意义。"

---

## 第 10 题：Vuex 原理

### 🎤 主问

> "Vuex 的 state 为什么是响应式的？为什么强制 mutation 必须是同步的？"

**答案**：
> "**state 响应式**：Vuex 内部**偷偷 `new Vue()`**，把 state 挂到这个 Vue 实例的 data 上：
>
> ```js
> this._vm = new Vue({
>   data: { $$state: options.state },
>   computed: wrappedGetters
> })
> ```
>
> 这样 state 自动获得 Vue 的响应式能力。组件访问 `this.$store.state` 时走 getter 触发依赖收集，state 变了组件自动 rerender。getters 也是一样，挂到内部 Vue 实例的 computed 上，天然有缓存。这就是 Vuex '寄生'在 Vue 上的巧妙设计。
>
> **mutation 必须同步**：
> 1. 所有 state 变化必须通过 mutation → 有统一入口
> 2. devtools 通过 hook 记录 mutation 的调用时机 + 拍 state 快照
> 3. 如果 mutation 里有异步，触发那一刻 state 还没变，快照对不上；等异步完成 state 变了，又没有对应 mutation 记录 → **状态变化凭空发生，devtools 无法追踪**
>
> 所以异步逻辑必须放到 action 里，action 内部可以随意 async/await，但最终通过 `commit` 触发同步 mutation 来改 state。"

### 🎤 追问 1

> "Vuex 是怎么让每个组件都能 `this.$store` 访问到的？"

**答案**：
> "通过 **`Vue.mixin` 全局注入 `beforeCreate` 钩子**：
>
> ```js
> Vue.mixin({
>   beforeCreate() {
>     if (this.$options.store) {
>       // 根组件传了 store
>       this.$store = this.$options.store
>     } else if (this.$parent && this.$parent.$store) {
>       // 子组件从父组件继承
>       this.$store = this.$parent.$store
>     }
>   }
> })
> ```
>
> 根组件通过 `new Vue({ store })` 传入 store，然后每个子组件在 `beforeCreate` 阶段从父组件复制引用。整棵组件树上所有组件的 `this.$store` 都指向同一个 store 实例。
>
> 这个'根组件挂载 → 子组件继承'模式是 Vue 生态库的标准做法。Vue Router 也是完全一样的思路（挂 `this.$router` 和 `this.$route`）。"

### 🎤 追问 2

> "action 和 mutation 到底谁调用谁？commit 和 dispatch 有什么区别？"

**答案**：
> "**调用关系**：组件 → action → mutation → state。action 是中间层，可以做异步和逻辑组合。
>
> **调用方式**：
> - `commit('mutationName', payload)`：**同步**调用 mutation，直接改 state
> - `dispatch('actionName', payload)`：**异步**调用 action，返回 Promise
>
> **典型用法**：
>
> ```js
> // store 定义
> mutations: {
>   SET_USER(state, user) { state.user = user }  // 只干一件事：改 state
> },
> actions: {
>   async fetchUser({ commit }, id) {
>     const user = await api.getUser(id)         // 异步
>     commit('SET_USER', user)                    // 通过 commit 改 state
>   }
> }
>
> // 组件里
> this.$store.dispatch('fetchUser', 123)
> ```
>
> **规则**：
> - 组件里绝大多数场景用 `dispatch`（更灵活，能异步）
> - action 里用 `commit` 触发 mutation
> - 不允许在组件里直接改 state（约定，devtools 会警告）
>
> **另一个区别**：mutation 用**大写下划线**命名是社区惯例（区分同步 vs 异步）。"

### 🎤 追问 3

> "modules 是怎么组织的？namespace 怎么工作？"

**答案**：
> "**modules 让 store 可以拆成多个子 store**，每个负责一部分状态：
>
> ```js
> const store = new Vuex.Store({
>   modules: {
>     user: userModule,      // this.$store.state.user
>     cart: cartModule       // this.$store.state.cart
>   }
> })
> ```
>
> **不加 namespace 时**：所有 mutation/action/getter 挂在**全局**，直接 `commit('SET_USER')` 就能调 user 模块的 mutation。缺点是不同模块的 mutation 重名会冲突。
>
> **加 namespace 时**（`namespaced: true`）：mutation/action 名字自动加模块前缀，`commit('user/SET_USER')`。
>
> **实现原理**：
> - Vuex 内部有一个 `ModuleCollection` 类，把 modules 递归成一棵树。
> - `installModule` 递归安装每个模块，把它的 state 挂到父 state 的对应 key 下，mutation/action 注册到全局的 `_mutations` / `_actions` 表里（带 namespace 前缀）。
> - state 树最终是一棵嵌套对象，通过 Vue 的响应式一次性变成响应式。
>
> **实际用起来**：
> ```js
> // 组件里
> this.$store.commit('user/SET_USER', payload)
> this.$store.dispatch('cart/checkout')
> // 或用 mapMutations、mapActions 简化
> ```
>
> namespace 是 Vuex 组织大型应用的关键机制。"

### 🎤 追问 4（进阶）

> "Vuex 4 和 Pinia 对这些设计做了什么改变？"

**答案**：
> "**Vuex 4** 是为了适配 Vue3：
> - Vue3 没有 Vue 构造函数，`new Vue()` 那套 hack 用不了了。
> - 改用 `reactive()` 直接把 state 变成响应式对象。
> - API 尽量保持不变，方便从 Vue2 迁移。
>
> **Pinia** 是 Vue 官方推荐的下一代方案，做了几个重要改变：
>
> 1. **去掉 mutation**：Proxy 能拦住直接赋值，devtools 也升级了追踪机制，直接改 state 也能被记录。`store.count++` 就完事，不用 commit。
>
> 2. **扁平化 store**：不再有 modules 嵌套，每个 store 独立定义、独立使用。多个 store 需要交互时直接 import 即可。
>
> 3. **完整的 TypeScript 支持**：Vuex 的类型体验一直被诟病（modules + namespace + mapXxx 的类型推导极其复杂）。Pinia 用 setup 函数式的定义天生类型友好。
>
> 4. **Composition API 风格**：
>    ```js
>    export const useUserStore = defineStore('user', () => {
>      const name = ref('')
>      const fullName = computed(() => `Mr. ${name.value}`)
>      function setName(n) { name.value = n }
>      return { name, fullName, setName }
>    })
>    ```
>
> **本质改变**：从'全局 store + 强约束'变成'多个小 store + 弱约束'。响应式和单向数据流的核心思想没变，但心智负担大幅降低。
>
> Vue3 项目应该直接用 Pinia，不推荐用 Vuex。"

---

## 面试节奏建议

**主问 → 追问 1 → 追问 2 → 追问 3 → 追问 4** 这个层级：
- 答完主问 = 60 分，及格
- 答完追问 1、2 = 75 分，中级前端标准
- 答完追问 3 = 85 分，高级前端标准
- 答完追问 4 = 95 分，能进大厂核心项目组

**准备策略**：
1. 先把每题的**主问答案背下来**，保证及格。
2. 然后针对 4~5 个自己最有把握的题，把追问 1~3 也吃透。
3. 追问 4 通常是'进阶开放题'，只需要有基本方向即可，别硬背。
4. 面试前把每题的**记忆锚点**过一遍：

| 题号 | 锚点 |
|---|---|
| 1 | defineProperty + 递归 + 3 缺陷 |
| 2 | Dep.target + 双向记录 |
| 3 | 微任务队列 + 入队顺序 |
| 4 | lazy Watcher + dirty 标记 |
| 5 | sameVnode(tag, key) + input 错位 bug |
| 6 | parse-optimize-generate + with(this) |
| 7 | 队列 + 去重 + id 排序 |
| 8 | 跨平台 nodeOps + 编译时优化 |
| 9 | 双端夹逼 + 最长递增子序列 |
| 10 | 偷偷 new Vue() + devtools 快照 |

**心态提示**：
- 面试官追问不是刁难，是在探边界。**答不上就直说'这块我了解得不深'**，比硬编强 100 倍。
- 能把主问答完整、逻辑清楚，就已经比 70% 的候选人强了。
- **画得出全景图 + 讲得出为什么** > 记住所有源码细节。

祝你面试顺利。
