# Case Study: Harmony Patch Silent Failures

The most dangerous bugs in reflection-based modding: patches that compile but never execute.

## Background

[SMAPI](https://smapi.io/) uses [Harmony](https://harmony.pardeike.net/) for runtime patching of Stardew Valley methods. Harmony patches use `[HarmonyPatch]` attributes to target methods by name and parameter types. If the target doesn't exist, the patch is silently skipped — no error, no warning, no crash.

## The 6 Dead Patches

All 6 were written, compiled, and deployed before anyone noticed they did nothing.

### 1. Field vs Property Confusion

```csharp
// WRONG — castingPower is a FIELD, not a property
[HarmonyPatch(typeof(FishingRod), "castingPower", MethodType.Getter)]
```

`MethodType.Getter` only works on C# properties. Fields need direct access via a method prefix on something that uses the field:

```csharp
// CORRECT — access field directly in a method prefix
[HarmonyPatch(typeof(FishingRod), nameof(FishingRod.doDoneFishing))]
[HarmonyPrefix]
private static void FishingRod_doDoneFishing_Prefix(FishingRod __instance)
{
    float power = __instance.castingPower; // direct field access
}
```

### 2. Method Doesn't Exist (Wrong Name)

```csharp
// WRONG — method name guessed from convention
[HarmonyPatch(typeof(Tool), "beginUsingTool")]
```

Actual method name was `beginUsing`. The `Tool` suffix was assumed from other similar APIs.

### 3. Method Doesn't Exist (Removed in Update)

```csharp
// WRONG — existed in SDV 1.5, removed in 1.6
[HarmonyPatch(typeof(Farmer), "getFishingTreasureChance")]
```

API drift between game versions. The method was refactored out.

### 4-5. Methods Don't Exist (Complete Fabrication)

```csharp
[HarmonyPatch(typeof(MineShaft), "chooseStoneType")]
[HarmonyPatch(typeof(MineShaft), "getOreToDrop")]
```

These sounded plausible based on other games' APIs. Neither exists in Stardew Valley.

### 6. Field Doesn't Exist

```csharp
[HarmonyPatch(typeof(Tool), "StaminaCost", MethodType.Getter)]
```

`Tool.StaminaCost` was inferred from the existence of stamina cost mechanics. The actual implementation uses `Farmer.set_Stamina`.

## Detection

The only reliable detection method:

```csharp
// In ModEntry.cs, after Harmony.PatchAll():
var harmony = new Harmony(ModManifest.UniqueID);
var patchedMethods = harmony.GetPatchedMethods();
foreach (var method in patchedMethods)
{
    Monitor.Log($"Patched: {method.DeclaringType?.FullName}.{method.Name}", LogLevel.Debug);
}
```

Then verify the count matches expectations. 6 patches registered, 5 methods in the log → one is dead.

## Prevention Checklist

Before committing any Harmony patch:

```
[ ] Grep target DLL for exact method/field/property name
[ ] Confirm it's a field vs property (MethodType.Getter trap)
[ ] Check SDV version compatibility (1.5 vs 1.6 API changes)
[ ] Write a runtime log line in the patch to confirm it fires
[ ] If unsure, mark [待验证] — don't build dependencies on it
```

## The Real Cost

None of these failures produced errors. The mod loaded fine. The UI showed the relic effects as active. The player saw "+15% Cast Distance" in the tooltip.

But nothing happened in-game.

The player's trust in the mod eroded silently, one dead feature at a time. This is worse than a crash — crashes get fixed. Silent failures accumulate until the player uninstalls without ever knowing what was supposed to work.
