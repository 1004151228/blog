# Vue2 源码解析（大白话 + 简化轮子代码版）

> 用最少的代码、最口语化的解释，把 Vue2 的核心机制讲透。
> 目标：读完这份文档 + 亲手敲一遍简化代码，你就能看懂 Vue2 源码。

---

## 目录

- [一、先问一个灵魂问题](#一先问一个灵魂问题)
- [二、响应式核心：数据劫持](#二响应式核心数据劫持)
- [三、Dep + Watcher：依赖收集与派发更新](#三dep--watcher依赖收集与派发更新)
- [四、Observer：把普通对象变成响应式](#四observer把普通对象变成响应式)
- [五、数组的特殊处理：为什么要重写 7 个方法](#五数组的特殊处理为什么要重写-7-个方法)
- [六、异步更新队列 & nextTick](#六异步更新队列--nexttick)
- [七、虚拟 DOM 与简易 Diff](#七虚拟-dom-与简易-diff)
- [八、模板编译原理](#八模板编译原理)
- [九、Vue 实例生命周期全景](#九vue-实例生命周期全景)
- [十、三种 Watcher 与 computed 缓存原理](#十三种-watcher-与-computed-缓存原理)
- [十一、Virtual DOM 与跨平台](#十一virtual-dom-与跨平台)
- [十二、Vuex 工作原理](#十二vuex-工作原理)
- [十三、项目问题定位诊断手册](#十三项目问题定位诊断手册)
- [十四、学习目标 ↔ 源码位置对照表](#十四学习目标--源码位置对照表)
- [十五、深挖路径与练手项目](#十五深挖路径与练手项目)

---

## 一、先问一个灵魂问题

你写 Vue 的时候是不是这样？

```js
this.message = 'hello'
```

页面上"啪"地一下就变了。你有没有想过：**你只是改了一个普通的 JS 变量而已，凭什么页面知道要更新？**

`this.message = 'hello'` 本质上就是给一个对象的属性赋值。JS 引擎才不会主动通知任何人。所以问题就变成了:

> **Vue 是怎么"偷偷"知道你改了数据的？**

答案就四个字：**数据劫持**。

---

## 二、响应式核心：数据劫持

### 打个比方

想象一下你家里装了个智能门铃。以前你家门是普通门,谁进出没人知道。装了门铃后,只要有人碰门,门铃就"叮咚"响一声通知你。

Vue2 干的就是这事——它给你每一个数据属性都装了个"门铃"。

用到的 JS API 叫 `Object.defineProperty`：

```js
let data = { message: '' }
let realValue = data.message

Object.defineProperty(data, 'message', {
  get() {
    console.log('有人来读我了！')
    return realValue
  },
  set(newVal) {
    console.log('有人改我了！新值是：', newVal)
    realValue = newVal
    // 就在这里，我们可以去更新视图！
  }
})

data.message         // 触发 get: "有人来读我了！"
data.message = 'hi'  // 触发 set: "有人改我了！新值是：hi"
```

只要有人读或者改 `data.message`，我们就能拦截到。**这就是 Vue2 响应式的第一块地基。**

在 Vue 源码里，这个逻辑被封装成一个函数叫 `defineReactive`。

---

## 三、Dep + Watcher：依赖收集与派发更新

光有门铃还不够——数据被改了以后,Vue 该通知谁去更新页面?

Vue 搞了两个角色：

- **Dep（依赖收集器）** 就像每个数据身边的"小秘书",手里拿着一本通讯录。
- **Watcher（观察者）** 就像"订阅了这个数据的人",比如"页面上显示 message 的那个 DOM 节点"。

### 流程

1. **收集依赖（getter 触发时）**：页面首次渲染,读到了 `data.message`,触发 getter。小秘书 Dep 把当前正在渲染的 Watcher 记到通讯录里。
2. **派发更新（setter 触发时）**：你改了 `data.message = 'hi'`,触发 setter。小秘书翻通讯录挨个通知：`dep.notify()`。
3. **Watcher 收到通知,执行更新**：重新渲染对应的视图。

一句话总结：

> **getter 里收集依赖,setter 里派发更新。**

### 代码实现

```js
let uid = 0
class Dep {
  constructor() {
    this.id = uid++
    this.subs = []   // 通讯录
  }
  depend() {
    if (Dep.target) {
      Dep.target.addDep(this)
    }
  }
  notify() {
    this.subs.slice().forEach(watcher => watcher.update())
  }
  addSub(sub) { this.subs.push(sub) }
}
Dep.target = null   // 全局唯一的"当前 Watcher"

class Watcher {
  constructor(getter, cb) {
    this.getter = getter
    this.cb = cb
    this.deps = []
    this.depIds = new Set()
    this.get()   // 立即执行一次,触发依赖收集
  }
  get() {
    Dep.target = this
    this.value = this.getter()
    Dep.target = null
  }
  addDep(dep) {
    if (!this.depIds.has(dep.id)) {
      this.depIds.add(dep.id)
      this.deps.push(dep)
      dep.addSub(this)
    }
  }
  update() {
    queueWatcher(this)   // 入队,下一节讲
  }
  run() {
    const newVal = this.getter()
    this.cb && this.cb(newVal, this.value)
    this.value = newVal
  }
}
```

### 依赖精确性

Watcher 每次重新求值都会**先清空旧依赖再重新收集**。这就是为什么下面这段代码不会有多余的更新：

```js
computed: {
  info() {
    return this.showAge ? `${this.name}:${this.age}` : this.name
  }
}
```

当 `showAge = false` 时,`age` 就不再是 info 的依赖了。后续 `age` 变化不会触发 info 重算。

---

## 四、Observer：把普通对象变成响应式

**大白话**：给对象每个属性装门铃,读时记一笔,写时通知一声。

```js
function defineReactive(obj, key, val) {
  observe(val)                 // 深度响应式
  const dep = new Dep()        // 每个属性配一个小秘书

  Object.defineProperty(obj, key, {
    get() {
      if (Dep.target) dep.depend()
      return val
    },
    set(newVal) {
      if (newVal === val) return
      val = newVal
      observe(newVal)          // 新值也要响应式
      dep.notify()
    }
  })
}

function observe(obj) {
  if (!obj || typeof obj !== 'object') return
  Object.keys(obj).forEach(key => defineReactive(obj, key, obj[key]))
}
```

### 跑一下

```js
const data = { name: '张三', age: 18 }
observe(data)

new Watcher(
  () => `${data.name} 今年 ${data.age} 岁`,
  (newVal) => console.log('视图更新：', newVal)
)

data.name = '李四'
```

### 性能痛点

Vue2 一上来就递归遍历整个 data,每一层都装门铃。**数据越大,初始化越慢**。这也是 Vue3 改用 Proxy 的原因之一——懒代理,用到才装。

---

## 五、数组的特殊处理：为什么要重写 7 个方法

`Object.defineProperty` 拦不住 `arr[0] = 1`、`arr.push(x)` 这类操作,Vue2 只能"魔改"数组的原型方法。

```js
const arrayProto = Array.prototype
const arrayMethods = Object.create(arrayProto)

const methodsToPatch = ['push', 'pop', 'shift', 'unshift', 'splice', 'sort', 'reverse']

methodsToPatch.forEach(method => {
  const original = arrayProto[method]
  Object.defineProperty(arrayMethods, method, {
    value: function mutator(...args) {
      const result = original.apply(this, args)
      let inserted
      if (method === 'push' || method === 'unshift') inserted = args
      else if (method === 'splice') inserted = args.slice(2)
      if (inserted) inserted.forEach(observe)
      this.__ob__.dep.notify()
      return result
    }
  })
})
```

### 这解释了 Vue2 两个经典坑

1. `this.arr[0] = 'x'` **不会**触发更新(下标赋值拦不住) → 用 `Vue.set` 或 `splice`
2. `this.obj.newKey = 'x'` **不会**触发更新(新属性没装门铃) → 用 `Vue.set`

Vue3 用 Proxy 就没这毛病,因为 Proxy 是拦"整个对象的一切操作"。

---

## 六、异步更新队列 & nextTick

**大白话**：改 100 次数据,只更新 1 次视图。原理：**Set 去重 + 微任务批处理**。

```js
const queue = []
const has = {}
let waiting = false

function queueWatcher(watcher) {
  const id = watcher.id
  if (has[id]) return          // 同一 Watcher 只入队一次
  has[id] = true
  queue.push(watcher)
  if (!waiting) {
    waiting = true
    nextTick(flushSchedulerQueue)
  }
}

function flushSchedulerQueue() {
  queue.sort((a, b) => a.id - b.id)   // 父组件先于子组件更新
  for (let i = 0; i < queue.length; i++) {
    const w = queue[i]
    has[w.id] = false
    w.run()
  }
  queue.length = 0
  waiting = false
}

// nextTick 实现
const callbacks = []
let pending = false

function nextTick(cb) {
  callbacks.push(cb)
  if (!pending) {
    pending = true
    Promise.resolve().then(flushCallbacks)   // 优先微任务
  }
}
function flushCallbacks() {
  pending = false
  const copies = callbacks.slice()
  callbacks.length = 0
  copies.forEach(cb => cb())
}
```

### 关键问答

**为什么用微任务?** 微任务在当前同步代码执行完后、浏览器渲染前触发,能保证:"所有数据操作走完 → 一次性算出最终视图 → 浏览器渲染"。

**为什么按 id 升序?** Watcher id 是创建顺序,父组件先创建 id 小。父组件先更新可以避免子组件不必要的更新(比如父组件更新后 `v-if` 干掉子组件)。

**flushing 中又有新 Watcher 入队?** 继续处理,但超过 100 次会报"You may have an infinite update loop"。

---

## 七、虚拟 DOM 与简易 Diff

**大白话**：真实 DOM 太贵,先用 JS 对象描述"页面长啥样",前后对比找差异,只改变化的部分。

### VNode 长啥样

```js
// <div class="box"><p>hello</p></div>
const vnode = {
  tag: 'div',
  data: { class: 'box' },
  children: [
    { tag: 'p', data: {}, children: [], text: 'hello' }
  ]
}

function h(tag, data, children) {
  return { tag, data, children }
}
```

### 首次渲染

```js
function createElm(vnode) {
  if (vnode.tag) {
    vnode.el = document.createElement(vnode.tag)
    vnode.children.forEach(child => vnode.el.appendChild(createElm(child)))
  } else {
    vnode.el = document.createTextNode(vnode.text)
  }
  return vnode.el
}
```

### patch + diff

```js
function patch(oldVnode, newVnode) {
  if (sameVnode(oldVnode, newVnode)) {
    patchVnode(oldVnode, newVnode)
  } else {
    const parent = oldVnode.el.parentNode
    parent.insertBefore(createElm(newVnode), oldVnode.el)
    parent.removeChild(oldVnode.el)
  }
}

function sameVnode(a, b) {
  return a.tag === b.tag && a.key === b.key
}

function patchVnode(oldVnode, newVnode) {
  const el = newVnode.el = oldVnode.el
  if (newVnode.text) {
    if (newVnode.text !== oldVnode.text) el.textContent = newVnode.text
  } else {
    updateChildren(el, oldVnode.children, newVnode.children)
  }
}
```

### 双端 diff 命中场景

用左右两个指针,分别指向新旧 children 的头尾:

```
oldStart ←→ oldEnd
newStart ←→ newEnd

依次尝试：
1. oldStart vs newStart 相同 → 都往右挪
2. oldEnd   vs newEnd   相同 → 都往左挪
3. oldStart vs newEnd   相同 → 老节点从头移到尾
4. oldEnd   vs newStart 相同 → 老节点从尾移到头
5. 都不匹配 → 用 key 建索引表,去老数组里找
```

### 为什么 v-for 一定要写 key

`sameVnode` 靠 `tag + key` 判断是否同节点。没 key 的话,Vue 只能按位置比对,一插入/删除中间元素就会导致大面积重新创建 DOM。**用稳定唯一 id,别用 index。**

---

## 八、模板编译原理

**大白话**：三步走 —— 解析成 AST → 优化 → 生成代码字符串。

```
<div>{{ msg }}</div>
       ↓ parse
   AST 树
       ↓ optimize（标记静态节点）
   带标记的 AST
       ↓ generate
   with(this){ return _c('div', [_v(_s(msg))]) }
       ↓ new Function
   render 函数
```

### parse（极简版）

```js
function parse(template) {
  const startTagReg = /^<([a-zA-Z][\w]*)([^>]*)>/
  const endTagReg = /^<\/([a-zA-Z][\w]*)>/
  const stack = []
  let root = null
  let html = template.trim()

  while (html) {
    if (html.startsWith('</')) {
      const match = html.match(endTagReg)
      stack.pop()
      html = html.slice(match[0].length)
    } else if (html.startsWith('<')) {
      const match = html.match(startTagReg)
      const node = { tag: match[1], children: [], attrs: match[2] }
      if (!root) root = node
      const parent = stack[stack.length - 1]
      if (parent) parent.children.push(node)
      stack.push(node)
      html = html.slice(match[0].length)
    } else {
      const idx = html.indexOf('<')
      const text = idx === -1 ? html : html.slice(0, idx)
      stack[stack.length - 1].children.push({ type: 'text', text })
      html = html.slice(text.length)
    }
  }
  return root
}
```

### generate

```js
function generate(ast) {
  const children = genChildren(ast.children)
  return `with(this){return _c('${ast.tag}',[${children}])}`
}

function genChildren(children) {
  return children.map(node => {
    if (node.type === 'text') {
      const text = node.text.replace(/\{\{(.+?)\}\}/g, (_, exp) => `"+_s(${exp.trim()})+"`)
      return `_v("${text}")`
    }
    return `_c('${node.tag}',[${genChildren(node.children)}])`
  }).join(',')
}
```

- `_c` = createElement
- `_v` = 创建文本 VNode
- `_s` = toString
- `with(this)` 让模板里的 `msg` 能直接查到 `this.msg`

### 最小编译闭环

```js
function compileToRender(template) {
  const ast = parse(template)
  const code = generate(ast)
  return new Function(`with(this){return ${code}}`)
}

const render = compileToRender(`<div>hello {{name}}</div>`)
const vm = {
  name: '张三',
  _c: (tag, children) => ({ tag, children }),
  _v: (text) => ({ text }),
  _s: (val) => String(val)
}
console.log(render.call(vm))
// { tag: 'div', children: [{ text: 'hello 张三' }] }
```

### 编译时优化 optimize

给静态节点打 `static: true` 标记,patch 时遇到 static 节点直接跳过 diff。Vue3 把这个思路推到了极致(Block Tree、PatchFlag、静态提升)。

---

## 九、Vue 实例生命周期全景

```
new Vue(options)
   ↓
initLifecycle    → 挂 $parent / $children / $root
initEvents       → 处理自定义事件
initRender       → 准备 $slots / $createElement
beforeCreate 🔔  ← data / props 还没初始化
   ↓
initInjections   → resolve inject
initState        → initProps / initMethods / initData / initComputed / initWatch
initProvide      → resolve provide
created 🔔       ← 数据已响应式,DOM 还没挂
   ↓
$mount()
   ├─ compile template → render 函数
   └─ new Watcher(vm, updateComponent)
        ├─ vm._render()  → 生成 VNode
        └─ vm._update()  → patch(VNode) → 真实 DOM
beforeMount 🔔 → mounted 🔔
   ↓
—— 组件活着 ——
数据变化 → setter → dep.notify → Watcher 入队 → nextTick → 重新 render + patch
beforeUpdate 🔔 → updated 🔔
   ↓
$destroy()
teardownWatchers / removeSelfFromParent / patch(null)
beforeDestroy 🔔 → destroyed 🔔
```

### 常见问答

- 为啥 `created` 里访问不到 `$el`? → 还没 `$mount`
- 为啥 `beforeCreate` 里访问不到 `data`? → `initState` 还没跑
- 为啥 `methods` 里 `this.xxx` 能直接拿到 data? → `initState` 把 data 每个 key 代理到了 `vm` 上

---

## 十、三种 Watcher 与 computed 缓存原理

Watcher 有三种,别混淆:

```js
// 1. 渲染 Watcher —— 每个组件一个,负责重新 render
new Watcher(vm, updateComponent, noop, { isRenderWatcher: true })

// 2. computed Watcher —— lazy,脏了才算
new Watcher(vm, getter, noop, { lazy: true })

// 3. user Watcher —— 你写的 watch: { xxx() {} }
new Watcher(vm, keyPath, callback, { user: true })
```

### computed 为什么"缓存"

关键就是 `lazy: true` + `dirty` 标记:

```js
class ComputedWatcher {
  constructor(getter) {
    this.getter = getter
    this.dirty = true
  }
  evaluate() {
    if (this.dirty) {
      this.value = this.getter()
      this.dirty = false
    }
    return this.value
  }
  update() {
    this.dirty = true   // 依赖变了 → 标记脏,不立刻重算
  }
}
```

**computed 只有在"依赖变化 + 有人读它"两个条件都满足时才重算**。这就是它比 methods 高效的地方——methods 每次模板重渲染都会执行。

---

## 十一、Virtual DOM 与跨平台

VDOM 的一个常被忽视的价值就是**跨平台**。VNode 只是纯 JS 对象,不关心底层是 DOM、Native 组件、Canvas 还是小程序节点。真正干活的是**平台适配层**,Vue 里叫 `nodeOps`:

```js
// Web 平台
const nodeOps = {
  createElement: tag => document.createElement(tag),
  createTextNode: text => document.createTextNode(text),
  insertBefore: (parent, node, ref) => parent.insertBefore(node, ref),
  removeChild: (parent, node) => parent.removeChild(node),
  setTextContent: (node, text) => node.textContent = text,
}

// Weex 换一套 nodeOps 接原生渲染
// 小程序换一套接小程序组件树
```

`patch` 拿到的都是 `nodeOps.xxx()`,只要换一套 nodeOps,同一份 render 函数就能跑在不同平台。**这就是 Weex、uni-app、Taro 类框架能存在的基础。**

### diff 的一句话总结

**同层比较 + 用 key 判同节点 + 双端夹逼 + key 表兜底。** 深层结构变化直接整棵子树重建——完美 diff (Myers) 是 O(n²)~O(n³),前端框架承受不起,这是**性能与精确度的工程权衡**。

---

## 十二、Vuex 工作原理

**大白话**：Vuex 就是**"一个全局响应式对象 + 强约束的修改规范"**。

### 核心组件

```
State       —— 数据（响应式对象）
Getters     —— 派生数据（本质是 computed）
Mutations   —— 同步修改 state 的唯一入口
Actions     —— 可以异步,但最终要 commit mutation
Modules     —— 状态太大就拆模块
```

### 极简 Vuex 实现

```js
let _Vue

class Store {
  constructor(options) {
    this._mutations = options.mutations
    this._actions = options.actions
    const computed = {}
    const store = this
    this.getters = {}

    // 1. getters → Vue 实例的 computed
    Object.keys(options.getters || {}).forEach(key => {
      computed[key] = () => options.getters[key](store.state)
      Object.defineProperty(store.getters, key, {
        get: () => store._vm[key]
      })
    })

    // 2. 借用 Vue 实例让 state 响应式
    this._vm = new _Vue({
      data: { $$state: options.state },
      computed
    })

    this.commit = this.commit.bind(this)
    this.dispatch = this.dispatch.bind(this)
  }

  get state() { return this._vm._data.$$state }
  set state(v) { console.error('禁止直接修改 state,请通过 mutation') }

  commit(type, payload) {
    const mutation = this._mutations[type]
    if (mutation) mutation(this.state, payload)
  }

  dispatch(type, payload) {
    const action = this._actions[type]
    if (action) return action({ commit: this.commit, state: this.state }, payload)
  }
}

function install(Vue) {
  _Vue = Vue
  Vue.mixin({
    beforeCreate() {
      if (this.$options.store) {
        Vue.prototype.$store = this.$options.store
      }
    }
  })
}

export default { Store, install }
```

### 核心秘密就两条

1. **State 是响应式的**：偷偷 `new Vue({ data: { $$state } })`,借用 Vue 自己的响应式系统。
2. **Getters 是 computed**：同样借用 Vue 的 computed 缓存机制。

### 为什么强制 mutation 同步

不是技术上做不了异步,而是**为了 devtools 能录制状态快照**。如果 mutation 可以异步,devtools 不知道该在哪个时刻拍照。异步逻辑推给 action,action 里可以 commit 多个同步 mutation。

### Vuex 4 / Pinia 的变化

- **Vuex 4**：适配 Vue3 的 Composition API,去掉 `new Vue()` 的 hack,直接用 `reactive()`。
- **Pinia**：去掉了 mutation(Proxy 拦得住直接赋值),API 更扁平,是官方推荐的下一代方案。

---

## 十三、项目问题定位诊断手册

### 症状:改了数据视图不更新

- 改的是**数组下标** → `Vue.set(arr, i, val)` 或 `splice`
- 改的是**对象新增属性** → `Vue.set(obj, key, val)` 或整体替换
- 是否被 `Object.freeze` 冻结
- devtools 看属性前有没有小圆点(有 = 响应式)

### 症状:数据更新了,但读 `$el.innerText` 还是旧的

在 `nextTick` 里读,或 `await this.$nextTick()`。

### 症状:列表更新错乱

十有八九是 `v-for` 没写 key,或用了 index 当 key。用**唯一稳定 id**。

### 症状:组件重复渲染,性能拉胯

- devtools → Performance 找异常组件
- 父组件传的 props 是不是每次都新建对象/数组
- 频繁变化的数据用 `computed` 缓存,不要放 `methods`
- 大列表用 `v-once` 或虚拟滚动

### 症状:watch 触发时机不对

- `immediate: true` 一上来就执行
- `deep: true` 监听对象内部变化(性能注意)
- `flush: 'sync' | 'post'` (Vue2.7+) 控制在 DOM 更新前/后

### 症状:内存泄漏

- `setInterval` / 全局事件监听没在 `beforeDestroy` 清理
- `$on` 别人的事件后没 `$off`

**核心原则**：**看 Vue 干活的时间点**。绝大多数"诡异"问题,都是**你以为的时机 ≠ Vue 实际的时机**。生命周期链吃透,90% 的坑自己就能定位。

---

## 十四、学习目标 ↔ 源码位置对照表

| 学习目标 | 对应源码模块 | 关键函数/类 |
|---|---|---|
| 内部运行机制 | `src/core/instance` | `_init` / `$mount` / lifecycle |
| 项目问题定位 | 综合 | 生命周期 + devtools |
| 响应式 | `src/core/observer` | `Observer` / `defineReactive` |
| 依赖收集 | `src/core/observer` | `Dep` / `Watcher` |
| 模板编译 | `src/compiler` | `parse` / `optimize` / `generate` |
| Virtual DOM | `src/core/vdom` | `createElement` / `patch` |
| 批量异步更新 | `src/core/observer/scheduler.js` | `queueWatcher` / `nextTick` |
| Vuex 原理 | vuex 仓库 `src/store.js` | `Store` / `install` |

---

## 十五、深挖路径与练手项目

按以下顺序自己搭一个 mini-vue,每一步都能独立完成:

1. **手写 mini-vue reactive**：`observe + Dep + Watcher`,跑通"改数据 → 打日志"
2. **加上 nextTick 和调度器**：验证批量更新
3. **加上 h() + patch()**：VDOM 首次挂载,暂不做 diff
4. **加上 diff**：支持 key,跑通列表增删
5. **加上 template 编译**：`<div>{{x}}</div>` → render 函数
6. **加上组件化**：`$mount` + 父子组件 + props / emit
7. **手写 mini-vuex**：串起来看全局状态怎么工作

每步大概 100~200 行代码,跑通后再看 Vue 源码,你会发现"哦,这不就是我写的那个的加强版嘛"。

**从"看不懂源码"到"看得懂源码"的关键跳跃,就在于自己写过一遍。**

---

## 全流程一张图

```
┌─────────────────────────────────────────────────┐
│                   Vue 实例启动                    │
└─────────────────────────────────────────────────┘
                       ↓
      ┌────────────────┴────────────────┐
      ↓                                 ↓
 [ Observer ]                    [ Compiler ]
 递归遍历 data                    template → AST
 defineReactive                  → optimize
 每个属性挂 Dep                    → render 函数
      ↓                                 ↓
      └────────────────┬────────────────┘
                       ↓
              [ 渲染 Watcher 创建 ]
              执行 render → 读到响应式数据
              → 触发 getter
              → Dep 收集当前 Watcher
              → 生成 VNode 树
                       ↓
              [ patch 首次挂载 ]
              VNode → 真实 DOM
                       ↓
     ═══════════════ 页面挂好了 ═══════════════
                       ↓
              [ 用户修改数据 this.x = y ]
                       ↓
              触发 setter → dep.notify()
                       ↓
              所有订阅 Watcher.update()
                       ↓
              [ 异步队列去重合并 ]
              nextTick + 微任务
                       ↓
              Watcher.run() → 重新 render
              → 生成新 VNode
                       ↓
              [ patch: 双端 diff ]
              只更新变化的真实 DOM
                       ↓
                    页面变了 ✨
```

---

## 面试速答卡

- **Vue2 响应式为什么有"数组下标赋值不响应"的坑?** → `defineProperty` 拦不住下标操作。
- **为什么 v-for 必须写 key?** → 双端 diff 靠 `tag + key` 判断同节点。
- **`this.$nextTick` 是干嘛的?** → 等异步更新队列 flush 完,拿到更新后的 DOM。
- **Vue3 为什么改用 Proxy?** → 懒代理省性能 + 天然支持数组下标和新增属性。
- **编译时优化的意义?** → 静态节点标记后跳过 diff,运行时更快。
- **computed 和 methods 区别?** → computed 有 dirty 缓存,依赖没变就不重算。
- **Vuex 为什么强制 mutation 同步?** → devtools 需要能录制状态快照。

---

*文档整理自「Vue2 源码解析大白话系列」讨论。建议边看边把简化代码复制到浏览器 Console 跑一遍,比看十遍源码都管用。*
