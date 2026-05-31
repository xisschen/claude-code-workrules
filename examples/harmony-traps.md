# 案例研究：Harmony Patch静默失效 · Case Study: Harmony Patch Silent Failures

> 反射式Mod开发中最危险的bug：编译通过但从未执行的patch。
> *The most dangerous bugs in reflection-based modding: patches that compile but never execute.*

---

## 背景 · Background

[SMAPI](https://smapi.io/) 使用 [Harmony](https://harmony.pardeike.net/) 对星露谷方法进行运行时patch。Harmony patch使用 `[HarmonyPatch]` attribute通过名称和参数类型定位目标方法。如果目标不存在，patch被**静默跳过**——没有error、没有warning、没有crash。*SMAPI uses Harmony for runtime patching. If the target doesn't exist, the patch is silently skipped — no error, no warning, no crash.*

---

## 6个死Patch · The 6 Dead Patches

全部6个都在被部署后几周才被发现什么都没做。*All 6 were written, compiled, and deployed before anyone noticed they did nothing.*

### 1. 字段vs属性混淆 · Field vs Property Confusion

```csharp
// ❌ 错误 —— castingPower 是字段(FIELD)，不是属性(Property)
// MethodType.Getter 只对属性有效！
[HarmonyPatch(typeof(FishingRod), "castingPower", MethodType.Getter)]
```

字段需要借助包含它的方法的prefix，直接访问实例 · *Fields need a method prefix for instance access:*

```csharp
// ✅ 正确 —— 通过方法的prefix直接访问字段
[HarmonyPatch(typeof(FishingRod), nameof(FishingRod.doDoneFishing))]
[HarmonyPrefix]
private static void FishingRod_doDoneFishing_Prefix(FishingRod __instance)
{
    float power = __instance.castingPower; // 直接字段访问
}
```

### 2. 方法名猜错了 · Wrong Method Name

```csharp
// ❌ 错误 —— 从其他API的名称惯例推测的
[HarmonyPatch(typeof(Tool), "beginUsingTool")]
```

实际方法名是 `beginUsing`。`Tool` 后缀是基于其他类似API自己加上的。*Actual method name was `beginUsing`. The `Tool` suffix was assumed.*

### 3. 方法被版本更新移除了 · Method Removed in Update

```csharp
// ❌ 错误 —— SDV 1.5存在，1.6被移除了
[HarmonyPatch(typeof(Farmer), "getFishingTreasureChance")]
```

游戏版本间的API漂移。方法被重构掉了。*API drift between game versions. The method was refactored out.*

### 4-5. 方法根本不存在（纯臆造）· Complete Fabrication

```csharp
[HarmonyPatch(typeof(MineShaft), "chooseStoneType")]
[HarmonyPatch(typeof(MineShaft), "getOreToDrop")]
```

听起来合理——其他游戏有类似API。星露谷没有。*Sounded plausible. Neither exists.*

### 6. 字段根本不存在 · Field Doesn't Exist

```csharp
// ❌ 错误 —— 从"存在体力消耗机制"推测有这个字段
[HarmonyPatch(typeof(Tool), "StaminaCost", MethodType.Getter)]
```

`Tool.StaminaCost` 是基于体力消耗机制的存在推断出来的。实际实现在 `Farmer.set_Stamina`。*Inferred from the existence of stamina mechanics. Actual implementation uses Farmer.set_Stamina.*

---

## 怎么发现 · How to Detect

唯一可靠的检测方法——patch后数一下注册了几个 · *The only reliable detection — count registered patches after patching:*

```csharp
// 在 ModEntry.cs 里，Harmony.PatchAll() 之后：
var harmony = new Harmony(ModManifest.UniqueID);
var patchedMethods = harmony.GetPatchedMethods();
foreach (var method in patchedMethods)
{
    this.Monitor.Log($"Patched: {method.DeclaringType?.FullName}.{method.Name}", LogLevel.Debug);
}
```

然后对比日志数量和预期数量。6个patch注册了，日志只有5个方法 → 有1个是死的。*Then compare log count to expected count. 6 patches registered, 5 methods logged → one is dead.*

---

## 预防清单 · Prevention Checklist

每次提交Harmony patch前 · *Before committing any Harmony patch:*

```
[ ] 在反编译DLL中grep目标方法/字段/属性的确切名称
[ ] 确认是字段还是属性（MethodType.Getter陷阱）
[ ] 检查SDV版本兼容性（1.5 vs 1.6 API变化）
[ ] 在patch里加一行运行时log，确认它确实执行了
[ ] 不确定就标注 [待验证] ——不要在此之上构建依赖
```

---

## 真正的代价 · The Real Cost

这些失败没有一个产生error。Mod正常加载。UI显示遗物效果为激活状态。玩家看到"+15% 抛竿距离"的tooltip。*None of these failures produced errors. The mod loaded fine. The UI showed the relic effects as active.*

但游戏里什么都没发生。*But nothing happened in-game.*

玩家对Mod的信任被一个接一个的静默失效悄悄侵蚀。这比crash更糟糕——crash会被修。静默失效只会积累，直到玩家卸载，永远不知道什么功能本该生效。*The player's trust eroded silently, one dead feature at a time. Worse than a crash — crashes get fixed. Silent failures accumulate until the player uninstalls without ever knowing what was supposed to work.*
