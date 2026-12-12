# 摸鱼王的模组兼容补丁 / DeepSpaceCompatPatch｜工坊 3851104026

> 蒸馏自反编译源码 `缓存文件夹\decomp_ws\3851104026`（**23 个 .cs / 约 6300 行**，`DdaExtensionPatches.cs` 单文件 265 KB、`AutoChemCompatPatches.cs` 181 KB）。
> 元数据：模组 id `local.deepspace_compat_patch`、`<ModVersion>2.6.1`、DLL `DeepSpaceCompatPatch.dll`（552,960 字节）、**无 `<GameVersions>`、无 `<Capabilities/>`**、`<Prerequisites>` 里列了 **55 个 `<Mod>`**。
> 一句话价值：**"一个人给 55 个互不相识的模组做联动"的工程样本** —— 靠"声明式可读白名单 + 运行时探测 + 按名打补丁 + 分档隔离"四件套，把 430 处补丁塞进一个 DLL 还不炸。
> 与 [21-跨模组冲突案例库](../21-跨模组冲突案例库.md) 的关系：21 号讲"怎么判断真假冲突"，本文讲"**真要做兼容时，代码该怎么组织**"；与 `references/compat-conflict-triage.md` 的"能力≠会拦"互补——这里是"探测≠能打"。
> **本文行号均来自该反编译目录**；未实测运行的部分标注「（未实测）」。

## 0 速览：架构四层

| 层 | 文件 | 职责 |
| --- | --- | --- |
| 入口 | `CompatMod.cs`（44 KB，含 17 项模块表） | `IMod`；`EnsureInstalled()` 一次性装载所有模块；单一 Harmony 实例；计时与统计日志 |
| 模块协议 | `ICompatModule.cs`(28 行)、`CompatTier.cs`(8 行)、`DelegateCompatModule.cs`(75 行) | 17 个模块共用一套接口；档位枚举 L1/L2/L3 |
| 配置 | `CompatConfig.cs`(280 行) | 12 个分类开关（化学核心 / DDA / ACM / AZ / 升级精度 / 酿造农牧 / 动力工具 / 小窝重构 / 技能树 / 化学扩展 / 自动化系列 / 当铺套件） |
| 具体模块 | 16 个 `*Patches.cs` / `*Module.cs` | 每个目标模组一块，430 处 `CompatMod.Patch(...)` |

**硬数字（实测数过）**：`CompatMod.Patch(` 调用 **430 处**，分布 `DdaExtension` 57 / `FarmRanchSynergy` 47 / `AutoChem` 44 / `Upgrade` 35 / `Chem` 35 / `XiaowoReborn` 34 / `PrecisionExpansion` 31 / `ChemSynergy` 28 / `SkillTree` 19 / `CorpArtisan` 19 / `UpgradeUx` 17 / `DsDangpuSuite` 16 / `PowerIndustry` 13 / `Brewing` 13 / `ChemExpansions` 11 / `AzChem` 6 / `AutoSeries` 5。

## 1 关键机关：`<Prerequisites>` 不是"依赖"，是"可读白名单"

`manifest.xml` 里 55 个 `<Mod>`，可作者的说明写着"**你不需要这 55 个全装**，没装的自动跳过"。这两句不矛盾，因为 1.0.1.5 的加载器里 prerequisites 有两种含义、**只有一种是硬的**：

- **软**：`ModLoader.ValidatePrerequisites()`（`ModLoader.cs:1994`）只对缺失项打一行 `Debug.LogWarning`，**不拒绝加载**。
- **硬**：`ModLoader.ListedAssemblyNames()` / `PrerequisiteAssemblyNames()`（`ModLoader.cs:665-680`）把"我自己声明的程序集 + 所有 prereq 的声明程序集"合成一份**白名单**；文件夹里出现不在这份名单里的 DLL，就判 `ui_mods_enable_unlisted`（`ModLoader.cs:725`）拒绝启用。

所以这份 55 项名单的真实用途是：**换来"可以反射读取这些模组程序集"的许可**，从而不必申请 `reflection-external` 能力（作者说明原话：*The manifest lists 35 mod IDs only so ModReflect can read them without special permissions*）。装了几个就联动几个，逻辑由运行时判断，不由名单判断。

> 对照：`全自动化学机`（3843663657）的说明里写"没先启 AutomationCore 会被拒载 `unlisted-reference`"，那是**另一种**失败——它引用了一个没写进名单的 DLL 类型。两者区别是「名单里没有 → 拒载」vs「名单里有但没装 → 只警告」。

## 2 运行时探测：装没装、叫什么、能不能调

三个原语，全部零异常返回（找不到就是 `null`，调用方自己判）：

```csharp
// 1) 这个模组正在跑吗 —— 遍历 ModLoader.Mods 的快照
internal static bool IsModRunning(string modId);

// 2) 这个类型存在吗 —— 按 "命名空间.类型名" 找，带缓存
internal static Type FindTypeSafe(string fullName);

// 3) 把这个静态方法绑成委托，一次解析、之后直接调
internal static T BindStatic<T>(Type type, string method) where T : Delegate;
```

模块里的典型写法（`ChemExpansionsCompatModule.cs:100-146`）：

```csharp
_hasChemX = CompatMod.IsModRunning("chemx");
if (!_hasChemX && !_hasBetterChem && !_hasBloodWorks && !_hasQuickReactions) return;  // 一个都没装就整块跳过
if (_hasChemX)
{
    _cxProductsType = CompatMod.FindTypeSafe("ChemX.HouseholdProducts");
    _cxForRecipe    = CompatMod.BindStatic<Func<ChemFinisherRecipe, object>>(_cxProductsType, "ForRecipe");
}
```

接着在真正挂补丁前**再判一次全齐**（`ChemExpansionsCompatModule.cs:152`）：

```csharp
if (_hasBetterChem && _hasChemX && _cxForRecipe != null && _cxPressSelected != null && _bcSelectedRecipe != null)
```

这三层的意义：目标模组**没装** → 第一层跳过；装了但**改了类名** → 第二层拿到 null；类还在但**改了方法名** → 第三层拦住。任何一层断了，只少一条联动，不会抛异常、不会把整包补丁带崩。

底层用的是原版自己的反射入口，不是 `AccessTools`：`ModReflect.Target(Type, string, Type[])` / `ModReflect.Target(string typeName, string, Type[])`（`ModReflect.cs:243` / `:276`），外面再包一层 `FindMethodSafe` 加缓存（`CompatMod.cs:729`）。

## 3 打补丁的方式：按名 + 按签名，找不到就返回 false

不用 `[HarmonyPatch]` 特性（特性是编译期绑定的，目标改名就整个类炸），而是**运行时手工 `harmony.Patch`**：

```csharp
internal static bool Patch(Harmony harmony, Type targetType, string targetMethod, Type[] targetSignature,
                           Type patchHolder, string prefixName = null, string postfixName = null,
                           string finalizerName = null, int prefixPriority = -1, int postfixPriority = -1);
```

（`CompatMod.cs:844`；内部先 `FindMethodSafe`，拿不到就直接 `return false`，然后 `harmony.Patch(original, prefix, postfix, null, finalizer)` 在 `:890`。）

补丁方法本身写在模块类里、按名字取（`typeof(X).GetMethods(BindingFlags.DeclaredOnly | Static | Public | NonPublic)`），所以**一个模块的补丁方法名和它要打的补丁名解耦**，改目标模组只要改一行字符串。

## 4 分档：L1 / L2 / L3 不是摆设

```csharp
internal enum CompatTier
{
    L1_ConflictGuard = 1,   // 只防冲突：拦住两个模组互相踩的那一下
    L2_DataBridge       ,   // 数据桥：把 A 的产物翻译成 B 认得的字段
    L3_DeepAutomation       // 深度自动化：接管流程，让 A 的机器吃 B 的原料
}
```

17 个模块的档位分布（模块表 `CompatMod.cs:168-186`）：L1 6 个（`ChemCompat` / `PrecisionExpansion` / `XiaowoReborn` / `ChemExpansions` / `AutoSeries` / `DsDangpuSuite`）、L2 8 个、L3 2 个（`DdaExtension` / `AutoChem`）。

装载时按档统计并打进日志（`CompatMod.cs:432`）：

```
Installed {patch} compatibility & synergy patch(es) across {target} target(s)
via {n} modules (L1=.., L2=.., L3=..) in {ms} ms
(typeIndex=..ms/{mods}, resolve=..ms, harmony=..ms) [disabled categories: ...]
```

这个分档的实际价值：**排障时一眼看出问题出在哪一层**。L1 出问题＝两模组又打架了；L2 出问题＝字段翻译错了；L3 出问题＝自动化流程崩了。写我们自己的兼容层时值得照抄。

## 5 隔离与批量：一个模块炸不影响别人

- **每模块一层 `SafeInvoke`**（`CompatMod.cs:414`）：`SafeInvoke(mod.DisplayName + ".Install", () => mod.Install(_harmony));` —— 单模块异常只丢这一个模块。
- **`_batchingPatches` + `CommitPatchBatch`**（`CompatMod.cs:917-965`）：装载期间只把补丁排进 `_queuedGroups`（按 `MethodBase` 归组），`finally` 里一次性 `Commit`。好处是同一条原版方法被多个模块补时**合并成一次 `harmony.Patch`**，不会来回拆装；坏处是中途异常要保证 `finally` 一定把队列提交/清空。
- **单一 Harmony 实例** `local.deepspace_compat_patch.runtime`（`CompatMod.cs:388`），不按模块分实例——避免"17 个 Harmony id 互相看不见对方的补丁"。
- **`ClearReflectionCaches()` + `RefreshRunningModsSnapshot()`**（`CompatMod.cs:436`）：每次装载前清缓存重扫，热重载/换档不读旧类型。

## 6 它**没**做的事（同样重要）

- **不写 `<GameVersions>`**：整个 manifest 没有版本门。它扛版本变化的方式是"运行时探测"，不是"声明式限制"。代价是老版本游戏上装它会得到一堆 `null` 探测（静默少功能），收益是游戏小更新不用重发。
- **不改别人的 DLL、不碰存档**（作者说明明确写"Runtime patches only"）。
- **不用 `[HarmonyPatch]` 特性**，所以 `ModScanner` 看不到它的补丁目标——这也是它能零能力的原因之一（特性里的 `typeof(外部类型)` 会变成硬引用）。

## 7 我们能直接借走的四条

1. **跨模组读别人的东西时，先声明再反射**：想在 `<Prerequisites>` 里获得读取许可，写 id 即可；缺失只会 Warn。比申请 `reflection-external` 干净得多。
2. **`(IsModRunning, FindTypeSafe, BindStatic)` 三段判空**：任何跨模组联动的补丁，装之前都要过这三关，而不是"装了补丁再 try/catch"。
3. **`Patch(...) → bool`**：我们自己的补丁如果想抗目标改名，可以在 `references/` 里给这类跨模组补丁改用运行时 `harmony.Patch`（对**原版方法**没必要，对**别人模组的方法**很有必要）。
4. **L1/L2/L3 分档 + 装载日志带耗时**：我们的《深空兼容检测》报告和冲突扫描可以照这个口径给每条补丁打档，玩家一眼知道自己在开哪一层的联动。

## 8 待核验 / 未实测

- 430 处 `Patch(...)` 的真实命中率**没有实测**（要装齐 55 个模组才谈得上）；日志里 `Installed N patch(es)` 的 N 是运行时数，本文给的是静态调用点数。
- `CommitPatchBatch` 里 `HarmonyMethod` 的优先级合并顺序只读了代码（`:917-965`），未验证同一方法上多模块补丁的真实执行序。
- 55 个 `<Mod>` 全名清单未逐项与工坊核对（只数了 55 条）。
