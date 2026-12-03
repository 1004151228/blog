# 布尔前缀的艺术-别再把变量命名为 "Flag" 了

_你接手了一份代码，看到这样的东西：_

```csharp
public class OrderProcessor
{
    private bool open;
    private bool flag;
    private bool done;
    private bool status;

    public void Process(bool check)
    {
        if (open && flag)
        {
            flag = false;
            status = true;
        }

        if (done)
        {
            // 这里到底发生了什么？
        }
    }
}
```

可读吗？完全不。

`open` 是什么意思？店铺开门了？文件应该打开？`flag` 又是什么？这个变量简直在大喊"我以后再改"。而 `done` 到底是一个问题（"是不是完成了？"）还是一个命令（"标记为完成"）？

布尔变量名是隐藏的地雷。平时看起来无害，直到凌晨三点线上出问题时，你要花时间去猜它到底代表什么。

**歧义会孕育 Bug。** 一位评审看到 `if (done)`，只能凭猜测理解意图。一位维护者把 `flag = false` 改了一下，却不小心把他没理解的逻辑反过来了。`if (!flag)`……这到底是把它打开，还是把它关掉？

布尔变量名之所以重要，是因为它们不是抽象标签，而是**问题**。你的代码在提问，布尔值给出"是"或"否"的回答。如果变量名不是一个清晰的问题，那答案也就没有意义。

## 解决方案：四个前缀

99% 的布尔命名场景，用四个前缀就能覆盖。只要坚持用这些前缀，每个布尔变量都会变成清晰、合乎语法的问题。

**1. IS：身份与状态** —— 用 `is` 描述某个东西**现在是**什么，通常搭配形容词。

- **好：** `isActive`（是否激活）、`isDeleted`（是否已删除）、`isEmpty`（是否为空）
- **坏：** `isAccess`（语法不对，应该用 `hasAccess`）

**2. HAS：包含与特性** —— 用 `has` 描述所有权或包含关系，搭配名词。

- **好：** `hasAccess`（是否有权限）、`hasChildren`（是否有子项）、`hasValidationErrors`（是否有校验错误）
- **坏：** `hasActive`（语法不对，应该用 `isActive`）

**3. CAN：能力** —— 用 `can` 检查权限或潜在动作。

- **好：** `canEdit`（能否编辑）、`canDelete`（能否删除）、`canRetry`（能否重试）
- **坏：** `canAdmin`（含义模糊，应该用 `isAdmin` 或 `canAdminister`）

**4. SHOULD：意图** —— 用 `should` 描述系统需要做的业务决策。这把"我们能做什么"和"我们想做什么"分离开。

- **好：** `shouldRetry`（是否应该重试）、`shouldCacheResponse`（是否应该缓存响应）
- **坏：** `shouldUser`（不完整，是 `shouldCreateUser` 吗？）

坚持这份清单。当你混用它们时——比如写出 `isAccess` 或 `hasActive`——你会强迫读者停下来在脑中重新解析一遍句子。这种摩擦，正是 Bug 溜进来的地方。

| 前缀 | 领域 | 作用 | 示例 |
|---|---|---|---|
| IS | 身份 / 状态 | 描述对象当前**是**什么 | `isActive`、`isEmpty` |
| HAS | 包含 | 描述所有权或特性存在 | `hasChildren`、`hasAccess` |
| CAN | 能力 | 描述权限或潜在动作 | `canEdit`、`canRetry` |
| SHOULD | 意图 / 逻辑 | 描述业务规则的建议 | `shouldCache`、`shouldRetry` |

## "禁止负向命名"原则

这里是最重要的一条规则：**永远不要在变量名里使用否定。**

避免 `isNotEnabled`、`hasNoAccess`、`isDisabled` 这样的命名。

为什么？因为迟早你会需要判断相反的状态。`if (!isDisabled)` 会强迫你的大脑做双重否定的计算："如果不是被禁用……"

对比一下：`if (isEnabled)` —— 一目了然。

否定命名在写的当下感觉很自然（"我要判断这个是不是被禁用了"），但对之后每一个读代码的人都是税。重构工具会让这更糟：如果你反转一个 `if` 语句，IDE 可能"贴心地"把 `isDisabled` 重命名为 `isNotDisabled`。这样一来，代码就变得对人类读者充满敌意了。

**例外情况：** 唯一可以接受否定命名的场景，是你在镜像一个外部 API 或 HTML 属性本身就是负向默认的，比如 `noValidate`。即便如此，也要把它隔离在边界层。在你自己的领域逻辑里，永远把它映射为正向：`bool shouldValidate = !request.noValidate;`。

## 上下文很重要（"布尔陷阱"）

上面的规则对**属性**（状态）非常适用，但对**参数**（函数入参）会失效。

这就是所谓的"布尔陷阱"：

```csharp
// NHibernate 里真实的代码
schemaExport.Execute(false, true, false);
```

请快答：第二个 `true` 是什么意思？你根本不知道。你必须去翻库的源码才能搞清楚。

如果你看到 `Execute(bool, bool, bool)` 这样的方法签名，你看到的就是一个设计缺陷。

**如何修正：**

**1. 拆分方法** —— 如果这个布尔完全改变了方法行为，就拆成两个方法。

```csharp
// 坏
email.Send(message, true); // true 是"立即发送"？还是"高优先级"？

// 好
email.SendImmediately(message);
email.SendQueued(message);
```

**2. 使用枚举** —— 如果存在多种模式，给它们起名字。

```csharp
// 坏
file.Write(data, true);

// 好
file.Write(data, WriteMode.Append);
```

**3. 使用配置对象** —— 如果有多个 flag，用一个对象把它们包起来。

```csharp
// 坏
export.Execute(false, true, false);

// 好
export.Execute(new ExportOptions {
    Script = false,
    Export = true,
    JustDrop = false
});
```

## 反模式清单

如果你想清理代码，在代码评审中要警惕以下这些具体的坏味道。

**1. "耸肩"变量** —— 像 `flag`、`done`、`check` 这种名字，完全告诉不了你**在追踪什么**。

- **坏：** `if (check)`
- **修：** `if (isPaymentVerified)`

**2. 语法错配** —— 破坏前缀规则会打乱心智模型。

- **坏：** `if (user.hasActive)`
- **修：** `if (user.isActive)`

**3. 双重否定** —— 任何时候看到 `!` 挨着 `Not` 或 `No`。

- **坏：** `if (!isNotEnabled)`
- **修：** `if (isEnabled)`

**4. 多用途布尔** —— 一个变量偷偷地追踪着三件不同的事。

- **坏：** `isValid`（实际上同时检查用户是否存在、是否有邮箱、是否激活）
- **修：** 把它显式化。

  ```csharp
  bool isReadyForBilling = user.Exists && user.HasEmail && user.IsActive;
  ```

**5. 漂移的 Flag** —— 一个局部布尔变量被反复复用在不同的逻辑阶段。

- **坏：**

  ```csharp
  bool error = false;
  if (!Save()) error = true;
  if (!error && !SendEmail()) error = true;
  return error;
  ```

- **修：** 用一个 Result 对象，或提前 return。别把布尔变量当垃圾桶反复回收。

## 结语

命名从来不是关于风格，而是关于**共情**。

当你把布尔命名成 `flag`，你写的是当下的自己。当你把它命名成 `isProcessed`，你写的是六个月后要来这份代码里修 Bug 的那个可怜人。而那个人，很可能就是你自己。

**对未来的自己好一点。**
