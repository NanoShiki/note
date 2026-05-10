---
date: 2026-05-10
---
>本文借助GPT5.4辅助写作. AI真好用.jpg

---

学 Lyra 的 GAS，先抓住一个结论就会顺很多：Lyra 不是“Pawn 挂 ASC”，而是“PlayerState 持有 ASC，Pawn 只是 Avatar”。这个设计直接影响重生、预测、网络同步和装备能力的组织方式。你当前工程里这条主线很清楚，入口在 [LyraPlayerState.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Player/LyraPlayerState.cpp:34)、[LyraPawnExtensionComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraPawnExtensionComponent.cpp:105) 和 [LyraHeroComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraHeroComponent.cpp:145)。

**先按这条线学**

- ​`PlayerState`​ 创建并复制 ASC，复制模式设成 `Mixed`​，Health/Combat AttributeSet 也挂在这里，看 [LyraPlayerState.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Player/LyraPlayerState.cpp:34)。
- ​`PawnExtension`​ 在 Pawn 拿到 `PlayerState`​ 后，把 `OwnerActor=PlayerState`​、`AvatarActor=Pawn`​ 绑定给 ASC，并设置 `TagRelationshipMapping`​，看 [LyraPawnExtensionComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraPawnExtensionComponent.cpp:141)。
- ​`PawnData`​ 决定这个 Pawn 拥有哪些 `AbilitySet`​、输入配置、Tag 关系，定义在 [LyraPawnData.h](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraPawnData.h:39)。
- ​`AbilitySet`​ 是 Lyra 发能力的核心容器：能力、GE、AttributeSet 一起发，还会把 `InputTag`​ 塞进 `AbilitySpec`​，看 [LyraAbilitySet.h](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/LyraAbilitySet.h:39) 和 [LyraAbilitySet.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/LyraAbilitySet.cpp:73)。
- 输入不是直接绑 Ability，而是 `InputAction -> GameplayTag -> ASC`​。顺序是 [LyraHeroComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraHeroComponent.cpp:225) 绑定输入、[LyraHeroComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraHeroComponent.cpp:343) 把 Tag 送进 ASC、[LyraPlayerController.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Player/LyraPlayerController.cpp:376) 每帧 `ProcessAbilityInput`​、最后在 [LyraAbilitySystemComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/LyraAbilitySystemComponent.cpp:216) 激活能力。
- ​`ULyraGameplayAbility`​ 是 Lyra 的能力基类，默认就是 `InstancedPerActor + LocalPredicted`​，还扩展了 ActivationPolicy / ActivationGroup，看 [LyraGameplayAbility.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Abilities/LyraGameplayAbility.cpp:36)。

**你最该重点啃的“预测 + 同步”链路**

- 武器开火是 Lyra 里最典型的预测例子，核心在 [LyraGameplayAbility_RangedWeapon.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Weapons/LyraGameplayAbility_RangedWeapon.cpp:440)。
- 本地客户端先在 `StartRangedWeaponTargeting()`​ 做瞄准和射线，生成 `TargetData`​，并开 `FScopedPredictionWindow`​，看 [LyraGameplayAbility_RangedWeapon.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Weapons/LyraGameplayAbility_RangedWeapon.cpp:552)。
- 然后 `OnTargetDataReadyCallback()`​ 里，本地立刻消费这份 TargetData，同时把同一份数据连同 prediction key 发给服务器：`CallServerSetReplicatedTargetData(...)`​，看 [LyraGameplayAbility_RangedWeapon.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Weapons/LyraGameplayAbility_RangedWeapon.cpp:477)。
- 服务器真正权威结算伤害不在开火能力里，而在 [LyraDamageExecution.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Executions/LyraDamageExecution.cpp:36) 和 [LyraHealthSet.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Attributes/LyraHealthSet.cpp:108)。也就是说：客户端可预测“我打中了”，但最终掉血、死亡还是服务端说了算。
- 属性同步靠 Attribute replication，Health/MaxHealth 在 [LyraHealthSet.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Attributes/LyraHealthSet.cpp:30) 里 `OnRep` 回调到 UI/逻辑。
- 死亡能力是 `ServerInitiated`​，看 [LyraGameplayAbility_Death.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Abilities/LyraGameplayAbility_Death.cpp:14)。这也是个很好的对照：不是所有能力都 `LocalPredicted`。
- 一个很值得注意的点：当前 Lyra 示例里 `bIsTargetDataValid = true`​，说明它更像“预测框架示范”，不是完整反作弊方案；[LyraWeaponStateComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Weapons/LyraWeaponStateComponent.cpp:66) 主要在做命中标记确认，不是严格的服务器回溯校验。

**最推荐的学习顺序**

1. 先把“能力怎么来”看懂：`PlayerState -> PawnData -> AbilitySet -> HeroComponent -> ASC`。
2. 再看“伤害怎么结算”：`GE/Execution -> HealthSet -> HealthComponent -> DeathAbility`​，入口是 [LyraHealthComponent.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Character/LyraHealthComponent.cpp:148)。
3. 最后专门啃“开火预测”：从 [GA_Weapon_Fire.uasset](D:/UE/ue_project/LyraStarterGame/Content/Weapons/GA_Weapon_Fire.uasset) 配合 [LyraGameplayAbility_RangedWeapon.h](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Weapons/LyraGameplayAbility_RangedWeapon.h:117) 一起看。这个能力是典型的“C++ 负责预测骨架，蓝图负责具体效果/应用目标数据”。

如果你想高效一点，下一步最值得做的是带断点单步这 6 个函数：`Input_AbilityInputTagPressed`​、`ProcessAbilityInput`​、`TryActivateAbility`​、`StartRangedWeaponTargeting`​、`OnTargetDataReadyCallback`​、`ULyraDamageExecution::Execute_Implementation`​。这样一遍下来，Lyra 的 GAS 主线和预测主线都会真正通。  
如果你愿意，我下一条可以直接给你画一张“Lyra 开火预测/伤害同步时序图”，或者按 `GA_Weapon_Fire` 这条链逐函数带你过。

# 架构

## ASC创建

Lyra将ASC挂载在PlayerState上, 所以在PlayerState的构造函数中创建ASC.

挂载在PlayerState的好处就是ASC的生命周期跟随PlayerState. 一般来说PlayerState对应的是"一个玩家"而非"一个角色", 所以如果角色死亡然后重生, 那么对应的PlayerState应该是还在的, 而对应的Character则已经是新的Character了.

![image](assets/image-20260510154031-re4d7z8.png)

这里做了三件事:

将ASC设置为Rep变量, 使其支持网络同步.

将RepMode设置为Mixed.

设置网络更新频率.

以下是对后两件事的解释: 

---

### ASC的RepMode

ASC的RepMode, 类型是 EGameplayEffectReplicationMode，实际上决定的是ASC 的 Active Gameplay Effects（活跃 GE 列表）要复制多少给客户端

所以它主要影响的是客户端能不能看到一条 GE 的完整信息，比如：

- 这条 Buff/Debuff 是什么
- 剩余时间
- 层数
- 来源是谁
- ​`GetActiveEffects()` 能不能查到它

---

![image](assets/image-20260510155507-h3224aq.png)

​`Full`

- 所有客户端都拿到完整的 Active GE 列表。
- 远端客户端也能知道别人身上具体挂了什么 Buff、几层、多久结束。
- 带宽最贵。
- 适合单机，或者你确实要让所有客户端都能精确观察别人 GE 细节的场景。

​`Mixed`

- 只有拥有者客户端拿完整 GE 列表。
- 其他客户端拿不到完整 GE，但还能看到由 GE 导致的 Tag / Cue，以及那些本来就在 AttributeSet 上单独复制的属性变化。
- 这是多人游戏里“玩家角色”最常见的选择。拥有者需要显示buff剩余时间等等, 需要完整的GE, 而其他玩家只需要看到效果.

​`Minimal`

- 客户端不拿完整 GE 列表。
- 但 Tag / Cue 仍然能同步，Attribute 也仍然可以通过 AttributeSet 自己的复制规则同步。
- 适合 AI、杂兵、大量单位。

什么才叫**GE的拥有者**? ActiveGE在哪个ASC上, 那么那个ASC对应的客户端就是拥有者.

比如A对B施加了一个持续Debuff, 那么B就是这个GE的拥有者, 而A不是. 因为GE挂载在B的ASC上.

---

**最容易混淆的一点**

看 Lyra 就很清楚了。

Lyra 的玩家 ASC 在 [LyraPlayerState.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/Player/LyraPlayerState.cpp:34) 里设置的是：

```cpp
AbilitySystemComponent->SetReplicationMode(EGameplayEffectReplicationMode::Mixed);
```

但同时，血量属性在 [LyraHealthSet.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Attributes/LyraHealthSet.cpp:30) 是单独复制的：

```cpp
DOREPLIFETIME_CONDITION_NOTIFY(ULyraHealthSet, Health, COND_None, REPNOTIFY_Always);
DOREPLIFETIME_CONDITION_NOTIFY(ULyraHealthSet, MaxHealth, COND_None, REPNOTIFY_Always);
```

这意味着：

- 别的客户端**不一定知道**你身上具体是哪条伤害 GE
- 但它们**仍然会看到**你的 `Health` 变了
- 也会看到死亡 Tag、GameplayCue、受击表现

所以在 `Mixed` 下，远端客户端通常知道“你掉血了/死了/中毒了”，但不一定知道“你身上第 3 层毒还剩 4.2 秒”。

再看 [LyraCombatSet.cpp](D:/UE/ue_project/LyraStarterGame/Source/LyraGame/AbilitySystem/Attributes/LyraCombatSet.cpp:19)，`BaseDamage`​ 和 `BaseHeal`​ 甚至是 `OwnerOnly` 复制：

```cpp
DOREPLIFETIME_CONDITION_NOTIFY(ULyraCombatSet, BaseDamage, COND_OwnerOnly, REPNOTIFY_Always);
```

这说明 Lyra 很明确地区分了：

- 哪些数据是“只有自己需要知道”
- 哪些数据是“所有人都需要知道”

---

### NetUpdateFrequency

在 LyraPlayerState.cpp 里，`SetNetUpdateFrequency(100.0f)`​ 设置的是 **​`ALyraPlayerState`​**​ **这个 Actor 的网络更新频率**，不是 ASC 自己的频率。  
但因为 ASC 是 `PlayerState`​ 上的复制子对象，所以 **ASC 能不能及时复制，本质上先取决于** **​`PlayerState`​**​ **有没有及时进入复制流程**。

​`NetUpdateFrequency = 100` 可以理解成：

- 服务器希望这个 Actor 最多以“每秒约 100 次”的节奏获得复制机会
- 也就是理想情况下大约每 `0.01s` 可以更新一次

但它不是硬保证, 实际还会受这些影响：

- Actor 是否 relevant
- 当前有没有脏数据
- 带宽和优先级
- dormancy
- ReplicationGraph 的分桶和限频

Lyra 自己的 RepGraph 就明确会再做一层频率控制(看 LyraReplicationGraph.cpp)。

---

Lyra 把 ASC 放在 `PlayerState`​ 上，而不是 `Pawn` 上。这样做的好处是 ASC 能跨死亡/重生保留，但代价是：

- ​`PlayerState` 默认更像“名字、队伍、分数”这种低频状态容器
- GAS 的 Tag、Attribute、GE、Cue、预测纠正却是高频的

如果 `PlayerState` 更新太慢，你会看到这些问题：

- 自己 UI 上血量、Buff、Debuff、冷却结束得发黏
- 预测后服务端纠正回来更晚
- 远端玩家看到你的状态变化滞后
- 死亡/受击/状态标签同步显得“慢半拍”

所以注释里说的 “AbilitySystemComponent needs to be updated at a high frequency” 本质是在说：

​`ASC 挂在 PlayerState 上，就必须把 PlayerState 复制频率提起来`

如果 ASC 挂在 Pawn 上，这个问题通常没这么突出，因为 Pawn 本来就是高频复制对象。

**在 Lyra 里它具体影响谁**

Lyra 对 `PlayerState` 还做了专门处理, 看 LyraReplicationGraph.cpp：

- owning connection 走 `AlwaysRelevant_ForConnection` 这条更高频的路径
- simulated proxies 则走 `PlayerStateFrequencyLimiter`，会被做滚动限频

所以这句 `100.0f` 的意义更准确地说是：

- 对**自己客户端**，它很重要，能让挂在 `PlayerState` 上的 ASC 更及时
- 对**其他客户端**，也有帮助，但最终还会被 Lyra 的 RepGraph 策略继续节流

---

Lyra 不只通过设置Frequency提高基础频率，还在关键事件后手动催一次复制，比如：

![image](assets/image-20260510161352-nhv9m3a.png)

![image](assets/image-20260510161446-kgiafh2.png)

- 平时靠较高 `NetUpdateFrequency` 保证“别太慢”
- 关键状态变化时靠 `ForceNetUpdate()` 保证“尽快发”

---

## ASC初始化

主要是调用下面这个函数, 更新ASC的OwnerActor和AvatarActor

![image](assets/image-20260510161804-pd5p2cv.png)

关于这个函数的讲解, 专门写了一篇: [NanoShiki's ORARIO](https://www.nanoshiki.top/magic-notes/post/UE_InitAbilityActorInfo%E5%87%BD%E6%95%B0%E8%AF%A6%E8%A7%A3)

这个函数还会在其他改变了avatar的时刻调用.

![image](assets/image-20260510191416-n3fv3lb.png)

主要看前三个调用. 其中PlayerState的调用上面已经贴出来了. 另一个关键是PawnExtensionComp. 关于这个组件以及下面提到的HeroComponent, 我在角色系统篇有详细讲解过, 有兴趣的可以看一下. 这个组件的主要作用就是推进其他组件的初始化, 以及提供一些接口函数给其他组件初始化的时候用.

这个InitAbilityActorInfo函数, 就被封装到了PawnExtensionComp的其中一个接口函数InitializeAbilitySystem. 然后被HeroComponent在初始化的时候调用. (具体来说, 是当Pawn准备好了的时候)

![image](assets/image-20260510192353-p4qtp7x.png)

最后也是最抽象的, GameState居然也有ASC.

![image](assets/image-20260510191647-jeu8cs0.png)

Lyra对这个ASC的注释是:

```python
// The ability system component subobject for game-wide things (primarily gameplay cues)
```

也就是说，`ALyraGameState`​ 上的 ASC 是一个**全局 ASC**，不是给某个玩家服务的 ASC。

并且

- ​`Owner = GameState`
- ​`Avatar = GameState`

**Lyra 默认最主要拿它干什么**  
最明确的用途是 **Game Phase System**。

```python
/**
 * 用于以嵌套方式通过游戏玩法标签（Gameplay Tags）管理Lyra游戏阶段的子系统
 * 该机制允许父阶段与子阶段同时处于激活状态，但同级阶段无法共存
 * 
 * 示例：Game.Playing（游戏进行中）与 Game.Playing.WarmUp（游戏进行中·热身阶段）可以同时激活
 * 但 Game.Playing（游戏进行中）与 Game.ShowingScore（结算展示阶段）无法同时激活
 * 
 * 当启动一个新阶段时，所有非该阶段祖先的已激活阶段都会被自动结束
 * 
 * 示例：若当前 Game.Playing（游戏进行中）和 Game.Playing.CaptureTheFlag（游戏进行中·夺旗模式）处于激活状态
 * 此时启动 Game.Playing.PostGame（游戏进行中·赛后阶段）
 * 则 Game.Playing 会保持激活，而 Game.Playing.CaptureTheFlag 会被结束
 */
UCLASS()
class ULyraGamePhaseSubsystem : public UWorldSubsystem
```

看注释就知道, 由于需要大量使用GameplayTag来管理游戏状态, 所以直接上GAS了.

**为什么不用别的普通组件，非要 ASC**  
因为一旦你想让“全局状态”也享受 GAS 的这些能力，ASC 就很合适：

- 用 Tag 表达全局状态
- 用 Ability 表达全局阶段切换逻辑
- 用 GameplayCue 播放全局反馈
- 用 Effect/Tag 阻断某些全局行为

比如未来你完全可以在 `GameState ASC` 上做：

- 全局禁火
- 突然死亡
- 占点加时
- 全图 debuff / buff
- 全局 announcement 对应的 cue/tag

这类东西挂玩家身上都不自然，因为它们不属于某一个玩家。

**为什么挂在 GameState，而不是 GameMode**  
因为 `GameMode` 只在服务器有，客户端没有。

但很多全局状态：

- 客户端也要知道
- 客户端也要响应 cue/tag/phase
- 观战、回放、UI 也可能要读

所以放在 `GameState` 更合理，它本来就是“全局可复制状态容器”。

这个Subsystem其实也挺有意思的, 这篇文章就不展开了, 日后有机会分析Lyra的游戏系统会再聊聊.

---

‍

‍
