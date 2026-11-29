# 顶层到底层的编译

## 职责

顶层表达描述游戏事实，底层表达直接对 `GeneralTable` 计算。编译器承担全部业务语义，把前者压成后者。

```ts
compile(project: Project, config: GameConfig): GeneralTable
```

纯函数。输入工程与游戏配置，输出一张表。内核只认表，不懂游戏。

## 为什么需要编译

源码 `compile.ts` 头部列出的理由，也就是顶层和底层的差异：

| 顶层有                                  | 底层没有         | 编译动作                     |
| --------------------------------------- | ---------------- | ---------------------------- |
| 作用域 / 链阶 / 精炼                    | 条件概念         | 求值成「哪些 buff 生效」     |
| 伤害名 / 面板 / 敌人类型 / 依赖         | 条件概念         | 求值成生效集合（最小不动点） |
| 乘区级属性 / 类型条件                   | 条件概念         | 求值成「哪些作用生效」       |
| 转模（引用）                            | 读面板概念       | 折算成字面数值               |
| 白值 / 武器副词条 / 声骸词条 / 敌人配置 | 「基础数值」概念 | 全部编译成 buff              |
| 伤害类型 / 属性加成                     | 伤害类型字段     | 折叠成按段挂载的作用         |

## 底层结构

```ts
interface BuffEffect {
  applyTo: ActionId; // 作用落点
  value: BuffValue; // 数值或 StatRef
  write?: "add" | "override";
  only?: "panel";
  element?: string;
}
interface Buff {
  id: BuffId;
  effects: readonly BuffEffect[];
  role?: "stat";
}
interface Damage {
  value: string; // 倍率串
  base?: PanelDim;
  hits?: number;
  activated_buffs: readonly BuffId[];
  element: string;
  formula: CalculationFormula;
}
interface GeneralTable {
  global_buffs: readonly BuffId[];
  buffs: readonly Buff[];
  damage_entries: readonly DamageEntry[];
}
```

底层 Buff 只有 `applyTo → value`，没有业务语义。条件、归属、转模全在编译阶段消化。

## 编译流程

| 步  | 输入                  | 动作                                             | 输出                   |
| --- | --------------------- | ------------------------------------------------ | ---------------------- |
| 1   | `TopBuff[]`           | 求生效集合：链阶 / 精炼 / 面板 / 敌人类型 / 依赖 | 生效 Buff ID 集合      |
| 2   | `TopEffect.when`      | 属性 / 伤害类型条件求值                          | 该条目是否吃这个效果   |
| 3   | `TopEffect.ref`       | 转模：读面板值，折算字面数值                     | 数值或 `StatRef`       |
| 4   | `TopEffect.variables` | 按层数展开效果                                   | 乘区贡献值             |
| 5   | `TopBuff.zone`        | 游戏语言 → `ActionId`                            | `applyTo`              |
| 6   | 实体白值 / 词条       | 编译成 buff（表内没有「基础数值」）              | `role: 'stat'` 的 buff |
| 7   | `TopMultiplier`       | 生成倍率串、基准维度、段数                       | `Damage`               |
| 8   | `OwnerRule`           | 决定 buff 挂到哪个条目                           | `activated_buffs`      |

## 映射规则

### 顶层效果 → 底层作用

```ts
// 顶层
{ zone: '增伤', value: 5, when: { damageTypes: ['共鸣技能'] } }

// 编译后
{ applyTo: 'bonusDmg', value: '5%', write: 'add',
  only: 'panel', /* 条件已求值：只对共鸣技能条目挂上 */ }
```

`zone` 到 `ActionId` 的映射由游戏配置注册，不在编译器里写死。

### 转模

顶层的 `ref` 表达「引用面板」，内核不懂读面板。编译时折算：

```ts
// 顶层：当前攻击的 50% 额外伤害
{ zone: 'extraRatio', ref: { target: 'totalAtk', pct: 50, owner: 'self' } }

// 编译后：StatRef（内核按引用读面板）
{ applyTo: 'extraRatio', value: {
    refStat: 'totalAtk', baseLine: 0,
    sourceUnit: '%', targetUnit: '%',
    lowerLimit: 0, Upperlimit: Infinity
  } }
```

「伤害是当下的，buff 也是当下的」：每角色面板只由绑定到本条目的 buff 组成，转模读数不泄漏到其它条目。

### 层数与自封顶

`perVariable` 按当前层数展开。自封顶（每层 +1、至多 4 层）编译时读「不含本 buff 的面板」，与源码 `statsOf(charIdx, excludeBuffId)` 一致。

## 归属与挂载

`OwnerRule.attach` 决定 buff 进入哪个条目的 `activated_buffs`。

| `attach`   | 挂载目标                       | 源码对应                      |
| ---------- | ------------------------------ | ----------------------------- |
| `equipper` | 装备该实体的角色的条目         | `equip:${index}` buff         |
| `active`   | 当前出伤者的条目               | `charIdx = -1`                |
| `self`     | 实体自身槽位的条目             | 指定角色槽位                  |
| `target`   | 全队共用（目标侧不看过问归属） | `enemy:setup`，`role: 'stat'` |

目标侧作用（集谐·干涉层数）编译成全局 buff，不做作用域过滤——角色 1 的 buff 也给全队。

## 顶层倍率 → 底层 Damage

```ts
// 顶层
{ value: 20, unit: '%', base: 'atk', formula: 'direct',
  element: '导电', hits: 1, owner: { attach: 'self' } }

// 编译后
{ value: '20%', base: 'atk', hits: 1,
  element: '导电', formula: 'direct',
  activated_buffs: ['char:0', 'weapon:0', ...] }
```

复合倍率按 `parts` 拆成多条 `Damage`。效应走虚角色前缀 `效应·`，系数基类按公式赋值。

## 公式链

底层公式链由游戏配置注册，编译器只指定 `formula` id。四条公式吃的乘区不同：

| 公式     | 覆盖               | 不吃   |
| -------- | ------------------ | ------ |
| `direct` | 除谐度区外全部乘区 | 谐度区 |
| `tune`   | 除增伤区外全部乘区 | 增伤区 |
| `effect` | 除增伤区外全部乘区 | 增伤区 |
| `fixed`  | 空链               | 全部   |

## 逐 Buff 贡献

结果页要显示「每个 buff 贡献多少」。编译时保留 buff 与乘区的关联，结算后用留一法差值：

```
contribution(buff) = 期望(全部 buff) − 期望(去掉该 buff)
```

## 待确认

| 编号 | 问题                             |
| ---- | -------------------------------- |
| Q9   | 编译函数由配置提供还是独立编译层 |
| Q28  | 解释器是否纯 JSON 可序列化       |
| Q42  | 解释器是否由 DSL 描述            |
| Q33  | 治疗量倍率是否需要扩展底层公式链 |
