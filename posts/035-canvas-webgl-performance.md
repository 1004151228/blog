# 移动端 Canvas 与 WebGL：像素、渲染和性能优化

给活动页、H5 和带循环动画的前端同学。用来回答三个问题：屏幕上看到的大小和 GPU 真正画的大小为什么不一样，页面放着不动为什么还会发热，以及暂停、透明、销毁分别释放了什么。

文末的活动首页 Spine 只是其中一个实测案例。原理对 CSS 动画、Canvas、Lottie、视频和 WebGL 都适用。

---

## 1. 先分开四套「像素」

同一个按钮，至少可以有四种尺寸。混在一起就会把「看起来不大」当成「画起来不贵」。

| 名称       | 谁决定              | 例子                                  | 用来干什么                    |
| ---------- | ------------------- | ------------------------------------- | ----------------------------- |
| 物理像素   | 屏幕硬件            | 一块屏有 1179×2556 个发光点           | 屏幕真正能显示的点数          |
| CSS 像素   | 布局                | `width: 420px`，或设计稿换算后的 `vw` | 元素占多大、字号多大          |
| 设备像素比 | 浏览器              | `window.devicePixelRatio === 3`       | 1 个 CSS 像素对应几个物理像素 |
| 缓冲像素   | Canvas / WebGL 自己 | `canvas.width = 1260`                 | GPU 显存里那张图有多少个点    |

关系是：

```text
缓冲宽 = CSS 宽 × 绘制倍率
缓冲高 = CSS 高 × 绘制倍率
像素个数 = 缓冲宽 × 缓冲高
```

绘制倍率通常就是 `devicePixelRatio`。它是**面积**关系，不是边长关系。边长变成 3 倍，像素个数变成 9 倍。

```text
420 × 476 = 199,920          1 倍，约 20 万像素
840 × 952 = 799,680          2 倍，约 80 万像素
1260 × 1428 = 1,799,280      3 倍，约 180 万像素
```

`window.devicePixelRatio` 不是某个动画 SDK 算出来的。它是浏览器暴露的只读值，表示当前这个视口里，1 个 CSS 像素对应多少物理像素。Spine、Pixi、Lottie、ECharts、地图 SDK 如果要画清晰，都会去读它。读不到时，规范上的兜底是 1。

它会变，不只和机型有关：

- 系统显示缩放、浏览器缩放会改它。桌面 Chrome 放大到 150% 时，常见结果是从 1 变成 1.5 或 2。
- 把窗口从一台显示器拖到另一台，可能从 1 变成 2。
- 安卓「显示大小」和「屏幕分辨率」会改它。同一台三星，FHD+ 和 QHD+ 不是同一个数。
- 安卓上出现过 1.5、1.75、2、2.625、2.75、3、3.5、4。不一定是整数。这些数字是常见观察值，不是浏览器保证的机型常量。`devicePixelRatio` 是浏览器当前窗口的运行时值；浏览器缩放、显示缩放、外接屏、远程桌面、模拟器、WebView 宿主设置和页面缩放模式都可能让实际值与机型表不同。排查时应在目标页面实测，不要用型号推断 DPR。

所以「SDK 都画 3 倍图」不成立。3 倍屏上它画 3 倍，2 倍屏上它画 2 倍。

### 主流机型默认是多少

下面是系统默认显示大小下，浏览器里 `window.devicePixelRatio` 的常见值。iPhone 由系统写死，同一机型基本不变。安卓是出厂默认档，用户把显示调大或把分辨率从 2K 改成 1080p 之后，数字会变。App 内 WebView 默认跟系统浏览器同一套密度。

iPhone 从 12 系列到 17 系列，浏览器上报的都是 **3**。仍在用的 2 倍机型主要是 iPhone 11、XR，以及 SE（2020 / 2022）。

| 机型                                | 默认 DPR | CSS 视口（竖屏） | 物理分辨率 |
| ----------------------------------- | -------- | ---------------- | ---------- |
| iPhone 17 / 17 Pro                  | 3        | 402×874          | 1206×2622  |
| iPhone 17 Pro Max、16 Pro Max       | 3        | 440×956          | 1320×2868  |
| iPhone Air                          | 3        | 420×912          | 1260×2736  |
| iPhone 16 / 15 / 15 Pro / 14 Pro    | 3        | 393×852          | 1179×2556  |
| iPhone 16 Plus、15 Plus、15 Pro Max | 3        | 430×932          | 1290×2796  |
| iPhone 16 Pro                       | 3        | 402×874          | 1206×2622  |
| iPhone 16e、14、13、12              | 3        | 390×844          | 1170×2532  |
| iPhone 11、XR                       | 2        | 414×896          | 828×1792   |
| iPhone SE（2020 / 2022）、8         | 2        | 375×667          | 750×1334   |

iPhone 8 Plus / 7 Plus 要单独看。屏幕物理分辨率是 1080×1920，约等于 2.6 倍，但系统先按 **3** 渲染（414×736 的 3 倍是 1242×2208），再缩小到真正的屏幕上。Safari 里 `devicePixelRatio` 仍是 3，Canvas 也会按 3 倍去分配缓冲。

安卓没有统一整数。Chrome 和系统 WebView 用的是 `密度 dpi / 160`。1080p 手机最常见的三档是 3、2.75、2.625，差别来自厂商把 CSS 宽度设成 360、393 还是 412。

| 默认 DPR | 典型物理宽度 → CSS 宽度 | 代表机型（默认档）                                                                                                   |
| -------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 3        | 1080÷360，或 1200÷400   | 三星 Galaxy S24 / S25 / S26 标准版；华为 P30 / P40、Mate 30、nova 7 一代；荣耀 8X / 9X；小米 15（1200 宽，视口 400） |
| 2.75     | 1080÷393                | 小米 10 / 10 Pro、小米 9、Redmi Note 8 / 9 这一代 1080p                                                              |
| 2.625    | 1080÷412                | 三星 Galaxy A35 / A36 / A54 / A55；Pixel 7 / 8 / 8a；一加 8 / 9 的 1080p 版本                                        |
| 3.5      | 1440÷412                | 三星 Galaxy S25 Ultra / S25+ / S26 Ultra 的默认 QHD+；一加 12 / 13 的默认 2K                                         |
| 2        | 720÷360                 | 仍在用的 720p 入门机。千元机里这一档还在                                                                             |
| 4        | 1440÷360                | 老款 2K 屏的默认档，如三星 S8 / S9 / S10、华为 Mate 20 Pro。新旗舰更多改成 3.5                                       |

国内活动页现在碰到最多的是 **3** 和 **2.625 / 2.75**。3.5 主要来自默认开着 2K 的 Ultra 和一加。用户如果在设置里把三星 Ultra 改成 FHD+，它会从 3.5 掉到接近 3 或 2.625，以那台机器当前的显示大小为准。

对 Canvas 封顶的含义是：上面表里 DPR 已经 ≤ 2 的机器不会被抬高；DPR 为 2.625、2.75、3、3.5、4 的机器，按 `min(devicePixelRatio, 2)` 都会画成 2 倍图。3.5 倍和 4 倍的机器降下来的面积最多。

### 为什么要有 CSS 像素

如果页面直接用物理像素布局，同一段 `width: 375` 在 1 倍屏上是整屏，在 3 倍屏上只有三分之一屏。CSS 像素把「设计上的 1 像素」和「屏幕上的发光点」拆开。写 `width=device-width` 的 viewport 之后，各家手机的布局宽度大致落在 360 到 430 之间，而物理宽度可以是 1080、1179、1290。

活动页设计稿 750、运行时用 `vw` 或 `rem`，算出来的仍是 CSS 像素。Spine 外面那个 420×476，就是这一层。

### 1 倍屏上硬画 2 倍图会怎样

框还是那么大。浏览器把更大的位图缩小贴回去。1 倍屏每个 CSS 像素只有 1 个物理像素，多出来的点会被丢掉，清晰度基本没有收益，像素面积却变成 4 倍。低端机 GPU 更弱，这种放大只增加发热和耗电。

正确的封顶是取较小值，而不是写死 2：

```text
绘制倍率 = min(devicePixelRatio, 2)
```

3 倍屏降到 2 倍，2 倍屏保持 2 倍，1 倍屏保持 1 倍。

### `devicePixelRatio` 的兼容性与常见误区

`window.devicePixelRatio` 在现代浏览器中普遍可用，但它不是「屏幕分辨率」或「视口宽度」的直接别名。它表示当前浏览器环境里 CSS 像素到设备像素的比例；系统缩放、浏览器缩放和宿主 WebView 会介入这个映射。页面的 CSS 布局仍应以 CSS 像素为准，DPR 主要用于决定 Canvas/WebGL backing store 和选择合适清晰度的图片资源。

| 情况                         | 可能表现                                            | 实现建议                                                           |
| ---------------------------- | --------------------------------------------------- | ------------------------------------------------------------------ |
| 浏览器缩放                   | DPR 可能非整数或变化，布局 CSS 像素也可能改变       | 不假设 DPR 只会是 1、2、3；尺寸统一取整                            |
| 系统显示大小 / 分辨率档位    | 同一安卓机 DPR 与 CSS 视口宽度会变                  | 启动时读取实际值，不能依赖机型白名单                               |
| 外接显示器 / 桌面窗口迁移    | 窗口跨屏后 DPR 可能变化                             | 监听尺寸变化并重新评估 backing store                               |
| 页面缩放 / pinch zoom        | 视觉视口、布局视口和 DPR 的行为可能不同             | 不把 pinch 缩放当作稳定的 Canvas 分辨率信号；用实测 CSS 尺寸与 DPR |
| App WebView                  | 宿主缩放设置、viewport 配置、WebView 版本会影响映射 | 在实际 App 容器里测，不用桌面模拟替代                              |
| 浏览器省电 / 温控 / GPU 限制 | DPR 不一定变化，但帧率可能下降或缓冲创建失败        | DPR 不是性能等级；另设质量档位和降级策略                           |
| 小数 DPR                     | `CSS尺寸 × DPR` 常不是整数                          | 宽高独立 `Math.round()`，不要把 DPR 提前取整                       |
| 超大画布                     | 符合 DPR 仍可能超过纹理/缓冲限制                    | 对宽、高和总像素设上限，失败时降低倍率或降级                       |

在手机浏览器里，双指 pinch zoom 不应被简单描述为「一定改变 DPR」或「一定不改变 DPR」。不同浏览器区分布局视口、视觉视口和页面缩放的方式不同；Canvas 是否需要跟随用户缩放，取决于产品预期。普通页面缩放通常希望 Canvas 随 CSS 布局一起清晰重绘；若锁住 backing store 以省电，放大时可能变糊。应在目标 Safari、Chrome 和 App WebView 上分别验证。

#### DPR 可能在页面运行时变化

初始化时保存一次 `devicePixelRatio` 不够。桌面窗口换屏、浏览器缩放或系统设置变化后，即使组件没有销毁，DPR 也可能更新。窗口 `resize` 和 `visualViewport.resize` 可作为重新检查的信号，但不保证覆盖所有宿主变化；可同时观察容器尺寸，并在页面恢复前台时比对 DPR。

`matchMedia("(resolution: ...dppx)")` 可监听当前分辨率媒体查询变化，但查询条件包含旧 DPR，变化后需按新 DPR 重新注册。它适合作为补充信号，不应代替容器尺寸变化监听。`ResizeObserver` 只观察 CSS 盒子尺寸；CSS 尺寸不变但 DPR 变化时，它未必触发。

```javascript
function watchDpr(onChange) {
  let mediaQuery;
  let lastDpr = window.devicePixelRatio || 1;

  function check() {
    const nextDpr = window.devicePixelRatio || 1;
    if (nextDpr !== lastDpr) {
      lastDpr = nextDpr;
      onChange(nextDpr);
    }
    subscribe();
  }

  function subscribe() {
    mediaQuery?.removeEventListener?.("change", check);
    mediaQuery?.removeListener?.(check);
    mediaQuery = window.matchMedia(`(resolution: ${lastDpr}dppx)`);
    mediaQuery.addEventListener?.("change", check);
    mediaQuery.addListener?.(check);
  }

  window.addEventListener("resize", check);
  window.visualViewport?.addEventListener("resize", check);
  subscribe();

  return () => {
    window.removeEventListener("resize", check);
    window.visualViewport?.removeEventListener("resize", check);
    mediaQuery?.removeEventListener?.("change", check);
    mediaQuery?.removeListener?.(check);
  };
}
```

上述代码兼容新旧 `MediaQueryList` 事件接口，所以新浏览器里可能注册两种事件；可按目标浏览器支持范围精简。回调里不要无条件重设 Canvas 尺寸，应先算新的 backing store，再与 `canvas.width/height` 比较。改 backing store 会清空画布；2D 上下文状态要重新配置，WebGL 的 viewport、投影矩阵和离屏 framebuffer 也要同步更新。

#### CSS 尺寸、DPR 与取整

CSS 宽高可能是小数，例如 `375.5px`；DPR 也可能是 `2.625`。缓冲只能用整数像素，因此常见做法是分别取整：

```javascript
const ratio = Math.min(window.devicePixelRatio || 1, 2);
const width = Math.max(1, Math.round(cssWidth * ratio));
const height = Math.max(1, Math.round(cssHeight * ratio));
```

先把 DPR 四舍五入成整数，再乘 CSS 尺寸，会让非整数 DPR 设备过度或不足采样。宽高都取整后，实际有效倍率可能略有不同：`width / cssWidth` 与 `height / cssHeight` 不必完全相等。像素级对齐、细线模糊或一像素跳动时，检查 CSS 子像素位置、实际 backing store 比率、Canvas transform 和浏览器抗锯齿；不要只看 `window.devicePixelRatio`。

页面缩放可能令 DOM 测得的 CSS 尺寸发生变化，Canvas 应从 `getBoundingClientRect()` 或 `ResizeObserver` 获取当前盒子，而不是把 `innerWidth` 当成 Canvas 宽度。`window.innerWidth` 是布局视口宽度，不代表某个容器；软键盘、地址栏收缩、分栏布局和安全区也会影响视口与容器的关系。

#### DPR 上限、像素预算与渐进降级

`Math.min(devicePixelRatio, 2)` 是易懂的基线，不是所有设备和内容都适用的最佳值。精细线稿、文字、二维码更依赖像素密度；插画角色、模糊背景、粒子特效更能接受较低倍率。还可以结合目标像素预算，避免大容器创建过大的缓冲：

```javascript
function getRenderScale(cssWidth, cssHeight, options = {}) {
  const deviceRatio = window.devicePixelRatio || 1;
  const maxRatio = options.maxRatio ?? 2;
  const maxPixels = options.maxPixels ?? 2_000_000;
  const maxDimension = options.maxDimension ?? 4096;
  const budgetRatio = Math.sqrt(maxPixels / Math.max(1, cssWidth * cssHeight));
  const dimensionRatio = Math.min(maxDimension / Math.max(1, cssWidth), maxDimension / Math.max(1, cssHeight));
  return Math.max(0.5, Math.min(deviceRatio, maxRatio, budgetRatio, dimensionRatio));
}

const scale = getRenderScale(cssWidth, cssHeight);
canvas.width = Math.max(1, Math.round(cssWidth * scale));
canvas.height = Math.max(1, Math.round(cssHeight * scale));
```

这里的 200 万像素、4096 边长和 0.5 倍下限只是示例预算，不是浏览器统一限制。正式项目应按目标机型测试；若计算出的倍率仍不能满足预算，应允许更低质量、分块绘制、静态图降级或不创建效果。WebGL 可查询 `MAX_TEXTURE_SIZE`，但它是设备能力上限，不是安全的产品预算；还要看 framebuffer 完整性、内存压力和同屏资源总量。

#### 图片资源选择也受 DPR 影响

`srcset` / `sizes` 的密度描述符（例如 `2x`、`3x`）可让浏览器为普通 `<img>` 选择合适资源。Canvas 通过 `drawImage()` 使用图片时，浏览器不会因为 backing store 变大就自动替你下载更高清的素材；需自行选择合适 URL。反过来，下载 3x 大图给 1x 设备会增加网络流量、解码内存和纹理上传成本，即使最终显示得很小。

Canvas 内含文字、细线或二维码时，单纯降低 DPR 可能造成锯齿和扫描失败。可把高精度 UI 文本/码放在 DOM 或独立高倍率 Canvas，把大面积动画主体放在受预算限制的 Canvas，分别设置清晰度和帧率。

---

## 2. 屏幕上的一帧是怎么来的

浏览器画一帧，大致经过这些步骤。手机发烫时，要先看时间花在哪一层。

```mermaid
flowchart LR
  A["JS / 定时器 / rAF"] --> B["计算样式"]
  B --> C["布局"]
  C --> D["绘制"]
  D --> E["分层"]
  E --> F["合成上屏"]
  G["Canvas / WebGL"] --> E
```

| 步骤     | 发生什么                     | 典型的贵操作                                     |
| -------- | ---------------------------- | ------------------------------------------------ |
| JS       | 跑定时器、动画回调、框架更新 | 长任务、每帧读布局再写样式                       |
| 计算样式 | 算出每个元素最终 CSS         | 大量节点、选择器复杂、反复改 class               |
| 布局     | 算出位置和大小               | 改 `width` `height` `top` `margin`，强制同步布局 |
| 绘制     | 把元素画成位图               | 阴影、模糊、渐变、大面积重绘                     |
| 分层     | 把页面拆成若干合成层         | 过多 `will-change`、视频、Canvas、固定定位       |
| 合成     | GPU 把各层贴到屏幕上         | 每帧都要贴一张很大的透明 Canvas                  |

JS 忙，主线程长任务会多，页面同时感觉卡。GPU 忙，长任务可以是 0，滚动和点击仍然跟手，但机身发热、掉电快。活动页静置发烫，多数是后一种。

还有一件事比「这一帧贵不贵」更影响发热：**这一帧会不会停**。

芯片空闲时会降频。`requestAnimationFrame`、无限 CSS 动画、循环视频只要还在跑，系统就认为屏幕上有东西在动，CPU/GPU 频率下不来。一张不算特别大的 Canvas，以 60 帧连续画 10 分钟，总功耗可以超过一次很重但只播 2 秒的开场动画。

刷新率会放大这件事。60Hz 屏幕每秒最多约 60 次上屏机会，120Hz 约 120 次。循环动画如果跟着刷新率走，120Hz 上的填充次数大约是 60Hz 的 2 倍。

但刷新率是上限，不是承诺。浏览器可能因为页面负载、温控、系统调度或省电策略把动画降到 30fps，也可能在后台暂停 `requestAnimationFrame`。所以估算功耗时应使用实测帧率；公式里的 60fps 是上界示例。`requestAnimationFrame` 的回调参数带有单调递增时间戳，动画应按时间差推进，不能假定每次回调间隔固定为 16.7ms，否则 120Hz 设备上动画会变快，掉帧时又会变慢。

还有一个容易混淆的概念：浏览器的「帧」不等于每次回调都一定把整张画布完整写一遍。具体绘制量取决于渲染器是否跳过静止帧、是否局部更新、是否发生 overdraw，以及合成器如何复用已有内容。这里的每秒填充像素是比较不同方案的粗略指标，不是功耗计量器。

---

## 3. CSS 实际渲染：什么便宜，什么贵

CSS 动画不经过一块你能读到 `width/height` 的 Canvas，但浏览器内部仍然会为它准备层和位图。

### 便宜的属性

只改 `transform` 和 `opacity`，并且这个元素已经在独立的合成层上时，主线程可以不参与每一帧。合成器在 GPU 上移动或改变这层的透明度。位移、缩放、旋转、淡入淡出优先用这两类属性。

### 贵的属性

这些会让主线程反复做布局或绘制：

- 改位置和尺寸：`top` `left` `width` `height` `margin` `padding`
- 改影响布局的字体、边框
- `box-shadow` 很大，或阴影跟着动画变
- `filter`，尤其是 `blur`
- `backdrop-filter`：每一帧都要看它后面的内容再做模糊，移动端非常贵
- 无限循环，并且同时有上面这些属性

`opacity: 0` 的意思是合成时这层是全透明，**不是**「这个元素内部的绘制可以停」。一个自己还在 `rAF` 里画画的 Canvas，外面套 `opacity: 0`，WebGL 仍然每帧把缓冲填满，只是用户看不见。

`visibility: hidden` 和 `display: none` 更进一步，元素不参与上屏。但只要页面还在前台，元素自己的 `requestAnimationFrame` **不会**因为 `display: none` 被浏览器停掉。后台标签页才会节流 `rAF`（页面不可见时通常降到很低的频率，甚至暂停）。前台里藏起来的节点没有这个待遇。

`will-change: transform` 和 `translateZ(0)` 会提前生成合成层。一层两层有用，几十个一起开，每一层都占一块 GPU 内存，滚动时反而更热。

不要把「使用 GPU」当成性能结论。GPU 合成可以减少主线程工作，但大纹理的缩放、透明混合、模糊和过度绘制仍要消耗 GPU 时间与内存带宽。图层也不是越多越好：图层边界、纹理尺寸、更新频率和遮挡情况共同决定成本。`will-change` 应只在确实要变化的短时间内使用，结束后移除；浏览器也不保证每个声明都会对应一张独立纹理。

### CSS 像素和「画出来的像素」

普通 `div`、文字、图片，浏览器会按设备像素比准备层的 backing store，这个倍率开发者通常改不了，也不该全局改 `devicePixelRatio`。图片本身有分辨率：一张 200×200 的图放到 400×400 的 CSS 盒子里会糊；一张 1200×1200 的图放到 80×80 的盒子里，解码和上传仍然按大图来，直到浏览器或 CDN 缩过。

活动页里大图、全屏背景、轮播图的发热，经常不是 CSS 动画，而是**解码后的位图太大**，再叠加轮播每几秒换一张。

---

## 4. Canvas 的两套尺寸

Canvas 同时有显示尺寸和缓冲尺寸，这是它和普通 `div` 最重要的差别。

```html
<canvas width="1260" height="1428" style="width: 420px; height: 476px"></canvas>
```

- `width` / `height` 属性：缓冲里有多少像素。改它们会清空画面，并重置 2D 上下文的状态。
- CSS 的 `width` / `height`：在页面上占多大。只改 CSS、不改属性，等于把一张小图拉伸到大框，或者把一张大图缩小进小框。

默认 Canvas 是 300×150。只写样式把它拉成全屏，画面会糊，因为缓冲还是 300×150。

Spine 这类运行时走另一端：CSS 跟容器走，每一帧再按 `devicePixelRatio` 把缓冲设大，保证 3 倍屏上不糊。清晰度换来的就是第 1 节那个 9 倍面积。

### Canvas 是什么，和 DOM 有什么不同

`<canvas>` 是一个位图绘制表面。DOM 的文字、按钮和图片由浏览器按节点、样式和布局规则绘制；Canvas 的图形由脚本通过绘图 API 画进一张像素表面，浏览器通常不会知道里面哪一块是按钮或角色。想要点击命中、无障碍语义和键盘操作，需要额外维护对应的 DOM 或自行实现。

Canvas 有两种常见上下文：

- **Canvas 2D**：通过 `getContext("2d")` 获得，适合图表、简单矢量、文字、粒子和离屏合成。API 看起来是逐项绘制，浏览器可在 CPU 或 GPU 上实现，不能简单认为 2D 就一定走 CPU。
- **WebGL / WebGL2**：通过 `getContext("webgl")` 或 `getContext("webgl2")` 获得，使用 GPU 管线绘制三角形、纹理和着色器。Spine、Pixi 等运行时常在其上封装骨骼、精灵和批处理。

一个 Canvas 通常只能成功创建一种上下文类型；同一个元素先取到 2D 上下文后，再请求 WebGL 不会把它切换过去。`getContext()` 也可能返回 `null`，例如浏览器禁用、资源不足或上下文创建失败。初始化必须处理失败分支，并准备静态图或 DOM 动画等降级方案。

### Canvas 2D：坐标、状态和清屏

2D 上下文的坐标默认以 backing store 像素为单位，而布局通常以 CSS 像素表达。高 DPR Canvas 要先设置缓冲，再用绘制倍率缩放坐标系，否则文字和线条会按设备像素大小绘制，位置和粗细容易混乱。

```javascript
const canvas = document.querySelector("canvas");
const context = canvas.getContext("2d");
const cssWidth = 320;
const cssHeight = 180;
const ratio = Math.min(window.devicePixelRatio || 1, 2);

canvas.style.width = `${cssWidth}px`;
canvas.style.height = `${cssHeight}px`;
canvas.width = Math.round(cssWidth * ratio);
canvas.height = Math.round(cssHeight * ratio);
context.setTransform(ratio, 0, 0, ratio, 0, 0);
context.clearRect(0, 0, cssWidth, cssHeight);
context.fillRect(10, 10, 100, 50);
```

给 `canvas.width` 或 `canvas.height` 重新赋值会清空画面，并将 2D 上下文状态恢复默认，包括变换、裁剪、合成模式和样式。即使赋回相同数值也可能触发重置，所以 resize 时应先比较尺寸，只在确实变化时更新，然后重新设置 transform、字体、裁剪等状态。

2D 上下文有状态栈：`save()` / `restore()` 可保存和恢复变换、裁剪区、透明度、线型等状态。嵌套绘制函数若忘记恢复状态，后续图形可能继承错误的缩放或裁剪。大量 `save()` / `restore()` 本身通常不是首要瓶颈，真正应关注的是每帧创建大量路径、滤镜、阴影、渐变，或重绘整个大画布。

按需绘制比无条件循环更省：静态图只在数据变化或尺寸变化时画一次；动画才用 `requestAnimationFrame`。粒子或局部变化场景可以只清理脏区域，但需要正确处理透明度、重叠和旧图残影。简单全屏动画通常全画布清屏更可靠，是否做脏矩形要通过性能测量决定。

### Canvas 2D 常用 API 与绘制模型

Canvas 2D 按「当前状态 + 绘制命令」工作。当前状态包含变换矩阵、裁剪区域、透明度、填充/描边样式、线宽、文字样式、阴影和合成模式等。绘制命令会把结果写到位图上，之后一般不会保留对象级别的结构；想修改一条曲线，通常需要清除受影响区域并重新绘制。

| API / 概念                                        | 用途                          | 常见注意点                                                   |
| ------------------------------------------------- | ----------------------------- | ------------------------------------------------------------ |
| `fillRect()` / `strokeRect()`                     | 直接绘制矩形                  | 简单图形通常比构造大量复杂路径容易优化                       |
| `beginPath()` / `moveTo()` / `lineTo()` / `arc()` | 构造路径                      | 每次独立路径前调用 `beginPath()`，避免意外连上旧路径         |
| `fill()` / `stroke()`                             | 填充或描边当前路径            | 复杂路径、大量细线和抗锯齿会增加绘制成本                     |
| `drawImage()`                                     | 绘制图片、视频或另一个 Canvas | 图片应接近显示尺寸；反复缩放大图增加采样与内存成本           |
| `fillText()` / `strokeText()`                     | 绘制文字                      | 字体加载、阴影、描边会增加成本；频繁变化的文本可能重复栅格化 |
| `save()` / `restore()`                            | 保存和恢复绘图状态            | 成对使用，避免 transform、clip、alpha 泄漏到后续绘制         |
| `setTransform()`                                  | 设置完整变换矩阵              | 高 DPR 初始化常用；比多次累积 `scale()` 更容易避免重复缩放   |
| `globalAlpha` / `globalCompositeOperation`        | 设置透明度与混合方式          | 大面积半透明和复杂混合模式可能增加带宽或触发额外处理         |
| `clip()`                                          | 限定后续绘制区域              | 裁剪状态会持续生效，需通过 `save()` / `restore()` 管理       |
| `getImageData()` / `putImageData()`               | 读取或写入原始像素            | 可能发生 GPU/CPU 同步和大量内存复制，不适合逐帧处理大图      |

Canvas 2D 的 `clearRect()` 清除像素时会受当前变换矩阵影响；如果变换不是预期的单位矩阵，清理区域也会被缩放或平移。需要稳定清屏时可先保存状态、重置 transform、清理 backing store 范围，再恢复状态。注意它只清像素，不会重置剪裁区；如果当前 clip 已经缩小，清屏也只能清 clip 范围内。

### Canvas 2D 的图像数据与离屏 Canvas

图片加载可以通过 `HTMLImageElement`、`ImageBitmap`、视频帧或另一个 Canvas 作为 `drawImage()` 输入。解码后的像素才是主要内存成本：RGBA8 图像近似 `宽 × 高 × 4` 字节。多尺寸素材尽量由 CDN 或构建阶段提供接近目标尺寸的版本，不要长期把 3000×3000 图片缩小画成 100×100。

`getImageData()` 把像素读回 JavaScript 可访问的 CPU 内存，适合取色、像素分析或低频滤镜；若每帧读取全屏像素，会造成大块复制和 CPU/GPU 同步。能用 Canvas 绘图 API、CSS filter 或 WebGL shader 表达的效果，不要先读回 CPU 再逐像素计算。`putImageData()` 直接写像素，不遵循常规 transform、globalAlpha 和合成模式语义，使用时要注意坐标与裁剪预期。

离屏 Canvas（创建未插入 DOM 的 Canvas）适合把复杂但静态的内容先画一次，再通过 `drawImage()` 复用，例如徽章底图、静态刻度和复杂文字组合。它不会自动省内存：每张离屏 Canvas 都有自己的 backing store；尺寸过大、多张长期保留仍然昂贵。内容变化时需重建缓存，组件销毁时清空引用。`OffscreenCanvas` 可在支持的浏览器中转移到 Worker，降低主线程绘图工作，但兼容性、Worker 通信、字体和图像资源加载仍需单独处理；它不会减少要绘制的像素数，也不会自动降低 GPU 填充。

`desynchronized: true` 是创建 2D 上下文时可选的低延迟提示，浏览器可能采用更直接的呈现路径，但实际效果和支持情况因平台而异，并可能带来撕裂或不同的同步语义。它是提示，不是保证，不应在没有实机对比时默认开启。

```javascript
const canvas = document.querySelector("canvas");
const context = canvas.getContext("2d", { alpha: true, desynchronized: true });

if (!context) {
  showStaticFallback();
} else {
  drawScene(context);
}
```

Canvas 2D 也有创建选项，例如 `alpha: false` 表示内容不需要透明时可提示浏览器优化；`willReadFrequently: true` 可提示经常读取像素的场景优先考虑读回性能。它们都是创建上下文时的提示，选项是否被采纳由浏览器决定，而且首次获取上下文后通常不能通过再次 `getContext()` 改变已创建上下文的配置。不要为了消除透明而盲目设置 `alpha: false`：透明合成是页面视觉需要时必须保留的语义。

### Canvas 2D 动画循环与清理

使用 `requestAnimationFrame` 时保留并取消帧 ID；销毁组件时停止循环。帧推进使用回调给出的时间戳，按秒或毫秒计算运动，不要假设每次固定 16ms。页面隐藏、动画离开视口或用户关闭动效时，既要停止调度，也要按需暂停状态更新。

```javascript
let rafId = 0;
let previousTime = 0;
let running = false;

function frame(now) {
  if (!running) return;
  const deltaSeconds = previousTime ? Math.min((now - previousTime) / 1000, 0.05) : 0;
  previousTime = now;
  update(deltaSeconds);
  render();
  rafId = requestAnimationFrame(frame);
}

function start() {
  if (running) return;
  running = true;
  previousTime = 0;
  rafId = requestAnimationFrame(frame);
}

function stop() {
  running = false;
  cancelAnimationFrame(rafId);
  rafId = 0;
}
```

示例中的 `Math.min` 是为了避免后台恢复后一次异常大的 delta 让动画瞬移；具体上限应按动画需求设置。若需要准确模拟物理过程，可用固定步长累积器更新状态，再按当前帧绘制；普通装饰动画通常用时间差即可。`cancelAnimationFrame()` 只能取消尚未执行的那一个回调，因此循环还需用 `running` 标记阻止已进入队列的回调继续排下一帧。

### WebGL：从顶点到屏幕像素

WebGL 是浏览器暴露的 GPU 图形 API。典型一次绘制可以理解为：CPU 准备顶点、索引、uniform 和纹理等数据，GPU 执行顶点着色器，把三角形光栅化为片元，再执行片元着色器和深度/模板/混合测试，最后写入 framebuffer，浏览器再把 Canvas 合成到页面。

```mermaid
flowchart LR
  A[JavaScript / CPU] --> B[顶点与索引缓冲]
  A --> C[纹理 / uniform]
  B --> D[顶点着色器]
  C --> E[片元着色器]
  D --> F[图元装配与光栅化]
  E --> F
  F --> G[深度、模板、混合]
  G --> H[Framebuffer / Canvas]
  H --> I[浏览器合成]
```

常见对象可以按用途记：

| 对象                     | 用途                     | 典型成本或注意点                               |
| ------------------------ | ------------------------ | ---------------------------------------------- |
| Shader / Program         | 定义顶点和片元如何处理   | 编译、链接可能卡顿；避免播放时临时编译         |
| Buffer                   | 保存顶点、索引等数据     | 静态数据尽量复用，避免每帧重新上传大数组       |
| Texture                  | 保存图片或渲染结果       | 解码后占内存；尺寸、格式、mipmap 都影响资源量  |
| Framebuffer              | 把绘制结果写入纹理或缓冲 | 多重采样、深度附件、离屏效果会增加显存和带宽   |
| Vertex Array / Attribute | 描述顶点数据布局         | 复用状态，减少重复配置和 draw call             |
| Uniform                  | 每次绘制的少量参数       | 适合矩阵、颜色、时间等小数据，不适合承载大数组 |

### WebGL 基础术语：图元、顶点、坐标和裁剪

WebGL 主要绘制点、线和三角形。三维坐标经过模型、视图和投影变换后进入裁剪空间，再被映射到 viewport；2D 引擎通常将精灵拆成两个三角形，并用纹理坐标指定从图集的哪个区域采样。屏幕上的一个「角色」可能对应多个网格、多个纹理页和多次 draw call。

- **顶点（vertex）**：位置、颜色、UV、骨骼权重等属性的组合。
- **索引（index）**：复用顶点并描述三角形连接关系，减少重复顶点数据。
- **图元（primitive）**：GPU 组装出的点、线或三角形。
- **UV**：纹理坐标，通常描述纹理中的采样位置；图集区域要注意边缘采样和纹理 bleeding。
- **NDC / 裁剪空间**：顶点着色器输出的位置空间，最终经 viewport 转到像素坐标。
- **viewport**：WebGL 绘制目标中实际渲染的矩形，通常在 Canvas resize 后更新。
- **uniform**：一次 draw call 中一组绘制对象共享的参数；顶点 attribute 则通常随每个顶点变化。

骨骼动画除了绘制像素，还要在 CPU 上计算骨骼矩阵、插值关键帧、更新网格顶点或权重。角色多、骨骼多或网格细时，即使 GPU 很空，主线程也可能先成为瓶颈。骨骼更新时间和 GPU 绘制时间要分开判断。

### 着色器的角色与常见问题

WebGL 1 / 2 使用 GLSL 着色器。顶点着色器逐顶点执行，输出裁剪空间位置和要插值的 varying；片元着色器逐片元执行，计算颜色。一次全屏片元着色器在高 DPR 下会执行数百万次，所以片元 shader 的成本常随实际覆盖像素增长。

```glsl
// 顶点着色器示意：将二维位置变换到裁剪空间，并传递 UV。
attribute vec2 a_position;
attribute vec2 a_uv;
uniform mat3 u_matrix;
varying vec2 v_uv;

void main() {
  vec3 position = u_matrix * vec3(a_position, 1.0);
  gl_Position = vec4(position.xy, 0.0, 1.0);
  v_uv = a_uv;
}
```

```glsl
// 片元着色器示意：从纹理采样并输出颜色。
precision mediump float;
uniform sampler2D u_texture;
varying vec2 v_uv;

void main() {
  gl_FragColor = texture2D(u_texture, v_uv);
}
```

这是 WebGL 1 风格的示意代码；WebGL2 的 GLSL 版本、输入输出声明和采样函数语法不同。不同设备对精度支持也有差异，需按实际 API 版本和目标机型编译。Program 创建应检查 shader 编译状态和 program 链接日志；出错时输出 `getShaderInfoLog()` / `getProgramInfoLog()`，不要只看到 Canvas 黑屏才排查。

编译 shader、创建纹理和上传大资源可能产生卡顿。可在进入动画前预热程序与资源，避免首帧集中创建；但预热也有成本，应避免一开始就初始化用户尚未打开的所有效果。WebGL 的查询和同步读回也可能阻塞，诊断代码不要放在生产逐帧路径。

### 纹理采样、过滤、mipmap 与图集

纹理是 GPU 采样的图像。纹理尺寸、像素格式和 mipmap 决定内存；过滤和采样方式决定缩放质量与部分 GPU 成本。

- `NEAREST` 取最近像素，像素风格清晰但放大有锯齿。
- `LINEAR` 邻近像素插值，缩放更平滑，但仍可能模糊。
- **Mipmap** 是逐级缩小的纹理，用于远距离或缩小显示时减少闪烁；完整链大约使存储增加三分之一。频繁变化或仅按原尺寸显示的纹理未必需要它。
- **纹理图集** 把多张小图打包到一张大纹理，能减少纹理切换和 draw call；但透明留白、图集空洞、边缘 padding 都占面积。
- **Premultiplied alpha** 指 RGB 已乘 alpha 的颜色表示。Canvas、图片解码和 WebGL 的混合约定不一致时，透明边缘可能出现黑边或白边，需要统一预乘规则和 blend function。

WebGL1 对非 2 的幂纹理有传统限制：某些 wrap 和 mipmap 组合不可用；WebGL2 放宽了这些限制。第三方引擎通常会处理细节，但自写纹理上传逻辑要根据 API 版本配置 `TEXTURE_WRAP_*`、`TEXTURE_MIN_FILTER`，否则纹理可能无法完整采样或变成黑图。

上传纹理时，像素源的色彩空间、垂直方向和 alpha 预乘也可能影响最终画面。`UNPACK_FLIP_Y_WEBGL`、`UNPACK_PREMULTIPLY_ALPHA_WEBGL` 等 pixel store 状态会影响之后的上传，属于 WebGL 全局上下文状态，要在每次上传前明确设置，避免一个资源加载流程污染另一个资源。

### WebGL 状态机、清屏和混合

WebGL 是有状态 API。当前 program、绑定的 buffer/texture、viewport、blend/depth/scissor 设置、像素存储参数等会持续生效，直到被后续调用改变。多个渲染模块共享一个 context 时，状态泄漏是常见 bug；模块不能假定「默认状态」仍然存在。引擎一般用状态缓存减少重复调用，直接调用原生 WebGL API 时不要绕过引擎的状态管理。

每帧通常会清理颜色缓冲，再绘制当前场景。若依赖上一帧留下的像素，必须明确使用持久 framebuffer 或在创建上下文时设置相应选项；默认呈现缓冲不保证每帧内容持久。清屏颜色、颜色写掩码、scissor、depth test 等状态也会影响清屏结果。

透明混合常见模式是 source-over。非预乘 alpha 常用：

```javascript
gl.enable(gl.BLEND);
gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
```

预乘 alpha 常用：

```javascript
gl.enable(gl.BLEND);
gl.blendFunc(gl.ONE, gl.ONE_MINUS_SRC_ALPHA);
```

两套公式不能随便混用。混合后发灰、黑边、透明边缘异常，先核对图片 alpha 格式、纹理上传是否预乘，以及 blend function 是否一致。透明对象绘制顺序会影响结果；对 2D 场景通常按层级/顺序绘制，开启深度写入也可能导致后绘制的半透明对象被错误遮挡。

### 深度、模板、抗锯齿与多重采样

深度缓冲存每个样本的深度值，用于判断前后遮挡；模板缓冲可用于遮罩、剪影和局部特效。它们按绘制区域和样本数分配，不能只按颜色缓冲估显存。2D 精灵场景不需要深度测试时可关闭相关状态，但具体是否由引擎启用，应先检查渲染器设置。

抗锯齿可能通过边缘采样、设备实现或多重采样完成。多重采样会增加每像素存储和 resolve 成本；提高 DPR 也会让总样本数快速增长。画布过小时抗锯齿收益有限，而更高 DPR 会增加填充面积，所以应把「DPR 上限、抗锯齿、画布尺寸」当成一个整体预算。

### Framebuffer、双缓冲与离屏绘制

WebGL 调用通常是异步提交给 GPU。JavaScript 执行 `drawArrays()` 返回，不表示 GPU 已完成；在每一帧调用 `gl.finish()` 会强制 CPU 等 GPU，容易破坏流水线，除非用于特殊诊断，不应放在正常动画循环中。频繁读取 GPU 结果（如 `readPixels()`）也可能触发同步等待，性能代价很高。

### WebGL 的典型性能瓶颈

性能常分成 CPU 提交受限、GPU 计算受限和带宽受限：

- **CPU / 提交受限**：每帧 draw call 太多、对象状态频繁切换、骨骼/粒子更新复杂、JS 每帧分配大量临时对象。可合并同材质对象、批量绘制、复用数组和对象。
- **GPU 计算受限**：片元着色器做大量采样、复杂光照或模糊；降低着色器复杂度，减少不必要的全屏 pass。
- **带宽 / 填充受限**：大画布、高 DPR、全屏透明层、多重采样和过度绘制。降低渲染倍率、收紧画布、减少透明覆盖层，并控制同时绘制的实例。

批处理（batching）把相同纹理、着色器和混合状态的多个对象放进较少的 draw call，常能降低 CPU 提交成本。但批处理也可能扩大每次绘制覆盖范围或带来额外顶点数据，不能替代对填充率和纹理内存的控制。

透明物体通常需要混合，且常需按顺序绘制；深度缓冲是否启用、是否写深度取决于场景。透明区域即使 alpha 为 0，若着色器仍输出片元，仍可能发生片元处理和混合。对 2D 精灵而言，剪掉大块透明边缘、缩小 quad、避免一张全屏透明纹理承载小角色，往往比微调 JS 更有效。

### 什么时候用 CPU，什么时候用 GPU

浏览器页面不是「选了 Canvas 就用 CPU、选了 WebGL 就只用 GPU」。一帧通常由 CPU 和 GPU 接力完成：CPU 负责业务逻辑、布局、动画状态和向图形 API 提交命令；GPU 负责适合并行执行的顶点变换、纹理采样、光栅化、混合和像素写入。浏览器还可能在合成线程、解码器或专用硬件上执行部分工作。Canvas 2D 的底层实现由浏览器和设备决定，可能走软件光栅、GPU 加速或两者混合。

| 工作内容                                | 通常更相关的处理器                   | 例子与判断                                               |
| --------------------------------------- | ------------------------------------ | -------------------------------------------------------- |
| JS、事件、动画状态、骨骼姿态计算        | CPU                                  | 主线程长任务、脚本耗时高、GPU 较空时优先查这里           |
| DOM 样式、布局、绘制命令生成            | CPU / 浏览器渲染线程                 | 反复读写布局、节点过多、复杂文本布局会增加 CPU 工作      |
| Canvas 2D 命令与路径栅格化              | 浏览器选择 CPU、GPU 或混合路径       | API 本身不保证硬件位置；复杂路径和频繁像素读回都可能变慢 |
| WebGL 顶点与片元着色器、纹理采样、混合  | GPU                                  | 高 DPR、大面积透明层、复杂 shader、全屏后处理常让 GPU 忙 |
| draw call、状态切换、资源上传与命令构造 | CPU + 驱动开销                       | draw call 很多而 GPU 利用率不高，可能是 CPU 提交受限     |
| 图片 / 视频解码                         | 专用解码器或 CPU，依设备而定         | 大图首次出现卡顿、频繁换图时检查解码和上传               |
| 图层合成和最终上屏                      | 合成线程 + GPU，具体实现因浏览器而异 | 大层移动、透明混合、滤镜可能增加合成成本                 |

**CPU 适合控制和串行逻辑，GPU 适合大量数据并行处理。** 例如角色骨骼树遍历、动画混合、碰撞和业务状态通常先在 CPU 做；每个顶点应用矩阵、数百万片元采样贴图则适合 GPU。把工作移到 GPU 不会免费：上传数据、切换状态、启动 draw call、读回结果都有成本。小数据或低频任务留在 CPU 可能更简单、更快。

#### 根据症状判断瓶颈

- **主线程忙、长任务多、输入响应慢**：偏 CPU / JS 瓶颈。减少每帧对象创建与布局读写，降低骨骼/粒子计算量，合并 draw call，必要时把独立计算移到 Worker。
- **主线程较空、动画掉帧或发热明显，降低 Canvas 分辨率后有改善**：偏 GPU 填充或带宽瓶颈。降低 DPR、限制大面积透明覆盖、减少后处理和同时活跃画布。
- **draw call 多、上传频繁、GPU 看起来不忙**：可能是 CPU 向 GPU 提交受限。批处理、复用纹理与缓冲、减少状态切换。
- **首帧卡，后续流畅**：常见于图片解码/纹理上传、shader 编译、运行时初始化或资源解析；做按需预热和分阶段加载。
- **只有大图或大容器卡**：检查解码尺寸、Canvas backing store、纹理上限、透明面积和离屏 render target。
- **静态页面也持续发热**：找持续的 `requestAnimationFrame`、CSS 无限动画、视频、轮播计时器和不可见 Canvas；CPU/GPU 任何一边持续工作都可能耗电。

这些症状只能帮助定位方向，不是单凭体感下结论。需要在真机上结合 Performance 时间线、帧时间、渲染器计数器和温度趋势验证。Chrome 的主线程火焰图主要展示 CPU 活动，不能直接代表 GPU 执行时间；WebGL 命令提交返回也不代表 GPU 已完成。

#### 按任务选技术

| 任务                                 | 通常先考虑                        | 何时考虑另一种方案                                                         |
| ------------------------------------ | --------------------------------- | -------------------------------------------------------------------------- |
| 文本、按钮、表单、可访问交互         | DOM / CSS，由浏览器管理布局和合成 | 需要大量自由像素绘制或统一的绘图表面时用 Canvas                            |
| 简单图表、签名、少量粒子、低频更新   | Canvas 2D                         | 大量精灵、复杂变换、需要 shader 或 GPU 批处理时考虑 WebGL                  |
| 高密度粒子、骨骼网格、滤镜、游戏场景 | WebGL / 现成渲染引擎              | 场景小、更新低频、WebGL 上下文成本不划算时用 Canvas 2D                     |
| 大量独立数据计算                     | Worker / CPU 并行                 | 数据能表达为大规模规则并行运算且传输成本可控时，再考虑 GPU shader/计算方案 |
| 静态复杂图形                         | 预渲染图片或离屏 Canvas           | 内容需实时缩放、变形或改色时保留矢量或 WebGL 渲染                          |

选型目标是让总成本最低，而不是最大化某个处理器利用率。低频、简单的图形用 Canvas 2D 或静态图片往往更省开发和资源；GPU 加速适合高并行、大量像素或重复变换任务，但大画布和高刷新循环会持续耗能。CPU/GPU 都忙时应同时减少工作量，不要只把负载从一侧搬到另一侧。

### Framebuffer、双缓冲与离屏绘制

默认 framebuffer 是浏览器管理并最终呈现到 Canvas 的绘制目标。WebGL 也可以把纹理挂到自建 framebuffer，先在离屏缓冲绘制，再作为纹理用于后续效果，例如模糊、滤镜、后处理或缓存复杂静态场景。

离屏绘制能减少重复计算，但每个 render target 都有自己的像素存储；宽高扩大 2 倍，像素存储扩大 4 倍。多阶段后处理会产生多张全屏纹理，读写带宽可能比主场景更贵。离屏缓存应有明确复用收益，并在尺寸变化、内容变化或销毁时更新/释放。

浏览器通常通过交换或多缓冲避免显示正在绘制的画面，具体缓冲数量由实现管理，开发者不应把前文的单张 RGBA 估算误当成完整 WebGL 显存。`preserveDrawingBuffer` 常用于需要在绘制后保留缓冲的特殊场景，但可能增加内存或降低性能；截图优先使用明确的截图接口或按需捕获，不要为了方便默认开启。

### 调整尺寸：只在尺寸真的变化时做

Canvas 的 CSS 尺寸可能随窗口、容器或方向变化。每帧都读 `clientWidth` / `clientHeight` 并重新赋值 `canvas.width` / `height` 会触发同步布局风险或清空缓冲；尺寸应在初始化和 resize 时更新。还要避免 ResizeObserver 回调里反复写尺寸造成观察循环。

```javascript
function resizeCanvas(canvas, gl, maxRatio = 2) {
  const rect = canvas.getBoundingClientRect();
  const ratio = Math.min(window.devicePixelRatio || 1, maxRatio);
  const width = Math.max(1, Math.round(rect.width * ratio));
  const height = Math.max(1, Math.round(rect.height * ratio));

  if (canvas.width === width && canvas.height === height) return false;
  canvas.width = width;
  canvas.height = height;
  gl.viewport(0, 0, width, height);
  return true;
}
```

WebGL resize 后要同步更新 `gl.viewport()`，并检查投影矩阵、相机比例以及依赖画布尺寸的 framebuffer。只改 `canvas.width/height` 不会自动调整这些应用状态。方向改变、浏览器缩放和 DPR 变化也可能要求重新计算；有些设备移动窗口或系统显示缩放后 DPR 会变，即使 CSS 宽高没变也要重新评估绘制尺寸。

### 资源释放与上下文恢复

WebGL 资源需要由运行时显式管理。纹理可 `deleteTexture()`，缓冲可 `deleteBuffer()`，程序可 `deleteProgram()`，framebuffer / renderbuffer 也有对应删除接口。删除资源句柄后，驱动可能等当前 GPU 命令完成才真正回收；若资源仍被其他对象引用或库持有，单独删 DOM 节点并不会自动清干净。

```javascript
const loseContext = gl.getExtension("WEBGL_lose_context");

function destroyRenderer() {
  stopAnimationLoop();
  deleteAllTextures();
  deleteAllBuffers();
  deleteAllFramebuffers();
  deleteAllPrograms();
  loseContext?.loseContext();
}
```

上面展示释放顺序，`deleteAll...` 应由渲染器资源清单实现。若使用第三方播放器，应先调用其官方 `dispose()`，不要在库仍运行时直接主动丢上下文。页面意外收到 `webglcontextlost` 时，浏览器会暂停该上下文的 GPU 操作；应用可在事件中 `preventDefault()` 表示希望允许恢复，并等待 `webglcontextrestored` 后重新创建 GPU 资源。旧的纹理、缓冲和程序句柄不能继续使用，CPU 侧保留的图片、动画数据和 shader 源码可用于重建。

```javascript
canvas.addEventListener("webglcontextlost", (event) => {
  event.preventDefault();
  stopAnimationLoop();
  showFallback();
});

canvas.addEventListener("webglcontextrestored", () => {
  rebuildProgramsBuffersAndTextures();
  hideFallback();
  startAnimationLoop();
});
```

主动调用 `WEBGL_lose_context` 通常意味着本实例结束。若要继续使用，应按完整初始化流程创建/恢复上下文和所有 GPU 资源，而不是只重新调用 `drawArrays()`。

### 显存里到底有什么

手机没有一块独立显卡。GPU 和 CPU 共用内存，但 GPU 用到的缓冲、贴图不能随便当普通 JS 对象理解。下面几块会占着不放：

| 资源            | 大约怎么算                           | 会不会因为看不见就释放      |
| --------------- | ------------------------------------ | --------------------------- |
| 颜色缓冲        | 宽 × 高 × 4 字节（RGBA）             | 不会。Canvas 还在，缓冲就在 |
| 深度 / 模板缓冲 | 视实现而定，WebGL 常另有一块         | 不会                        |
| 图集贴图        | Spine atlas、Lottie 图片、上传的纹理 | 不会。和画布缓冲是另外一笔  |
| 合成层          | 浏览器为了上屏再持有的一份           | `opacity: 0` 不一定拆层     |

一张 1260×1428 的颜色缓冲：

```text
1260 × 1428 × 4 = 7,197,120 字节 ≈ 6.9 MiB
```

三张大约 20.6 MiB。这只是颜色缓冲，不含骨骼贴图。贴图往往和画布一样大甚至更大，而且三份播放器会各上传一份。

这只是**量级估算**，不能当作设备监控读数。RGBA8 每像素 4 字节是常见假设；实际实现可能采用不同格式、多个交换缓冲、抗锯齿附件、临时 render target、对齐或压缩纹理。浏览器可能在 Canvas 和合成层之间复用资源，也可能因合成再持有额外副本。因此「颜色缓冲 MiB」适合比较同一实现改前改后的比例，不代表进程总显存或 RSS。

纹理也不能简单按原图文件大小估算。PNG/JPEG 文件通常是压缩数据，解码为 RGBA 后才进入内存；例如 1024×1024 的 RGBA8 纹理约 4 MiB，文件只有几百 KB 也不改变这个基准。若纹理使用 mipmap，完整 mip 链会再增加约三分之一；图集的透明留白和未使用区域也占贴图面积。多个播放器是否共享 GPU 纹理，取决于运行时和资源缓存方式，不能只凭相同 URL 推定共享。

2 倍封顶后，同一块 CSS 区域的颜色缓冲是 840×952×4 ≈ 3.1 MiB。三张都留着大约 9.2 MiB。

### 每帧填充

占用是「放着要多少内存」。填充是「每一帧要写多少像素」。发热主要看填充，因为写像素要动 GPU 和内存带宽。

```text
每秒填充像素 ≈ 缓冲像素 × 帧率 × 还在画的画布张数
```

60 帧、三张 3 倍图都在画：

```text
1,799,280 × 3 × 60 ≈ 3.24 亿像素/秒
```

60 帧、只有当前一张按 2 倍在画：

```text
799,680 × 60 ≈ 0.48 亿像素/秒
```

移动 GPU 很多是分块渲染（Tiled）。大块、每帧都变、还带透明混合的层最伤带宽。Spine 打开了 alpha，这一层每帧都要和后面的页面做混合，不能当成一张不透明图片贴上去。

填充还受「过度绘制」影响。同一屏幕位置如果先后被背景、全屏 Canvas、半透明角色和弹层覆盖，GPU 可能要处理多层像素；即使最终只显示最上层，前面的绘制也未必都能省掉。角色透明区域越大、画布留白越多，实际绘制矩形和混合开销就越可能高于角色可见像素。优化时可收紧画布边界、减少透明留白、避免不必要的全屏透明层，并用真机对比验证。

---

## 5. 暂停、透明、销毁，分别停在哪

这是做多角色、多 tab、多弹窗时最容易误判的地方。

| 做法                         | 用户还能看见吗                 | 绘制循环               | 颜色缓冲还在吗         | GPU 上下文    |
| ---------------------------- | ------------------------------ | ---------------------- | ---------------------- | ------------- |
| 动画 `pause()`，循环仍在     | 画面停在某一帧，或仍在清屏重画 | 还在                   | 在                     | 在            |
| 停掉 `requestAnimationFrame` | 停在最后一帧                   | 停                     | 在                     | 在            |
| CSS `opacity: 0`             | 看不见                         | 看循环有没有停         | 在                     | 在            |
| `display: none`              | 不参与上屏                     | 前台页面里循环默认不停 | 在                     | 在            |
| 从 DOM 移除并 `dispose`      | 没了                           | 下一帧退出             | 资源被删，回收时机偏晚 | 可能还要等 GC |
| `WEBGL_lose_context`         | 没了                           | 应已停止               | 立刻丢掉               | 上下文丢失    |

几个容易记错的事实：

1. **暂停动画时间，不等于暂停渲染。** 很多播放器的 `pause()` 只是把 `delta` 设为 0，`drawFrame` 仍会清屏、提交绘制、再约下一帧。画面不动，GPU 还在写同一块缓冲。
2. **`opacity: 0` 发生在合成阶段**，发生在 WebGL 已经把这一帧画完之后。
3. **缓冲和上下文的生命周期跟播放器实例走**，不跟 CSS 可见性走。要释放，就要销毁实例。只把节点移出文档，浏览器可能过一会儿才回收 WebGL 上下文；显存压力大时会偏晚。`WEBGL_lose_context` 是明确归还的办法。
4. **重新播放如果又 `requestAnimationFrame` 一次，可能叠出两条循环。** 恢复时要先判断循环是不是已经停了，停了才重新要帧。
5. **页面进后台和元素被藏起来不是一回事。** 只有文档不可见（切走 App、锁屏、标签页进后台）时，浏览器才会明显节流 `rAF`。活动页里切 tab、关弹层、滚出屏幕，都要自己停。

移动浏览器对单个页面的 WebGL 上下文数量还有上限，常见大约 8 到 16 个，看系统和浏览器版本。超了会创建失败，或者把更早的上下文挤掉。首页挂 3 个，再叠加开红包、弹窗、游戏，就接近这个上限。挤掉的表现经常是别的 Canvas 突然黑掉，而不是一条好读的报错。

上下文上限不是固定的跨浏览器常数，也不应把「8 到 16」当成产品预算。设备可用内存、浏览器进程、GPU 驱动和页面资源都会影响实际结果。应用侧应监听 `webglcontextlost` / `webglcontextrestored`：丢失时停止动画并展示可恢复状态；恢复后按库的要求重建纹理、着色器和缓冲。若业务用 `WEBGL_lose_context` 主动丢上下文，原上下文不可继续绘制，恢复需要重新初始化资源。

### 可见性与生命周期的实现骨架

把「是否应该渲染」作为一个统一状态，综合文档前后台、组件是否激活、是否进入视口和是否正在播放。不要在多个事件回调里各自无条件调用 `startRendering()`，否则容易重复启动帧循环。

```javascript
const state = {
  pageVisible: document.visibilityState === "visible",
  inViewport: false,
  activeTab: false,
  disposed: false,
  rendering: false,
};

function syncRendering(player) {
  const shouldRender = state.pageVisible && state.inViewport && state.activeTab && !state.disposed;
  if (shouldRender === state.rendering) return;

  state.rendering = shouldRender;
  if (shouldRender) {
    player.startRendering();
    player.setAnimation("idle", true);
  } else {
    player.stopRendering();
    player.pause();
  }
}

document.addEventListener("visibilitychange", () => {
  state.pageVisible = document.visibilityState === "visible";
  syncRendering(player);
});

const observer = new IntersectionObserver(([entry]) => {
  state.inViewport = entry.isIntersecting;
  syncRendering(player);
});
observer.observe(container);

function dispose() {
  state.disposed = true;
  syncRendering(player);
  observer.disconnect();
  document.removeEventListener("visibilitychange", onVisibilityChange);
  player.dispose();
}
```

上面是状态组织示意，不是对所有 Spine 版本可直接复制的完整组件：`pause()`、`dispose()` 和动画切换的实际语义要以当前 SDK 版本为准；事件处理函数也应保存同一个引用以便移除。某些播放器的 `stopRendering()` 会保留最后一帧，重启时需检查是否要恢复动画时间或重新绘制。组件销毁时先停止循环、解绑监听、断开观察器，再调用 SDK 的销毁接口。

---

## 6. 常见动画方案，贵在哪

| 方案                                | 画面停住之后                        | 主要成本                                               | 适合                                 |
| ----------------------------------- | ----------------------------------- | ------------------------------------------------------ | ------------------------------------ |
| CSS `transform` / `opacity`，播完停 | 合成层可以还在，绘制停了            | 低，只要别无限循环、别加模糊                           | 按钮反馈、短位移、淡入               |
| CSS 无限循环、阴影、模糊            | 一直在画                            | 主线程或合成器持续忙                                   | 尽量少，能停就停                     |
| 序列帧 / 大图轮播                   | 图片解码结果可能缓存着              | 解码、上传，多张大图占内存                             | 短循环；图要按显示尺寸裁             |
| GIF / APNG                          | 浏览器代播，页面几乎停不掉          | 解码全帧，不能很好暂停                                 | 小图标。大图不适合当主视觉           |
| `<video>`                           | 暂停后解码停，缓冲还在              | 有硬件解码时，不透明视频往往比自己用 Canvas 画视频便宜 | 不透明的短片。透明通道视频要单独评估 |
| Canvas 2D                           | 停 `rAF` 就不再填像素               | 缓冲按画布尺寸，JS 画复杂矢量时主线程重                | 图表、少量粒子                       |
| WebGL / Spine / Pixi                | 停渲染循环才不再填；上下文还在      | 缓冲 × 倍率 × 张数，外加贴图                           | 骨骼动画。同时存在的播放器要少       |
| Lottie（SVG / Canvas）              | 看实现。Canvas 版和 Canvas 同一套账 | JSON 很大时解析也贵；循环不销毁就一直画                | 短动画。播完销毁                     |

视频不是天然低成本：硬件解码器可能很省，但高分辨率、多路同时播放、透明视频、持续合成仍会耗电。暂停后解码通常停止推进，但解码队列、已分配的图像缓冲和播放器资源可能继续占内存；离开页面时应暂停并按业务需要释放媒体资源。GIF/APNG 也不是「图片所以免费」，浏览器需要持续解码帧，且开发者可控的暂停能力较弱。

选型时用两个数，而不是用「这个库流不流畅」：

- **同时活着的缓冲面积** = 每张缓冲像素 × 张数。决定内存。
- **每秒填充像素** = 缓冲面积 × 实际还在画的张数 × 帧率。决定发热。

一个全屏 3 倍 Canvas 播 1.5 秒然后销毁，填充总量往往小于一个半屏 3 倍 Canvas 在首页闲置循环 3 分钟。

---

## 7. 案例：活动首页的三张 Spine

### 测到什么

三张 Canvas，对应首页三个 tab 的 IP。CSS 都是 420×476，缓冲都是 1260×1428。

| 画布    | CSS     | buffer    | 像素      |
| ------- | ------- | --------- | --------- |
| 第 1 张 | 420×476 | 1260×1428 | 1,799,280 |
| 第 2 张 | 420×476 | 1260×1428 | 1,799,280 |
| 第 3 张 | 420×476 | 1260×1428 | 1,799,280 |
| 合计    |         |           | 5,397,840 |

同一段探针里，主线程长任务是 0。脚本自己在要帧，得到约 57 fps，说明主线程跟得上，**不能**把它理解成「页面空闲时也必须是 57 帧」。空闲时如果没有任何动画要帧，浏览器可以不画。这里的问题是 Spine 自己一直在要帧。

420×3 = 1260，476×3 = 1428。这台手机的 `devicePixelRatio` 是 3。

### SDK 实际在做什么

使用的是 `spine-player 4.2.73`。它的 `resize` 每一帧都会执行，核心就是：

```javascript
var ratio = window.devicePixelRatio || 1;
canvas.width = Math.round(canvas.clientWidth * ratio);
canvas.height = Math.round(canvas.clientHeight * ratio);
```

播放器构造时就 `requestAnimationFrame` 进入 `drawFrame`。官方 `pause()` 把 `paused` 设为 true，时间增量为 0，但这一帧仍然会 `resize`、清屏、`drawSkeleton`，并约下一帧。

首页三个播放器一开始都创建。当前 tab 的 `idle` 是 `loop: true`。另外两个调用了 `pause()`，CSS 是 `opacity: 0`。按上一节的表，这只做到了「用户看不见、动画时间停住」，绘制循环、缓冲、WebGL 上下文都还在。

SDK 另外提供了两个方法，这次用的就是它们：

- `stopRendering()`：设 `stopRequestAnimationFrame = true`，当前约好的下一帧跑完后不再约新帧。
- `startRendering()`：把标记清掉，并重新要一帧。

### 这次做了两件事

都在公共组件 `SpinePlayer.vue` 里，首页三个 IP 和开红包弹窗会一起走到。

1. **绘制倍率封顶为 2**，并且和设备倍率取更小值。3 倍屏上单张缓冲从 1260×1428 降到 840×952，约 180 万像素降到约 80 万。1 倍屏不会被抬到 2 倍。
2. **`pause()` 时额外 `stopRendering()`，`resume()` 时只有循环确实停过才 `startRendering()`。** 避免恢复时和还在跑的循环叠成双倍帧率。切回 tab 从停住的那一帧继续，不用重新下骨架。

做完之后的账：

| 状态                                    | 颜色缓冲大约           | 每帧还在写的像素 |
| --------------------------------------- | ---------------------- | ---------------- |
| 改前，三张 3 倍都在画                   | 3 × 6.9 MiB ≈ 20.6 MiB | 约 540 万        |
| 改后，三张按 2 倍留在显存，只画当前 tab | 3 × 3.1 MiB ≈ 9.2 MiB  | 约 80 万         |

「每帧还在写的像素」这里是活跃画布的缓冲面积估算。按 60fps 折算，改前约 3.24 亿像素/秒，改后约 0.48 亿像素/秒，理论填充量约为改前的 15%。实际功耗比例不会严格等于 15%，因为还有骨骼更新、纹理采样、透明混合、CPU 调度、屏幕刷新、温控和系统功耗等成本。

第二行的内存没有降到一张的量。`stopRendering` 停的是填充，不是分配。三份上下文和贴图还在。如果以后还要降内存，就要改成切 tab 时销毁播放器，离开的实例 `dispose`，并丢掉 WebGL 上下文。代价是切回来要重新加载，需要占位图盖住空档。

### 这个案例里可以带走的判断

- 缓冲是 3 倍，是因为**这台手机**的设备像素比是 3，不是因为 Spine 写死了 3。
- 长任务为 0 仍然会烫，因为贵的是 GPU 填充。
- `opacity: 0` 和 `pause()` 解决的是「看不看得见」，不解决「画不画、内存还在不在」。
- 封顶倍率是清晰度和填充的交换。2 倍相对 3 倍，边长少三分之一，面积大约少一半（9 倍 CSS 面积变成 4 倍）。角色是插画风格时，通常比 UI 细线更能接受这一点。

---

## 8. 怎么检测

用真机。桌面浏览器默认常常是 1 倍或 2 倍，而且不会把 SoC 跑到发烫。电脑上可以看帧率和调用栈，不能代替摸机身。

安卓：打开 USB 调试，电脑 Chrome 访问 `chrome://inspect`。iPhone：手机 Safari 打开网页检查器，用数据线连 Mac，从 Mac 的 Safari「开发」菜单进页面。

### 先看画布

在页面控制台执行。它统计的是缓冲，不是 CSS：

```javascript
(() => {
  const list = [...document.querySelectorAll("canvas")].map((canvas) => ({
    css: `${Math.round(canvas.clientWidth)}x${Math.round(canvas.clientHeight)}`,
    buffer: `${canvas.width}x${canvas.height}`,
    pixels: canvas.width * canvas.height,
    mib: +((canvas.width * canvas.height * 4) / 1024 / 1024).toFixed(2),
  }));
  const pixels = list.reduce((sum, item) => sum + item.pixels, 0);
  console.table(list);
  console.log({
    canvasCount: list.length,
    pixels,
    colorBufferMiB: +((pixels * 4) / 1024 / 1024).toFixed(2),
    devicePixelRatio: window.devicePixelRatio,
  });
})();
```

`mib` 只按颜色缓冲估算，不含贴图和深度缓冲。`buffer` 远大于 `css`，就是按设备像素比在画。

### 再看是 CPU 还是 GPU

- Performance 里主线程几乎空、没有长任务，但画面在动：优先查 Canvas、视频、无限 CSS、模糊。
- 主线程每帧都很满：查 JS、强制布局、框架重复渲染。
- 静置录制 5 秒。如果时间轴上每帧都有 Spine、`requestAnimationFrame` 或 Composite，说明空闲时没有停。
- Rendering 面板打开 Paint flashing。页面不动却一直绿闪的区域，就是还在绘制。

安卓还可以隔一分钟看一次温度趋势：

```bash
adb shell dumpsys thermalservice
```

皮肤温度是滞后的。先看缓冲面积和是不是还在画，再用温度做对照。

### 一个容易看错的帧率

自己写一个 10 秒的 `requestAnimationFrame` 计数，得到的 fps 是「在我不断要帧的这 10 秒里，浏览器给了多少帧」。它能证明主线程卡不卡，不能证明页面原本有没有在画。判断「还在不在画」，要看是谁在要帧，以及 Canvas 像素变不变。

还要把几种时间指标分开：

- **回调帧率**：你的 `requestAnimationFrame` 每秒执行几次，不代表实际有新像素上屏。
- **渲染帧率**：动画状态变化并完成绘制的帧数。静止画面可以只有一次绘制。
- **呈现帧率**：合成器实际提交给显示设备的帧数，受刷新率、掉帧和系统调度影响。
- **帧时间**：每帧耗时。60fps 的预算约 16.7ms，120fps 约 8.3ms；偶发平均值好看，也可能有明显长帧。

页面录制工具、浏览器 Performance 面板和设备系统功耗统计看到的是不同阶段。评估动画体验时同时观察帧时间分布、长帧、主线程、GPU 活动和温度趋势；不要只用一个 FPS 数字下结论。

### Canvas / WebGL 尺寸上限

画布尺寸不只受内存限制。浏览器和 GPU 对最大纹理尺寸、最大视口、最大缓冲区大小有实现限制，WebGL 可查询 `MAX_TEXTURE_SIZE` 等参数，但这些值不代表设备能长期稳定容纳对应尺寸。画布太大时可能创建失败、被限制、丢失上下文或造成明显掉帧。全屏 DPR 直接乘上去时，面积会按 DPR 平方增长；还应考虑长边尺寸和同时存在的画布数量。

```javascript
const gl = canvas.getContext("webgl2") || canvas.getContext("webgl");
const maxTextureSize = gl ? gl.getParameter(gl.MAX_TEXTURE_SIZE) : null;
console.log({ width: canvas.width, height: canvas.height, maxTextureSize });
```

`MAX_TEXTURE_SIZE` 仅是能力上限，不是推荐画布大小。项目仍应按目标机型设预算，并针对低端安卓机、iPhone 以及 App WebView 做真机回归。

---

## 9. 做页面时可以按这个顺序判断

1. 这个动画是播一次，还是人停在页面上的整段时间都在播。后者先考虑能不能停、能不能出屏就停。
2. 同时存在几块 Canvas / WebGL。能复用一个播放器就不要预创建多个。预加载可以预加载 JSON 和图片，不必预创建上下文。
3. 缓冲倍率是否直接等于 `devicePixelRatio`。主视觉、循环角色，优先考虑封顶到 2。细线、文字、二维码不要放进被降倍的 Canvas。
4. 不可见时停的是渲染循环，还是只改了透明度。切 tab、关弹窗、滚出视口、页面 `visibilitychange` 都要有对应的停和恢复。
5. 恢复播放时不要重复 `requestAnimationFrame`。
6. 真正离开的实例要销毁。如果销毁后内存工具里上下文还在，再补 `WEBGL_lose_context`。
7. CSS 侧少用持续的 `backdrop-filter`、大阴影、同时许多 `will-change`。
8. 上线前用第 8 节的脚本在 3 倍屏真机上看一次 `buffer` 和张数。期望是：不可见的那几张不再每帧变，可见的那张缓冲不超过 CSS 尺寸的 2 倍。

---

## 10. 名词对照

| 说法                          | 指什么                                                                      |
| ----------------------------- | --------------------------------------------------------------------------- |
| CSS 尺寸                      | 布局盒子。探针里的 `css`，例如 420×476                                      |
| buffer / 缓冲 / backing store | Canvas 位图的像素尺寸，`canvas.width` × `canvas.height`                     |
| 像素个数                      | 缓冲宽 × 缓冲高。三倍边长对应九倍个数                                       |
| devicePixelRatio              | 浏览器给的 CSS 像素到物理像素的比值。SDK 读取它，不负责测量屏幕             |
| 颜色缓冲                      | GPU 里存这一帧颜色的内存，大约宽 × 高 × 4 字节                              |
| 填充                          | 每一帧实际写下的像素。决定发热，比「缓冲还在」更直接                        |
| 合成                          | 浏览器把已经画好的各层贴到屏幕上。`opacity` 发生在这里                      |
| 长任务                        | 主线程一次占用超过 50ms 的 JS。它为 0 只能说明 JS 没堵住，不能说明 GPU 空闲 |
| 渲染循环                      | `requestAnimationFrame` 或播放器内部的 `drawFrame` 链。停循环才停止填充     |
| 帧时间                        | 两次呈现或绘制之间的时间间隔。帧时间越稳定，动画越流畅                      |
| 合成层                        | 浏览器为独立更新内容维护的层；实现和显存占用由浏览器决定                    |
| 过度绘制                      | 同一屏幕区域被多次绘制或混合，透明大层尤其容易产生                          |
| 纹理                          | GPU 可采样的图像资源；解码后大小与网络文件大小不同                          |
| 上下文丢失                    | WebGL 资源不可继续使用的状态；恢复时需按运行时要求重建资源                  |
